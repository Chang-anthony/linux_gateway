# 系統架構

> 狀態：v1（2026-12-09）。圖用 Mermaid 繪製，GitHub 與裝了 Mermaid 外掛的 VS Code 預覽都能直接顯示。
> 上層計畫見 [PLAN.md](../PLAN.md)；M0 的教學講義見 [m0-guide.md](m0-guide.md)。

本文件有五張圖，由大到小：

1. [整體系統架構](#1-整體系統架構)：有哪些硬體、Pi 5 上跑哪些軟體、各屬於哪個里程碑
2. [Pi 5 開機流程](#2-pi-5-開機流程)：從插電到出現 login prompt 經過哪些階段
3. [Buildroot 建置流水線](#3-buildroot-建置流水線)：`make` 一條指令背後做了什麼
4. [SD 卡分割區配置](#4-sd-卡分割區配置)：`sdcard.img` 裡面長什麼樣
5. [UART 分配](#5-uart-分配)：為什麼 console 不能放在 GPIO14/15

## 1. 整體系統架構

```mermaid
flowchart LR
    subgraph HOST["開發主機（Ubuntu, x86_64）"]
        BR["Buildroot + br2-external<br/>交叉編譯出整個系統"]
        TERM["picocom<br/>/dev/ttyACM0"]
        SSHC["ssh client"]
    end

    PROBE["Raspberry Pi<br/>Debug Probe"]

    subgraph PI["Raspberry Pi 5（BCM2712, aarch64）"]
        direction TB
        FW["EEPROM bootloader<br/>讀 config.txt"]
        K["Linux kernel + Device Tree"]
        SYS["systemd（PID 1）"]
        GETTY["getty（serial console）"]
        SSHD["sshd"]
        KM["kernel module<br/>serdev driver"]
        D["gateway daemon"]
        OTA["ota-tool"]
        BZ["BlueZ"]
        FW --> K --> SYS
        SYS --> GETTY
        SYS --> SSHD
        SYS --> D
        SYS --> OTA
        K --- KM
        KM -->|"/dev, sysfs"| D
        BZ -->|"D-Bus"| D
    end

    STM["STM32F4VET6<br/>有線感測節點"]
    NRF["nRF54L15 DK<br/>無線感測節點"]
    MQ["MQTT broker<br/>Mosquitto"]

    BR -->|"sdcard.img 燒到 SD 卡"| FW
    TERM --- PROBE
    PROBE ---|"debug UART 接頭<br/>ttyAMA10, 115200 8N1"| GETTY
    SSHC -->|"乙太網路"| SSHD
    STM ---|"UART on GPIO14/15<br/>ttyAMA0"| KM
    NRF -.->|"BLE"| BZ
    D -->|"MQTT"| MQ

    classDef m0 fill:#dbeafe,stroke:#1d4ed8,color:#111
    classDef m1 fill:#fef3c7,stroke:#b45309,color:#111
    classDef m2 fill:#fde2e4,stroke:#be123c,color:#111
    classDef m3 fill:#dcfce7,stroke:#15803d,color:#111
    classDef m4 fill:#ede9fe,stroke:#6d28d9,color:#111
    classDef m6 fill:#f3f4f6,stroke:#6b7280,color:#111,stroke-dasharray: 4 3
    class BR,TERM,SSHC,PROBE,FW,K,SYS,GETTY,SSHD m0
    class STM m1
    class KM m2
    class D,MQ m3
    class OTA m4
    class NRF,BZ m6
```

| 顏色 | 里程碑 | 內容 |
|---|---|---|
| 藍 | **M0（現在）** | 建置環境、開機、console、SSH |
| 黃 | M1 | STM32 韌體與 UART 協定 |
| 紅 | M2 | kernel module（serdev driver） |
| 綠 | M3 | gateway daemon、MQTT |
| 紫 | M4 | OTA 更新 |
| 灰虛線 | M6 | nRF54L15 BLE 節點 |

**M0 只負責藍色部分**：讓 Pi 5 能從我們自己建的映像開機，並且從 console 與 SSH 登入。後面每個里程碑都是在這個基礎上「往映像裡加東西」。

## 2. Pi 5 開機流程

```mermaid
flowchart TB
    P0["① 上電"] --> P1
    P1["② BootROM<br/>燒死在 BCM2712 晶片內，不能改"] --> P2
    P2["③ SPI EEPROM bootloader<br/>板子上的 flash，可用 rpi-eeprom 更新<br/>依 BOOT_ORDER 選擇 SD / USB / 網路"] --> P3
    P3["④ 讀 SD 卡第 1 分割區（FAT）<br/>解析 config.txt"] --> P4
    P4["⑤ 載入 kernel 映像 + DTB + overlays<br/>套用 overlay，把 cmdline.txt 交給 kernel"] --> P5
    P5["⑥ Linux kernel 啟動<br/>初始化驅動、console=ttyAMA10<br/>依 root=/dev/mmcblk0p2 掛載 rootfs"] --> P6
    P6["⑦ kernel 執行 /sbin/init<br/>= systemd，成為 PID 1"] --> P7
    P7["⑧ systemd 依相依性平行啟動 units"] --> U1 & U2 & U3
    U1["serial-getty@ttyAMA10<br/>→ gateway login:"]
    U2["systemd-networkd<br/>eth0 取得 DHCP"]
    U3["sshd<br/>只收金鑰"]

    classDef fixed fill:#e5e7eb,stroke:#374151,color:#111
    classDef ours fill:#dbeafe,stroke:#1d4ed8,color:#111
    class P0,P1,P2 fixed
    class P3,P4,P5,P6,P7,U1,U2,U3 ours
```

灰色是硬體與 Raspberry Pi 提供、我們不改的部分；藍色是 SD 卡上、由我們的 Buildroot 映像決定的部分。

| 階段 | 誰在執行 | 誰決定它的行為 | 在 repo 的哪裡（M0 完成後） |
|---|---|---|---|
| ② BootROM | SoC 內部 | 出廠固定 | — |
| ③ EEPROM bootloader | Pi 5 板上 SPI flash | EEPROM 設定（`BOOT_ORDER`、`BOOT_UART`） | 不在 repo；用 `rpi-eeprom-config` 查看 |
| ④ config.txt | EEPROM bootloader | `config.txt` | `br2-external/board/raspberrypi5/config.txt` |
| ⑤ kernel + DTB | EEPROM bootloader | `config.txt`、Buildroot 的 kernel 設定 | `linux_gateway_defconfig` 的 `BR2_LINUX_KERNEL_*` |
| ⑤ kernel 參數 | kernel | `cmdline.txt` | `br2-external/board/raspberrypi5/cmdline.txt` |
| ⑥ rootfs | kernel | Buildroot 產生的 `rootfs.ext4` | `linux_gateway_defconfig`、`rootfs-overlay/`、`post-build.sh` |
| ⑦⑧ systemd 與服務 | systemd | `/etc/systemd/` 下的 unit 與設定 | `rootfs-overlay/etc/…` |

和 PC 或 Pi 4 不同的地方：

- **Pi 5 沒有 `bootcode.bin`、`start*.elf`**。GPU firmware 的工作已經收進 EEPROM bootloader，所以 SD 卡的 boot 分割區比較單純：`config.txt`、`cmdline.txt`、kernel 映像、DTB、`overlays/`。
- **M0 不用 U-Boot**。Pi 的 bootloader 本身就能直接載入 Linux kernel；U-Boot 留到 M4 需要 A/B 切換時再評估。
- **Device Tree（DTB）** 是「這塊板子上有哪些硬體、接在哪裡」的描述檔。kernel 不會自己去猜硬體，而是讀 DTB。M2 會用 DT overlay 告訴 kernel：GPIO14/15 的 UART 上接了一個 STM32。

## 3. Buildroot 建置流水線

```mermaid
flowchart LR
    DC["linux_gateway_defconfig<br/>只記錄和預設值不同的設定"] -->|"make linux_gateway_defconfig"| CFG["output/.config<br/>完整設定"]
    CFG --> TC["① 下載 Bootlin toolchain、<br/>建 host 工具<br/>→ output/host/"]
    TC --> PKG["② 逐一下載、解壓、patch、<br/>configure、編譯每個 package<br/>→ output/build/套件名/"]
    PKG --> STG["函式庫與標頭檔<br/>→ output/staging/"]
    PKG --> TGT["要放上板子的檔案<br/>→ output/target/"]
    PKG --> KER["kernel Image、DTB<br/>→ output/images/"]
    TGT --> OV["③ 複製 rootfs-overlay/"]
    OV --> PB["④ 執行 post-build.sh"]
    PB --> FS["⑤ 打包成 rootfs.ext4<br/>（fakeroot：擁有者改為 root）"]
    FS --> PI["⑥ 執行 post-image.sh<br/>呼叫 genimage"]
    KER --> PI
    PI --> IMG["output/images/sdcard.img"]

    classDef ours fill:#dbeafe,stroke:#1d4ed8,color:#111
    class DC,OV,PB,PI ours
```

藍色是 `br2-external/` 裡由我們提供的東西，其他都是 Buildroot 自己會做的事。

`output/` 目錄各放什麼：

| 目錄 | 內容 | 什麼時候會去看 |
|---|---|---|
| `output/.config` | 完整設定（menuconfig 改的就是它） | 確認某個選項有沒有開 |
| `output/build/<pkg>-<ver>/` | 每個 package 的原始碼與編譯過程；`.stamp_*` 檔記錄做到哪一步 | 某個 package 編譯失敗時 |
| `output/host/` | 在 x86 主機上執行的工具，包含交叉編譯器（`aarch64-…-gcc`） | M1–M3 自己交叉編譯程式時 |
| `output/staging/` | 給交叉編譯用的 sysroot：target 的標頭檔與函式庫（含 debug symbol）。實際上是 symlink，指向 `host/aarch64-buildroot-linux-gnu/sysroot` | 編譯 daemon、連結函式庫時 |
| `output/target/` | 「幾乎就是」板子上的根目錄，但擁有者、權限、device node 還沒處理 | 確認某個檔案有沒有被放進去 |
| `output/images/` | 最終產物：`Image`、`*.dtb`、`rootfs.ext4`、`boot.vfat`、`sdcard.img` | 燒錄時 |

**重要觀念：** `output/target/` 不能直接拿去用，因為裡面的檔案擁有者是你的帳號，不是 root。Buildroot 打包 `rootfs.ext4` 時才會在 fakeroot 裡把擁有者、權限、device node 修正好。

## 4. SD 卡分割區配置

`sdcard.img` 是一個完整的磁碟映像（含分割表），用 `dd` 整顆寫進 SD 卡。配置由 `genimage.cfg` 決定：

```
M0（現在）
┌──────────────┬──────────────────────────────────────┬──────────────────────┐
│ 分割表 (MBR)  │ p1  boot   vfat (FAT32)              │ p2  rootfs  ext4      │
│              │ config.txt  cmdline.txt               │ /bin /etc /usr …      │
│              │ kernel Image  bcm2712-rpi-5-b.dtb     │ systemd、sshd …       │
│              │ overlays/                             │                       │
└──────────────┴──────────────────────────────────────┴──────────────────────┘
                 /dev/mmcblk0p1（開機後掛在 /boot）       /dev/mmcblk0p2（掛在 /）

M4（預計，A/B 更新）
┌──────┬─────────┬─────────────┬─────────────┬──────────────┐
│ MBR  │ p1 boot │ p2 rootfs A │ p3 rootfs B │ p4 data      │
└──────┴─────────┴─────────────┴─────────────┴──────────────┘
         一組正在用、一組給 OTA 寫入；data 存設定與日誌，更新時不覆蓋
```

M0 先沿用上游的兩分割區配置。M4 才改成 A/B，那時候要整張卡重燒。

## 5. UART 分配

```mermaid
flowchart LR
    subgraph PI5["Raspberry Pi 5"]
        U10["uart10<br/>/dev/ttyAMA10"]
        U0["uart0<br/>/dev/ttyAMA0"]
    end
    J["3-pin debug UART 接頭<br/>（JST-SH，兩個 micro-HDMI 之間）"]
    G["40-pin header<br/>GPIO14 = TXD, GPIO15 = RXD"]
    DP["Debug Probe 的 U 埠"]
    H["開發主機<br/>/dev/ttyACM0"]
    STM["STM32F4VET6 USART"]

    U10 --- J --- DP ---|"USB"| H
    U0 --- G ---|"TX↔RX 交叉，共地，3.3 V"| STM

    classDef m0 fill:#dbeafe,stroke:#1d4ed8,color:#111
    classDef m1 fill:#fef3c7,stroke:#b45309,color:#111
    class U10,J,DP,H m0
    class U0,G,STM m1
```

| UART | Linux 裝置 | 實體位置 | 用途 | 階段 |
|---|---|---|---|---|
| uart10 | `ttyAMA10` | 3-pin debug 接頭 | kernel console + login（`console=ttyAMA10,115200`） | M0 |
| uart0 | `ttyAMA0` | GPIO14/15 | STM32 資料連線，由 M2 的 serdev driver 接管 | M1、M2 |

**為什麼 console 不能放在 GPIO14/15？** console 會把 kernel log 和 login prompt 寫到 UART 上，STM32 會把這些當成亂碼收進去；反過來 STM32 的資料也會被 getty 當成有人在打字。所以 debug 用專屬接頭，GPIO14/15 整條留給 STM32。

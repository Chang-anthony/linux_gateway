# Pi 5 的開機鏈：BootROM → EEPROM bootloader → kernel

> 來源：[M0 L0](../m0/l0-big-picture/README.md) 自我檢查第 1、4 題。2026-12-12。

## 重點

- Pi 5 上電後依序是：**BootROM**（燒死在 BCM2712 晶片內）→ **EEPROM bootloader**（板上 SPI flash）→ 讀 SD 卡 FAT 分割區的 `config.txt` → 載入 kernel、DTB、overlays → kernel → `/sbin/init`。
- 第一個讀 SD 卡的是 EEPROM bootloader，不是 BootROM；BootROM 只負責把 EEPROM bootloader 載起來。
- EEPROM bootloader 依 `BOOT_ORDER` 決定從 SD、NVMe、USB 還是網路開機，`BOOT_UART=1` 時會把它的 log 輸出到 debug UART。
- Pi 5 的 SD 卡上**沒有** `bootcode.bin`、`start*.elf`，GPU firmware 的工作已經收進 EEPROM，所以 boot 分割區只需要 `config.txt`、`cmdline.txt`、kernel、DTB、`overlays/`。
- 開機分好幾階段，因為每一階段能用的資源都很有限，只能把下一階段準備好再交棒。

## 為什麼

```mermaid
flowchart TB
    subgraph SOC["BCM2712 晶片內"]
        ROM["BootROM<br/>不能改"]
    end
    subgraph EEPROM["板上 SPI EEPROM"]
        EBL["EEPROM bootloader<br/>初始化 DRAM、依 BOOT_ORDER 找媒體"]
    end
    subgraph P1["SD 卡 p1（FAT）"]
        CFG["config.txt"]
        KIMG["kernel Image + DTB + overlays/"]
        CMD["cmdline.txt"]
    end
    subgraph P2["SD 卡 p2（ext4）"]
        INIT["/sbin/init = systemd"]
    end
    ROM -->|"① 載入"| EBL
    EBL -->|"② 讀"| CFG
    CFG -->|"③ 決定載入哪些檔案"| KIMG
    EBL -->|"④ 把 cmdline 交給 kernel"| CMD
    KIMG -->|"⑤ kernel 依 root= 掛載 p2，執行 init"| INIT
```

**為什麼要分這麼多階段？** 剛上電時，CPU 能執行的只有晶片內部 ROM 裡的程式；DRAM 還沒初始化，不能用；儲存裝置的驅動也都還沒載入。每一階段的任務，都是把環境準備到下一階段能執行的程度：

| 階段 | 存在哪裡 | 能不能改 | 任務 |
|---|---|---|---|
| BootROM | SoC 內部 mask ROM | 出廠固定，永遠不能改 | 最小程式：從 SPI EEPROM 讀出 bootloader 並驗證 |
| EEPROM bootloader | 板上 SPI flash | 可以更新（`rpi-eeprom-update`） | 初始化 DRAM、時脈、儲存裝置；依 `BOOT_ORDER` 找開機媒體；解析 `config.txt`；載入 kernel、DTB、套用 overlay；把 `cmdline.txt` 交給 kernel |
| Kernel | SD 卡 p1 | 我們建置 | 初始化全部驅動，依 `root=` 掛載 rootfs，執行 init |
| init（systemd） | SD 卡 p2 | 我們建置 | 啟動服務 |

**表上沒畫出的一段：BL31。** L3 的開機 log 顯示，EEPROM bootloader 和 kernel 之間還有 ARM Trusted Firmware 的 BL31（`NOTICE: BL31: v2.6`）。firmware 把它放在 DRAM 實體 0x0，Cortex-A76 放開後先執行它，再降到 EL2 跳到 kernel。詳見 [MCU 用位址，Linux 用名字](mcu-vs-linux-boot-addressing.md)「ARM 一定從實體位址 0x0 開機嗎？」

BootROM 越小越好：它無法修正，有 bug 就是整批晶片的 bug。所以把複雜的事（DRAM 初始化、FAT 檔案系統、USB、網路開機）放在可以更新的 EEPROM 裡。這也是為什麼「EEPROM 版本太舊開不了新 kernel」可以透過更新 EEPROM 解決。

**跟前幾代 Pi 比較：** 這些設計是一代一代把東西往 EEPROM 搬的結果。

| | 第二階段在哪 | SD 卡 boot 分割區需要 |
|---|---|---|
| Pi 3 | SD 卡上的 `bootcode.bin` | `bootcode.bin`、`start.elf`、`fixup.dat`、kernel… |
| Pi 4 | 板上 EEPROM | `start4.elf`、`fixup4.dat`、kernel… |
| Pi 5 | 板上 EEPROM（含 firmware） | `config.txt`、`cmdline.txt`、kernel、DTB、`overlays/` |

所以網路上 Pi 3、Pi 4 的開機教學不能直接套用到 Pi 5。

**`BOOT_ORDER` 怎麼讀：** 它是一串 16 進位數字，**從最右邊往左**依序嘗試。常見的 Pi 5 預設值 `0xf461` 的意思是：`1` SD 卡 → `6` NVMe → `4` USB 大容量儲存 → `f` 全部失敗就重來。目前的設定可以在 Raspberry Pi OS 上用 `rpi-eeprom-config` 查看；我們的 Buildroot 映像沒有這個工具。

**跟 PC 對照：** PC 的 UEFI firmware 存在主機板的 SPI flash，等同 Pi 5 的 EEPROM bootloader；GRUB 等同 `config.txt` 加上載入 kernel 的那一段。差別是 Pi 5 不需要 GRUB 這一層，EEPROM bootloader 自己就能直接載入 Linux kernel。這也是 M0 不用 U-Boot 的原因：多一層就多一個要設定、要除錯的東西。M4 要做 A/B 切換時，才會評估 Pi 的 `tryboot` 機制夠不夠用、要不要加 U-Boot。

## 相關

**用在哪幾課**

- [M0 L0 嵌入式 Linux 的全貌](../m0/l0-big-picture/README.md)：自我檢查第 1、4 題
- 之後：M0 L3 對照開機 log；M0 L5 寫 `config.txt`、`cmdline.txt`；M5 決定 tryboot 或 U-Boot

**相關觀念**

- [嵌入式 Linux 的四大件](embedded-linux-components.md)
- [`sdcard.img` 怎麼組出來](sdcard-image-assembly.md)：boot 分割區裡的檔案從哪來
- [tty 與 console](tty-and-console.md)：`cmdline.txt` 的 `console=`
- [SD 卡在 Linux 的裝置名稱](sd-card-device-names.md)：`root=/dev/mmcblk0p2` 的由來

**文件**

- [docs/architecture.md](../../docs/architecture.md) 圖 2：Pi 5 開機流程
- [Raspberry Pi：bootloader 與 EEPROM 設定](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html)

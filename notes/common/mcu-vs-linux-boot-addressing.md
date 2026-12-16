# MCU 用固定位址，Linux 用名字：開機時怎麼找到下一階段

> 來源：M0 L2 開始前的提問：「rootfs 是不是像 MCU firmware 的 app 分割區起始位址，有固定的 physical address？」。2026-12-12。

## 重點

- **MCU**：bootloader 直接跳到 flash 上一個**寫死的位址**（STM32F4 是 `0x08000000` 起），程式就在 flash 上原地執行（XIP）。位址在 linker script 編譯時就決定了。
- **Linux**：kernel 找 rootfs 靠的是**名字**（`root=/dev/mmcblk0p2`），找 init 靠的是**路徑**（`/sbin/init`），中間經過分割表、檔案系統兩層查表，沒有任何一層寫死位址。
- rootfs 不是「起始區」，比較像 MCU 的「app + 資料區」；真正的「起點」是 `/sbin/init` 這個**檔案**，kernel 把它從 SD 卡讀進 RAM 才執行。
- 類比真正成立的地方：**分割區配置 ≈ MCU 的 flash 規劃**（bootloader 區／app 區／資料區），**bootloader 把 kernel 載入 RAM 並跳過去 ≈ MCU bootloader 跳到 app**，**M4 的 A/B rootfs ≈ MCU 雙 bank 或 MCUboot 的 slot0／slot1**。
- 就算是 SD 卡上的分割區起點，也只是**邏輯區塊位址（LBA）**。SD 卡內部的控制器會做 wear leveling，資料實際存在哪個 NAND 頁面你完全看不到。

## 為什麼

```mermaid
flowchart TB
    subgraph MCU["STM32F4：一切靠位址"]
        direction LR
        M1["上電<br/>從 0x08000000 讀向量表"] --> M2["第 0 個字 = 初始 SP<br/>第 1 個字 = Reset_Handler 位址"]
        M2 --> M3["跳過去<br/>直接在 flash 上執行（XIP）"]
    end
    subgraph LNX["Linux on Pi 5：一切靠名字"]
        direction LR
        L1["cmdline.txt<br/>root=/dev/mmcblk0p2"] -->|"① 名字 → 分割表"| L2["MBR 分割表<br/>p2 從第 N 個磁區開始"]
        L2 -->|"② 分割區 → 檔案系統"| L3["ext4<br/>superblock、inode"]
        L3 -->|"③ 路徑 → 檔案"| L4["/sbin/init<br/>讀進 RAM，用 MMU 對應位址"]
        L4 --> L5["執行 PID 1"]
    end
```

MCU 是「知道位址就跳」；Linux 是「名字 → 分割表 → 檔案系統 → 檔案 → 載入 RAM」，每一層都是查表。

### 對照表

| | STM32F4（M1 會寫） | Linux on Pi 5（M0） |
|---|---|---|
| 儲存媒體 | 晶片內建 NOR flash，512 KB | SD 卡（NAND + 控制器），幾 GB |
| 「分割」怎麼記錄 | 沒有分割表，靠 linker script 的 `MEMORY { FLASH (rx) : ORIGIN = 0x08000000 … }` 約定 | SD 卡第 0 個磁區的 **MBR 分割表**，由 genimage 寫入 |
| 下一階段的位置 | 寫死的位址 | 名字：`root=/dev/mmcblk0p2`（或更穩的 `PARTUUID=`） |
| 進入點 | 向量表第 1 個字（Reset_Handler 的位址） | 檔案路徑 `/sbin/init`，ELF 標頭記錄進入點 |
| 程式在哪執行 | flash 原地執行（XIP） | 從 SD 卡讀進 RAM，由 MMU 做虛擬位址對應 |
| 程式要放在哪 | 編譯時就要決定位址 | 不用管：每個程式都有自己的虛擬位址空間，kernel 幫你安排 |
| 更新韌體 | 寫特定的 flash sector | 換掉分割區內容（M5 整顆替換 rootfs） |

### 為什麼 Linux 不用固定位址

1. **儲存裝置太多樣。** 同一個 kernel 要能從 SD、USB、NVMe、網路開機，裝置大小、磁區大小都不同。用名字加上分割表，換了媒體只要改 `root=`。
2. **rootfs 是檔案系統，不是一段連續的程式。** `/sbin/init` 這個檔案的內容，可能散落在 ext4 分割區裡的好幾個區塊。只有透過檔案系統的 inode 才找得到它，根本沒有一個「起始位址」可以跳。
3. **有 MMU 和虛擬記憶體。** 程式被讀進 RAM 的哪個實體位置不重要，MMU 會讓每個行程都看到同樣的虛擬位址。MCU（Cortex-M4）沒有 MMU，所以程式必須在編譯時就決定好位址。
4. **SD 卡本身也在做轉換。** 主機看到的磁區號碼（LBA）是 SD 卡控制器提供的邏輯位址，控制器內部的 FTL 會為了 wear leveling 不斷搬移資料。「physical address」在 SD 卡上對我們來說是看不到的。

### 類比真正成立的地方

```mermaid
flowchart LR
    subgraph STM["STM32 flash 規劃（M1、M3 會用到）"]
        direction TB
        S0["bootloader<br/>0x08000000"] --- S1["app slot A"] --- S2["app slot B"] --- S3["設定資料"]
    end
    subgraph SD["SD 卡分割區（M0 → M5）"]
        direction TB
        D0["MBR 分割表"] --- D1["p1 boot<br/>kernel、config.txt"] --- D2["p2 rootfs A"] --- D3["p3 rootfs B（M5）"] --- D4["p4 data（M5）"]
    end
    S0 -.->|"像"| D1
    S1 -.->|"像"| D2
    S2 -.->|"像"| D3
    S3 -.->|"像"| D4
```

把「儲存空間切成幾塊，各放不同用途」這個**規劃層次**拿來類比，是對的，而且到 M3、M5 會更明顯：A/B 兩份 rootfs，就是 MCU 雙 bank、MCUboot slot0／slot1 的 Linux 版本。差別只在於「怎麼找到那一塊」：MCU 靠位址，Linux 靠分割表和名字。

另一個成立的地方是 **kernel 本身**：EEPROM bootloader 把 kernel `Image` 從 p1 讀進 RAM 的某個位址，然後跳到它的進入點，這和 MCU bootloader 跳到 app 很像。只是跳過去之後，kernel 就靠名字、不再靠位址了。

### 自己看看

L2 建完後，在主機上：

| 指令 | 意思 | 為什麼要打 |
|---|---|---|
| `fdisk -l output-upstream/images/sdcard.img` | `fdisk -l` 讀取並列出分割表；對映像檔操作不需要 sudo | 看 p1、p2 各從第幾個磁區（Start）開始、多大、類型是什麼。這就是「分割區起點」真正被記錄的地方：分割表，不是程式碼 |
| `cat buildroot/board/raspberrypi/genimage.cfg.in` | genimage 的配方 | 對照上面的輸出：配方裡只寫了「有哪些分割區、放什麼映像」，沒有寫起始位址，位址是 genimage 自動算出來的 |
| `cat output-upstream/images/rpi-firmware/cmdline.txt` | kernel 參數 | 看 `root=` 用的是名字，不是位址 |

M1 寫 STM32 韌體時，再對照 linker script 的 `MEMORY` 區塊，就能看到 MCU 那一側的位址是怎麼寫死的。

### ARM 一定從實體位址 0x0 開機嗎？

> 來源：M0 L3 讀開機 log 時 Anthony 問（2026-12-16）。

**答案：MCU（Cortex-M）是，Cortex-A 不一定。Pi 5 剛好也從 0x0 開始，但原因和 MCU 不同。**

```mermaid
flowchart TB
    subgraph M["Cortex-M（STM32F4）"]
        direction TB
        M1["上電"] --> M2["硬體從 0x00000000 讀兩個字<br/>[0x0] 初始 SP、[0x4] reset handler"]
        M2 --> M3["0x0 其實是別名<br/>BOOT0/BOOT1 決定對應到<br/>flash 0x08000000、system memory 或 SRAM"]
    end
    subgraph A["Cortex-A76（Pi 5）"]
        direction TB
        A1["上電：A76 先不跑<br/>BootROM、EEPROM bootloader 先跑"] --> A2["firmware 把 BL31（armstub）<br/>放到 DRAM 實體 0x0"]
        A2 --> A3["放開 A76：從 reset 位址開始<br/>RVBAR，由 SoC 設計決定"]
        A3 --> A4["BL31 在 EL3 執行<br/>降到 EL2，跳到 kernel Image"]
    end
```

MCU 的「從 0x0 開始」是**架構規定**；Cortex-A 的起點是**晶片廠決定**的，Pi 5 的 firmware 再把要跑的程式放到那裡。

- **Cortex-M 是架構規定的。** ARMv7-M 規定 reset 時，硬體從 vector table 讀初始 stack pointer（位址 0x0）和 reset handler（位址 0x4）。vector table 預設在 0x0。STM32 再用 BOOT0／BOOT1 腳位決定 0x0 是哪一塊記憶體的**別名**：正常開機時對應到 flash `0x08000000`，所以你的程式其實放在 0x08000000，只是也能從 0x0 讀到。
- **Cortex-A（AArch64）不是固定的。** 架構只說 reset 後 PC 等於 `RVBAR_EL3`（Reset Vector Base Address Register）的值，而這個值是**實作定義**的：Cortex-A76 有一組 `RVBARADDR` 輸入訊號，由 SoC 廠在設計晶片時接死。所以不同的 Cortex-A 晶片，起點可能不同。
- **Pi 5 的 Cortex-A76 根本不是第一個跑的。** 上電時先跑的是 BootROM 和 EEPROM bootloader（log 裡的 `RPi: BOOTSYS`、`RPi: BOOTLOADER`），它們初始化 DRAM、讀 SD 卡、把檔案載入記憶體，最後才放開 A76。這兩段跑在哪顆處理器上（推測是 VideoCore），**待驗證**。
- **Pi 5 的 0x0 放的是 BL31，不是 kernel。** firmware 把 ARM Trusted Firmware 的 BL31（也叫 armstub）放在 DRAM 的實體 0x0。A76 放開後先執行它，在最高權限 EL3 設定好安全相關的東西，再降到 EL2 跳去 kernel。證據在你的 log 裡：

```text
NOTICE:  BL31: v2.6(release):v2.6-239-g2a9ede0bd                                  ← BL31 在 kernel 之前執行
[0.000000] OF: reserved mem: 0x0000000000000000..0x000000000007ffff (512 KiB) nomap non-reusable atf@0
                                                                                   ← 0x0 起 512 KiB 保留給 ATF，kernel 不能用
[0.002647] CPU: All CPU(s) started at EL2                                          ← BL31 把 CPU 交給 kernel 時在 EL2
```

**容易誤會的一行：** `Booting Linux on physical CPU 0x0000000000 [0x414fd0b1]` 的 `0x0` **不是位址**，是 CPU 編號（從 `MPIDR` 暫存器讀出的「第 0 顆核心」）。後面的 `0x414fd0b1` 是 `MIDR`（CPU 型號暫存器）：`0x41` = ARM 公司，`0xd0b` = Cortex-A76。

**和這份筆記主題的關係：** 不管哪一種，「從固定位址開始」都只發生在最前面那一小段。MCU 從 0x0 一路跑到 `main()` 都靠位址；Pi 5 在 BL31 跳到 kernel 之後，kernel 開啟 MMU，之後全部用虛擬位址，找檔案靠名字（[三層位址](virtual-vs-physical-address.md)）。

## 相關

**用在哪幾課**

- [M0 L0 嵌入式 Linux 的全貌](../m0/l0-big-picture/README.md)：課後提問
- 之後：M0 L2 用 `fdisk -l` 看分割表；M0 L5 寫 `cmdline.txt` 的 `root=`；M1 STM32 linker script；M3 STM32 雙 slot；M5 A/B 分割區

**相關觀念**

- [Root filesystem（rootfs）](rootfs.md)
- [Linux 的三層位址](virtual-vs-physical-address.md)：MCU 的 `.map` 在 Linux 對應什麼、實體位址看得到嗎
- [Pi 5 的開機鏈](pi5-boot-chain.md)
- [SD 卡裝置名稱](sd-card-device-names.md)：`mmcblk0p2` 這個名字是怎麼來的

**文件**

- [docs/architecture.md](../../docs/architecture.md#4-sd-卡分割區配置) 圖 4：SD 卡分割區配置

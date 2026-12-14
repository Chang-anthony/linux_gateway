# Linux 的三層位址：虛擬記憶體、實體記憶體、儲存區塊

> 來源：M0 L2 開始前的提問：「MCU 用 .map 看 function 在 flash 的位址；Linux 的 physical 那邊是 kernel 幫我們處理好的，我們改不到也看不到嗎？」。2026-12-12。

## 重點

- MCU 的 `.map` 檔列出每個 function 在 flash 的**實體位址**，因為 Cortex-M 沒有 MMU，程式看到的位址就是實體位址。
- Linux 有三層「位址」：**虛擬記憶體位址**（程式看到的）、**實體記憶體位址**（RAM 與周邊暫存器的真實位置）、**儲存區塊位址**（檔案存在磁碟的哪裡）。
- **看得到嗎？** 大部分看得到：虛擬位址任何人都能看（`/proc/<pid>/maps`）；實體位址要 **root** 才看得到（一般使用者看到的都是 0）；儲存區塊一般使用者就看得到（`filefrag`）。只有 SD 卡內部 NAND 的實際位置完全看不到。
- **改得到嗎？** 一般程式改不到，這是 MMU 刻意提供的保護。但寫 kernel 和 Device Tree 的人可以，**M2 就會做**：Device Tree 寫出 UART 暫存器的實體位址，driver 用 `ioremap()` 把它對應進 kernel 的虛擬位址空間。
- Linux 也有 `.map`：kernel 的 `System.map`、執行時的 `/proc/<pid>/maps`、ELF 的 `readelf`、`nm`。差別在於裡面大多是**虛擬位址**。

## 為什麼

```mermaid
flowchart TB
    subgraph USER["一般程式看到的（虛擬位址）"]
        V["0x58d9…（cat 的程式碼）<br/>0x731e…（libc）<br/>0x7ffc…（stack）"]
    end
    subgraph KERNEL["kernel 管理"]
        MMU["MMU + page table<br/>虛擬 → 實體"]
        DT["Device Tree<br/>周邊暫存器的實體位址"]
    end
    subgraph PHYS["實體記憶體位址"]
        RAM["RAM"]
        IO["周邊暫存器<br/>UART、GPIO…"]
    end
    subgraph DISK["儲存區塊位址"]
        LBA["分割區內的區塊號碼<br/>（filefrag 看得到）"]
        NAND["SD 卡內部 NAND<br/>（控制器的 FTL 管理，看不到）"]
        LBA --> NAND
    end
    V -->|"每次存取都經過"| MMU --> RAM
    DT -->|"driver 用 ioremap 對應"| IO
    RAM <-->|"kernel 讀寫檔案"| LBA
```

程式永遠只看到虛擬位址；虛擬到實體這一段由 kernel 和 MMU 負責，儲存區塊到 NAND 這一段由 SD 卡控制器負責。

### 三層位址：誰管、看得到嗎、改得到嗎

| 層 | 誰管理 | 一般使用者看得到嗎 | 誰能改 | MCU 上的對應 |
|---|---|---|---|---|
| 虛擬記憶體位址 | kernel 為每個行程各建一份 | ✅ `/proc/<pid>/maps` | 程式自己（`mmap`、`malloc`），範圍由 kernel 分配 | 不存在（沒有 MMU） |
| 實體記憶體位址 | kernel（page table）、硬體 | ⚠️ 要 root：`/proc/iomem`、`/proc/kallsyms` | kernel、Device Tree、driver | `.map` 裡的位址、reference manual 的 memory map |
| 儲存區塊位址 | 檔案系統（ext4） | ✅ `filefrag -v`、`fdisk -l` | 檔案系統決定，genimage 決定分割區 | flash sector |
| NAND 實體頁面 | SD 卡控制器（FTL） | ❌ 完全看不到 | 沒人能改 | 不存在（NOR flash 直接定址） |

### 為什麼要有虛擬位址？

在 MCU 上，所有程式碼共用同一份位址空間，任何一行程式都能寫到任何位址，寫錯一個指標可能就把別人的資料蓋掉。這在只有一個韌體的 MCU 上可以接受，但 Linux 同時跑上百個行程：

1. **隔離**：每個行程都有自己的虛擬位址空間，A 行程的 `0x1000` 和 B 行程的 `0x1000` 是不同的實體記憶體。一個程式壞掉不會影響其他程式，也不會影響 kernel。
2. **不必在編譯時決定位址**：MCU 要用 linker script 把程式放在固定位址；Linux 程式可以被載入到任何實體位置，MMU 負責對應。
3. **安全**：實體位址和 kernel 位址如果洩漏，攻擊者就能更精準地發動攻擊。所以一般使用者看 `/proc/iomem`、`/proc/kallsyms` 只會看到 0；連虛擬位址每次執行都會隨機變動（ASLR）。

所以「改不到」不是限制，而是設計目的：一般程式**不應該**碰實體位址。需要碰的人（driver 開發者）有正式的管道。

### 為什麼看不到 SD 卡內部？

SD 卡是一台小電腦：裡面有一顆控制器，負責 wear leveling、壞區塊管理，對外只提供「第 N 個區塊」這種邏輯位址。主機寫入同一個區塊兩次，資料實際上可能寫到 NAND 的兩個不同地方。這層轉換在卡片的韌體裡，主機完全看不到，也沒有必要看到。

### M2 會從這裡接回你的 MCU 經驗

MCU 上寫 UART 是直接存取暫存器位址（例如 STM32F4 USART1 在 `0x40011000`）。Linux driver 也要存取暫存器，只是多了一步：

```mermaid
flowchart LR
    DT["Device Tree<br/>reg = 實體位址、大小"] --> DRV["driver probe()<br/>devm_ioremap_resource()"] --> VA["kernel 虛擬位址<br/>readl()/writel() 存取"]
```

Device Tree 告訴 kernel 這個周邊的暫存器在哪個實體位址，driver 用 `ioremap` 取得對應的虛擬位址，再讀寫暫存器。M2 的 SPI driver 透過現成的 SPI controller driver 傳輸，自己通常不需要 ioremap，但讀 Pi 5 的 Device Tree 時就會看到這些實體位址。

### 自己看看（在你的 Ubuntu 上）

| 指令 | 意思 | 為什麼要打 |
|---|---|---|
| `cat /proc/self/maps` | `/proc/self` 指向「正在讀它的行程」，也就是這個 `cat`；`maps` 列出它的虛擬記憶體配置 | 這就是執行時的 `.map`：程式碼、libc、heap、stack 各在哪段虛擬位址、權限是什麼。連續打兩次，位址會不一樣（ASLR） |
| `head /proc/iomem` | 列出實體位址空間的用途：RAM、PCI、ROM… | 一般使用者看到的全是 `00000000`，這就是「kernel 不讓你看」的證據 |
| `sudo head /proc/iomem` | 同上，以 root 執行 | 看到真正的實體位址，相當於 PC 的 memory map |
| `filefrag -v /usr/bin/ls` | 列出這個檔案存在分割區的哪些區塊（extent） | `physical_offset` 是分割區內的區塊號碼，不是 NAND 的實體位置 |
| `readelf -h /usr/bin/ls` | 讀 ELF 標頭 | `Entry point address` 是程式的進入點（虛擬位址），對應 MCU 的 Reset_Handler |
| `head /boot/System.map-$(uname -r)` | kernel 的符號表檔案 | Linux kernel 的 `.map`；一般使用者可能讀不到 |

```text
# 2026-12-12 在主機上的實際輸出（節錄）
$ cat /proc/self/maps
58d913b47000-58d913b4c000 r-xp 00002000 103:02 35914316   /usr/bin/cat          ← 程式碼（x = 可執行）
58d946531000-58d946552000 rw-p 00000000 00:00 0          [heap]
731e0d828000-731e0d9b0000 r-xp 00028000 103:02 35942356   /usr/lib/x86_64-linux-gnu/libc.so.6
7ffc08c0b000-7ffc08c2d000 rw-p 00000000 00:00 0          [stack]

$ head -3 /proc/iomem          ← 非 root：位址被隱藏
00000000-00000000 : Reserved
00000000-00000000 : System RAM
00000000-00000000 : Reserved

$ filefrag -v /usr/bin/ls
 ext:     logical_offset:        physical_offset: length:
   0:        0..      34:  143708035.. 143708069:     35:
```

## 相關

**用在哪幾課**

- [M0 L0 嵌入式 Linux 的全貌](../m0/l0-big-picture/README.md)：課後提問
- 之後：M0 L2 讀 kernel 的 `System.map`（`output-upstream/build/linux-*/System.map`）；M2 Device Tree 與 driver；用 `/proc/<pid>/maps` 除錯自己的 user-space 程式

**相關觀念**

- [MMU](mmu.md)：虛擬 → 實體這一段是怎麼翻譯的
- [MCU 用位址，Linux 用名字](mcu-vs-linux-boot-addressing.md)：開機時怎麼找到下一階段
- [Root filesystem（rootfs）](rootfs.md)：檔案系統的樹狀結構
- [SD 卡裝置名稱](sd-card-device-names.md)

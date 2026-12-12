# MMU（記憶體管理單元）：虛擬位址怎麼變成實體位址

> 來源：M0 L2 開始前的提問：「MMU 是什麼？」（接在[三層位址](virtual-vs-physical-address.md)之後）。2026-12-12。

## 重點

- MMU 是 **CPU 裡的硬體**：程式每一次存取記憶體，MMU 都會把虛擬位址**即時翻譯**成實體位址。
- 翻譯依據的是 **page table**（頁表）：kernel 在 RAM 裡為每個行程建一份，以 **page**（通常 4 KB）為單位記錄「這段虛擬位址對應到哪段實體位址、權限是什麼」。
- MMU 同時**檢查權限**：讀、寫、執行、user／kernel。違反權限，或存取沒有對應的位址，就會產生 **page fault**，交給 kernel 處理；程式真的寫錯時，kernel 送出 `SIGSEGV`，也就是 `Segmentation fault`。
- **STM32F4（Cortex-M4）只有 MPU**：MPU 只能把幾個區域設定成可讀、可寫、可執行，**不做位址翻譯**。所以完整的 Linux 需要 Cortex-A（Pi 5 的 Cortex-A76），MCU 只能跑 RTOS 或裸機程式。
- 有了 MMU，Linux 才能做到：行程互相隔離、多個程式共用同一份 libc、程式不用整個載入 RAM 就能執行、記憶體不夠時把 page 暫存到磁碟。

## 為什麼

### 一次記憶體存取的流程

```mermaid
flowchart LR
    CPU["CPU 執行指令<br/>讀取虛擬位址 0x7ffc…"] --> TLB{"TLB<br/>（MMU 內的翻譯快取）<br/>有記錄嗎？"}
    TLB -->|"有：直接得到實體位址"| RAM["存取實體 RAM"]
    TLB -->|"沒有"| WALK["查 page table<br/>（在 RAM 裡，kernel 建立的）"]
    WALK -->|"有對應、權限也符合"| FILL["填入 TLB"] --> RAM
    WALK -->|"沒有對應或權限不符"| PF["page fault<br/>CPU 跳進 kernel"]
    PF -->|"合法：例如這個 page 還沒載入"| LOAD["kernel 從磁碟讀進來<br/>更新 page table"] --> WALK
    PF -->|"非法：例如讀位址 0"| SEGV["送出 SIGSEGV<br/>Segmentation fault"]
```

大部分存取都會在 TLB 命中，所以翻譯幾乎不花時間；只有第一次存取，或存取了不該存取的地方，才需要 kernel 介入。

### 用 MCU 的經驗來理解

在 STM32 上，CPU 送出的位址會直接送上匯流排：`0x20000000` 就是 SRAM 的第一個 byte。MMU 等於在 CPU 和匯流排之間**插了一張對照表**：

| | STM32F4（Cortex-M4） | Pi 5（Cortex-A76） |
|---|---|---|
| CPU 送出的位址 | 實體位址，直接上匯流排 | 虛擬位址，先經過 MMU 翻譯 |
| 保護機制 | **MPU**：最多 8 個區域，設定權限，不翻譯 | **MMU**：每個 page 都可以設定對應與權限 |
| 對照表有幾份 | 沒有（MPU 設定全系統一份） | **每個行程一份** page table，切換行程時 kernel 會切換使用的表 |
| 寫錯指標的後果 | 可能默默蓋掉別的資料，或觸發 HardFault | 觸發 page fault，只有那個程式被 kill，其他程式和 kernel 不受影響 |
| 程式放在哪 | linker script 決定，編譯時固定 | kernel 執行時才分配，程式不需要知道 |

### MMU 讓這些事成為可能

```mermaid
flowchart LR
    subgraph A["行程 A（daemon）"]
        AV1["虛擬 0x400000<br/>自己的程式碼"]
        AV2["虛擬 0x7f00…<br/>libc"]
    end
    subgraph B["行程 B（sshd）"]
        BV1["虛擬 0x400000<br/>自己的程式碼"]
        BV2["虛擬 0x7f80…<br/>libc"]
    end
    subgraph P["實體 RAM"]
        P1["A 的程式碼"]
        P2["B 的程式碼"]
        P3["libc（只有一份）"]
    end
    AV1 --> P1
    BV1 --> P2
    AV2 --> P3
    BV2 --> P3
```

兩個行程用**同一個虛擬位址**，卻對應到不同的實體記憶體（互相隔離）；兩個行程用**不同的虛擬位址**，卻共用同一份 libc（節省記憶體）。

1. **隔離**：A 的 page table 根本沒有 B 的記憶體，所以 A 怎麼寫都碰不到 B。
2. **共用**：libc、BusyBox 這類大家都用的程式碼，在實體 RAM 只放一份，再對應到每個行程。
3. **需要時才載入（demand paging）**：執行一個程式時，kernel 只先建好 page table，並不會把整個檔案讀進 RAM。程式碰到哪一頁，才由 page fault 觸發讀取。所以一個程式的「虛擬大小」常常遠大於「實際佔用的 RAM」。
4. **權限**：程式碼頁設成「可執行、不可寫」，資料頁設成「可寫、不可執行」，可以擋住很多攻擊手法。kernel 的記憶體設成 user 模式不可存取。

### Page 大小：Pi 5 上的實際例子

page 的大小由 kernel 編譯時決定。你的 Ubuntu 主機是 4 KB。Pi 5 比較特別：

- Raspberry Pi 官方的 Pi 5 kernel 設定預設用 **16 KB page**（效能較好）。
- Buildroot 的 `raspberrypi5_defconfig` 用 `board/raspberrypi/linux-4k-page-size.fragment`，把它改回 **4 KB**（`CONFIG_ARM64_4K_PAGES=y`）。
- **為什麼改回 4 KB：待驗證。** 推測是相容性問題（有些軟體假設 page 一定是 4 KB），但還沒有證據。驗證方式見下方「驗證」。

> 更正紀錄：`docs/m0-buildroot.md` 原本寫「Pi 5 專用 16K page kernel」，查證 fragment 後更正為 4K（2026-12-12）。

### 自己看看（在你的 Ubuntu 上）

| 指令 | 意思 | 為什麼要打 |
|---|---|---|
| `getconf PAGESIZE` | 查詢系統的 page 大小（bytes） | 確認 MMU 翻譯的單位，主機是 `4096` |
| `grep -m1 'address sizes' /proc/cpuinfo` | CPU 支援多少位元的實體、虛擬位址 | 看 MMU 能定址的範圍；`-m1` 只顯示第一筆，因為每個核心都會列一次 |
| `grep -E 'VmSize\|VmRSS' /proc/self/status` | `VmSize` 是虛擬記憶體總大小，`VmRSS` 是實際在 RAM 裡的大小 | 親眼看到 demand paging：虛擬大小遠大於實際佔用 |
| `python3 -c "import ctypes; ctypes.string_at(0)"` | 讓 Python 讀取位址 0 | 刻意觸發非法的 page fault，看到 `Segmentation fault`；只會讓這個 Python 結束，不影響系統 |

```text
# 2026-12-12 在主機上的實際輸出
$ getconf PAGESIZE
4096
$ grep -m1 'address sizes' /proc/cpuinfo
address sizes	: 48 bits physical, 48 bits virtual
$ grep -E 'VmSize|VmRSS' /proc/self/status
VmSize:	 1346356 kB      ← 虛擬：約 1.3 GB
VmRSS:	    6872 kB      ← 實際在 RAM：不到 7 MB
$ python3 -c "import ctypes; ctypes.string_at(0)"
Segmentation fault      (core dumped)
$ echo $?
139                     ← 128 + 11，11 就是 SIGSEGV
```

## 驗證

| 要驗證的說法 | 怎麼驗證 | 狀態 |
|---|---|---|
| Buildroot 的 Pi 5 kernel 用 4 KB page | L2 建完後 `grep PAGES output-upstream/build/linux-*/.config`，應該只有 `CONFIG_ARM64_4K_PAGES=y`；L3 在 Pi 5 上 `getconf PAGESIZE` 應為 `4096` | 待 L2、L3 |
| Buildroot 改回 4 KB 是為了相容性 | `git -C buildroot log --format='%h %s%n%b' -- board/raspberrypi/linux-4k-page-size.fragment`：看加入這個檔案的 commit message 怎麼說 | 待驗證 |
| Raspberry Pi 官方的 Pi 5 kernel 預設 16 KB page | L2 建完後 `grep PAGES output-upstream/build/linux-*/arch/arm64/configs/bcm2712_defconfig` | 待 L2 |
| 程式的虛擬大小遠大於實際佔用 | 上面的 `VmSize`／`VmRSS` | ✅ 2026-12-12 |

## 相關

**用在哪幾課**

- [M0 L0 嵌入式 Linux 的全貌](../m0/l0-big-picture/README.md)：課後提問
- 之後：M0 L3 在 Pi 5 上確認 page 大小；M2 driver 用 `ioremap` 建立對應；M3 daemon 出現 segfault 時除錯

**相關觀念**

- [Linux 的三層位址](virtual-vs-physical-address.md)：MMU 負責其中「虛擬 → 實體」這一段
- [MCU 用位址，Linux 用名字](mcu-vs-linux-boot-addressing.md)

**文件**

- Arm Cortex-M4 Technical Reference Manual：MPU 章節（和 MMU 對照）

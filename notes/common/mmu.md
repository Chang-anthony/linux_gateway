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
    subgraph A["行程 A（服務）"]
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

### 寫到位址 0 會怎樣：STM32 vs Linux

```mermaid
flowchart TB
    subgraph STM["STM32F4：位址直接上匯流排"]
        direction LR
        S1["*(uint32_t*)0"] --> S2["0x00000000<br/>= flash 的別名（BOOT0=0 時）"]
        S2 -->|"讀"| S3["讀到向量表第一個字<br/>（初始 SP）<br/>❗ 不會出錯，默默拿到錯的值"]
        S2 -->|"寫"| S4["flash 不能直接寫<br/>匯流排回報錯誤 → BusFault／HardFault<br/>（待驗證）"]
        S5["寫到合法的 SRAM 位址<br/>（例如別的變數）"] --> S6["❗ 完全不會出錯<br/>資料被默默蓋掉"]
    end
    subgraph LNX["Linux：位址先經過 MMU"]
        direction LR
        L1["*(int*)0"] --> L2["MMU 查這個行程的 page table"]
        L2 --> L3["位址 0 附近根本沒有對應<br/>（kernel 刻意保留不對應）"]
        L3 --> L4["page fault → kernel 判定非法<br/>→ 只對這個行程送 SIGSEGV"]
    end
```

STM32 上**最危險的不是 HardFault，而是不會出錯的情況**；Linux 上，一個行程不管怎麼寫錯，都碰不到別人的記憶體。

**STM32 這一側：**

- **沒有「搶佔」或「擁有」的概念。** MCU 上任何程式碼都可以存取任何位址，硬體不知道某個位址「屬於誰」。會不會出錯，只取決於那個位址**硬體上能不能用那種方式存取**。
- **讀位址 0 不會出錯。** STM32F4 在 BOOT0=0 時，`0x00000000` 是 flash（`0x08000000`）的別名，讀出來是向量表的第一個字（初始 SP）。null pointer 的讀取在 Cortex-M 上會默默成功，這也是 MCU 除錯的經典陷阱。
- **寫位址 0 通常會 fault。** flash 不能用一般的 store 指令寫入，匯流排會回報錯誤，產生 BusFault；BusFault 沒有啟用時會升級成 HardFault。（**待驗證**：M1 在實機上寫一次，看 `SCB->CFSR` 的哪個位元被設起來。）
- **寫錯成另一個合法 SRAM 位址才是最糟的情況**：完全不會 fault，別的變數或 stack 被默默蓋掉，症狀可能在很久以後才在別的地方出現。
- 可以用 MPU 把位址 0 附近設成不可存取，提早抓到 null pointer。Zephyr 等 RTOS 就有這個選項。

**Linux 這一側：**

- 每個行程的 page table 裡，**位址 0 附近刻意不建立對應**，大小由 `vm.mmap_min_addr` 決定（主機上是 `65536`，也就是前 64 KB）。
- 所以 `*(int*)0` 一定會產生 page fault，kernel 查不到合法的理由，就對**這個行程**送出 `SIGSEGV`。
- 其他行程不受影響，**不是因為 kernel 檢查到「那個實體位址有人在用」**，而是因為每個行程只有自己的 page table：A 的表裡根本沒有指向 B 實體記憶體的項目，A 寫任何虛擬位址都翻譯不到 B 那裡去。隔離是由「表的內容」保證的，不是每次存取時再去檢查。

### Page 大小：Pi 5 上的實際例子

page 的大小由 kernel 編譯時決定。你的 Ubuntu 主機是 4 KB。Pi 5 比較特別：

- Raspberry Pi 官方的 Pi 5 kernel 設定預設用 **16 KB page**（效能較好）。
- Buildroot 的 `raspberrypi5_defconfig` 用 `board/raspberrypi/linux-4k-page-size.fragment`，把它改回 **4 KB**（`CONFIG_ARM64_4K_PAGES=y`）。
- **為什麼改回 4 KB：待驗證。** 推測是相容性問題（有些軟體假設 page 一定是 4 KB），但還沒有證據。驗證方式見下方「驗證」。

> 更正紀錄：`docs/m0-buildroot.md` 原本寫「Pi 5 專用 16K page kernel」，查證 fragment 後更正為 4K（2026-12-12）。

**陷阱：kernel 名字寫 16k，實際是 4K。** L3 開機時 `uname -a` 顯示 `6.12.61-v8-16k`。這個 `-v8-16k` 只是 `bcm2712_defconfig` 裡的版本標籤 `CONFIG_LOCALVERSION="-v8-16k"`；Buildroot 的 fragment 只改了 page 大小，沒改這個標籤，所以名字留下來了。`.config` 裡同時有 `CONFIG_LOCALVERSION="-v8-16k"` 和 `CONFIG_ARM64_4K_PAGES=y`。**名字是人取的字串，設定才是事實**；要確認 page 大小，看 `.config` 或在板子上量。

> 更正紀錄（2026-12-16）：驗證表原本寫「在 Pi 5 上 `getconf PAGESIZE`」。上游映像的 BusyBox 沒有 `getconf` applet，改用 `grep KernelPageSize /proc/self/smaps`。

### 自己看看（在你的 Ubuntu 上）

| 指令 | 意思 | 為什麼要打 |
|---|---|---|
| `getconf PAGESIZE` | 查詢系統的 page 大小（bytes） | 確認 MMU 翻譯的單位，主機是 `4096` |
| `grep -m1 'address sizes' /proc/cpuinfo` | CPU 支援多少位元的實體、虛擬位址 | 看 MMU 能定址的範圍；`-m1` 只顯示第一筆，因為每個核心都會列一次 |
| `grep -E 'VmSize\|VmRSS' /proc/self/status` | `VmSize` 是虛擬記憶體總大小，`VmRSS` 是實際在 RAM 裡的大小 | 親眼看到 demand paging：虛擬大小遠大於實際佔用 |
| `python3 -c "import ctypes; ctypes.string_at(0)"` | 讓 Python 讀取位址 0 | 刻意觸發非法的 page fault，看到 `Segmentation fault`；只會讓這個 Python 結束，不影響系統 |

**mmap 實驗：親眼看 demand paging**

```bash
python3 -I - <<'PY'
import mmap
def vm():
    return {l.split(':')[0]: l.split(':')[1].strip()
            for l in open('/proc/self/status') if l.startswith(('VmSize', 'VmRSS'))}
print("開始      ", vm())
m = mmap.mmap(-1, 500 << 20)          # 向 kernel 要 500 MB 的匿名記憶體
print("映射 500MB", vm())
for i in range(0, 500 << 20, 4096):   # 每一頁（4096 bytes）寫一個 byte
    m[i] = 1
print("全部碰過  ", vm())
PY
```

| 部分 | 意思 |
|---|---|
| `python3 -I -` | 從標準輸入讀程式；`-I` 是隔離模式，不載入目前目錄的模組 |
| `<<'PY' … PY` | heredoc：把兩個 `PY` 之間的文字當成輸入；加引號表示 shell 不展開裡面的 `$` |
| `mmap.mmap(-1, 500 << 20)` | `-1` 表示不對應任何檔案（匿名記憶體）；`500 << 20` 是 500 × 2²⁰ = 500 MB |
| `range(0, 500 << 20, 4096)` | 每次跳一個 page，每頁只碰一個 byte |

**為什麼要跑：** 預測三行的差別再執行。`mmap` 只是請 kernel 在 page table 預留一段虛擬位址，**還沒有分配任何實體 RAM**；直到每一頁第一次被寫入，觸發 page fault，kernel 才真的分配 RAM。

```text
# 2026-12-14 在主機上的實際輸出
開始       {'VmSize': '20496 kB', 'VmRSS': '9616 kB'}
映射 500MB {'VmSize': '532496 kB', 'VmRSS': '9680 kB'}    ← 虛擬多了 500 MB，RAM 幾乎沒變
全部碰過   {'VmSize': '532496 kB', 'VmRSS': '521680 kB'}  ← 每一頁都碰過，RAM 才真的被佔用
```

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
| Buildroot 的 Pi 5 kernel 用 4 KB page | L2 建完後 `grep PAGES output-upstream/build/linux-*/.config`，應該只有 `CONFIG_ARM64_4K_PAGES=y`；在 Pi 5 上 `grep KernelPageSize /proc/self/smaps \| head -1` 應為 `4 kB` | ✅ 2026-12-14（Claude）：`.config` 為 `CONFIG_ARM64_4K_PAGES=y`；Pi 5 上的確認待 Anthony（注意 `uname` 顯示 `-v8-16k` 是誤導的標籤） |
| Buildroot 改回 4 KB 是為了相容性 | ① `git -C buildroot log --follow --format='%h %an %ad%n%s%n%b' -- board/raspberrypi/linux-4k-page-size.fragment`；② 若 commit message 沒寫，就到 Buildroot mailing list 找這個 patch 的討論（patch 標題：`configs: add raspberrypi 5 defconfig`，2024-02） | ① 已查（Anthony，2026-12-14）：只有 `d9a0954` 一個 commit，訊息只寫「add raspberrypi 5 defconfig」，**沒有說明原因**；`board/raspberrypi/readme.txt` 也沒提到。仍**待驗證**，下一步查 mailing list |
| Raspberry Pi 官方的 Pi 5 kernel 預設 16 KB page | L2 建完後 `grep PAGES output-upstream/build/linux-*/arch/arm64/configs/bcm2712_defconfig` | ✅ 2026-12-14（Claude）：`CONFIG_ARM64_16K_PAGES=y` |
| 程式的虛擬大小遠大於實際佔用 | 上面的 `VmSize`／`VmRSS` | ✅ 2026-12-12（Claude）；✅ 2026-12-14（Anthony：VmSize 9288 kB、VmRSS 2436 kB） |
| 記憶體要「碰到」才真的佔用 RAM | 下方 mmap 實驗：映射 500 MB 後 VmSize 增加、VmRSS 不變；逐頁寫入後 VmRSS 才增加 | ✅ 2026-12-14（Claude） |
| Linux 刻意不對應位址 0 附近 | `cat /proc/sys/vm/mmap_min_addr` | ✅ 2026-12-14：`65536` |
| STM32F4 讀位址 0 不會 fault、寫會 fault | M1 在實機上分別讀、寫一次，看結果與 `SCB->CFSR` | 待 M1 |

## 相關

**用在哪幾課**

- [M0 L0 嵌入式 Linux 的全貌](../m0/l0-big-picture/README.md)：課後提問
- 之後：M0 L3 在 Pi 5 上確認 page 大小；M2 driver 用 `ioremap` 建立對應；自己的程式出現 segfault 時除錯

**相關觀念**

- [Linux 的三層位址](virtual-vs-physical-address.md)：MMU 負責其中「虛擬 → 實體」這一段
- [MCU 用位址，Linux 用名字](mcu-vs-linux-boot-addressing.md)

**文件**

- Arm Cortex-M4 Technical Reference Manual：MPU 章節（和 MMU 對照）

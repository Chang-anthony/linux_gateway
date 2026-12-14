# M0 L0：嵌入式 Linux 的全貌

> 狀態：完成（2026-12-12）。講義：[docs/m0-guide.md L0](../../../docs/m0-guide.md#l0嵌入式-linux-的全貌)。
> 下一課：[L1 固定 Buildroot 版本](../l1-pin-buildroot/README.md)

## 這課學到什麼

```mermaid
flowchart LR
    subgraph HOST["host：開發主機 x86_64"]
        BR["Buildroot<br/>defconfig + br2-external"]
        TC["toolchain<br/>交叉編譯器 + sysroot"]
        BR --> TC
    end
    IMG["sdcard.img<br/>kernel + rootfs"]
    subgraph PI["target：Pi 5 aarch64"]
        direction TB
        ROM["BootROM"] --> EBL["EEPROM bootloader"] --> CFG["config.txt"] --> K["kernel"] --> INIT["init"]
    end
    TC -->|"交叉編譯"| IMG -->|"燒錄"| CFG
```

左邊是**建置**（在主機上，由 Buildroot 決定系統裡有什麼），右邊是**開機**（在 Pi 5 上，四大件依序交棒）。這兩條線就是 L0 的全部內容。

- **建置這條線**：系統內容在主機上建置時就決定好（[映像式系統](../../common/image-based-system.md)），由交叉編譯產生 aarch64 程式（[交叉編譯](../../common/cross-compilation.md)）。
- **開機這條線**：BootROM → EEPROM bootloader → `config.txt` → kernel → init（[Pi 5 開機鏈](../../common/pi5-boot-chain.md)）。
- **兩條線的交會點**是 SD 卡：Buildroot 產生的 kernel 和 rootfs 放在上面，由 EEPROM bootloader 讀取。

重點整理：

- 嵌入式 Linux = toolchain + bootloader + kernel + rootfs，除錯時先判斷是哪一件的問題。
- host（x86 主機）負責編譯，target（Pi 5）負責執行；兩者的指令集和 C 函式庫都不同，所以要用交叉編譯。
- Buildroot 在建置時就決定系統裡有什麼，整個系統可以從 git 重建；apt 則是在板子上執行時才安裝。
- Pi 5 開機：BootROM → EEPROM bootloader → `config.txt` → kernel → init。

## 觀念筆記

這課用到的觀念都會在之後的課程反覆出現，所以都放在 `common/`：

| 觀念 | 一句話 |
|---|---|
| [嵌入式 Linux 的四大件](../../common/embedded-linux-components.md) | 四件各自解決什麼問題、怎麼用症狀縮小範圍 |
| [Root filesystem（rootfs）](../../common/rootfs.md) | 掛在 `/` 的檔案系統；和主機 Ubuntu 的 `/` 是同一個概念（課後提問補充） |
| [MCU 用位址，Linux 用名字](../../common/mcu-vs-linux-boot-addressing.md) | rootfs 不是固定位址的起始區（課後提問補充） |
| [Linux 的三層位址](../../common/virtual-vs-physical-address.md) | 實體位址由 kernel 管理，root 看得到，driver 開發者改得到（課後提問補充） |
| [MMU](../../common/mmu.md) | CPU 裡負責位址翻譯與權限檢查的硬體（課後提問補充） |
| [交叉編譯](../../common/cross-compilation.md) | host、target、tuple、sysroot |
| [映像式系統 vs 套件管理](../../common/image-based-system.md) | 系統內容「何時、何處」決定 |
| [Pi 5 的開機鏈](../../common/pi5-boot-chain.md) | 每一階段在哪裡、為什麼要分階段 |

## 自我檢查問答

**1. 四大件是什麼？Pi 5 的 bootloader 是哪一個？** ✅

- 我的回答：Toolchain、Bootloader、Kernel、Rootfs。Bootloader 是 Pi 5 自己的 EEPROM 出廠設定，從這裡決定要透過 USB 還是 SD 開機。
- 補充：EEPROM bootloader 之前還有一層燒死在 SoC 裡的 **BootROM**，它唯一的工作就是把 EEPROM bootloader 載起來。開機媒體的選擇由 `BOOT_ORDER` 決定。→ [Pi 5 的開機鏈](../../common/pi5-boot-chain.md)

**2. host 和 target 差在哪？為什麼不能直接用 Ubuntu 的 gcc？** ✅ 需補充

- 我的回答：平台不同，Pi 通常是 ARM，主機通常是 x86，編譯器產生的指令集不一樣。
- 補充：就算兩邊都是 ARM 也不行，因為程式要連結 **target 的 C 函式庫與標頭檔**（sysroot）。用錯的話會出現 `Exec format error` 或 `GLIBC_2.xx not found`。→ [交叉編譯](../../common/cross-compilation.md)

**3. `apt install mosquitto` 和在 Buildroot 加 mosquitto 差在哪？** ⚠️ 漏了關鍵

- 我的回答：Buildroot 比較輕量化，可以高度客製化需要的軟體。
- 訂正：「輕量、可客製」是結果，不是原因。根本差別在於**系統內容什麼時候、在哪裡決定**：apt 是在板子上、執行時一個一個裝 Debian 預先編好的 binary；Buildroot 是在主機上、建置時從原始碼編進映像，系統狀態存在 git 裡，可以重現、可以回滾。→ [映像式系統 vs 套件管理](../../common/image-based-system.md)

**4. Pi 5 開機時，第一個讀 SD 卡的是誰？讀的第一個檔案是什麼？** ✅

- 我的回答：板上的 bootloader，它會解析 `config.txt`。
- 補充：精確地說是 EEPROM bootloader。BootROM 只讀 EEPROM，不讀 SD 卡。

## 課後提問

**rootfs 可以理解成主機 Ubuntu 的根目錄嗎？** ✅ 方向對

- 補充：不只是「系統目錄的設定」，而是 kernel 以外的整個系統（init、指令、函式庫、設定、資料）。你的 Ubuntu rootfs 是 `/dev/nvme2n1p2`，Pi 5 上會是 `/dev/mmcblk0p2`。→ [rootfs](../../common/rootfs.md)

**rootfs 是不是像 MCU firmware 的 app 分割區，有固定的 physical address，只是我們把它當成整個系統的起始區？** ⚠️ 規劃層次對，定址方式不對

- 對的部分：SD 卡切成 boot、rootfs 幾塊，和 MCU flash 切成 bootloader、app、data 是同一種規劃；M5 的 A/B rootfs 就像 MCU 的雙 bank（M3 的 STM32 雙 slot 就是 MCU 版）。
- 不對的部分：Linux 不靠固定位址。kernel 依名字 `root=/dev/mmcblk0p2` 查 MBR 分割表找到分割區，再透過 ext4 依路徑找到 `/sbin/init`，讀進 RAM 執行。rootfs 不是「起始區」；真正的起點是 `/sbin/init` 這個檔案。分割區起點也只是 SD 卡提供的邏輯位址，不是 physical address。→ [MCU 用位址，Linux 用名字](../../common/mcu-vs-linux-boot-addressing.md)

**MCU 靠 flash 固定位址找 function（看 `.map` 就知道）；Linux 可以想成一個大型樹狀檔案系統，root 指向系統根目錄；physical 那邊 kernel 處理好了，我們改不到、也看不到嗎？** 前兩點 ✅，第三點 ⚠️

- `.map`：對。Cortex-M 沒有 MMU，`.map` 裡的位址就是實體位址。Linux 也有對應的東西（kernel 的 `System.map`、執行時的 `/proc/<pid>/maps`），但裡面大多是虛擬位址。
- 樹狀檔案系統：對，而且只有一棵樹。rootfs 是樹幹，其他檔案系統（boot 分割區、`/proc`、`/sys`、`/dev`）用 mount 接到樹上。→ [rootfs](../../common/rootfs.md)「Linux 是一棵樹」
- 看不到、改不到：**大多看得到，只是要有權限**。虛擬位址任何人都看得到；實體位址要 root（一般使用者看 `/proc/iomem` 全是 0）；檔案存在哪些區塊，用 `filefrag` 就看得到；只有 SD 卡內部 NAND 的位置完全看不到。一般程式改不到實體位址是 MMU 刻意提供的保護；寫 kernel、Device Tree 的人改得到，M2 就會碰到。→ [Linux 的三層位址](../../common/virtual-vs-physical-address.md)

**MMU 是什麼？**

- MMU 是 CPU 裡的硬體，每次存取記憶體都把虛擬位址翻成實體位址，依據 kernel 為每個行程建立的 page table，同時檢查權限；違規就產生 page fault，真的寫錯就是 `Segmentation fault`。STM32F4 只有 MPU（設定權限、不翻譯），所以跑不了完整的 Linux。→ [MMU](../../common/mmu.md)
- **Claude 的更正**：查 MMU 的 page 大小時，發現 `docs/m0-buildroot.md` 把 Buildroot 的 Pi 5 kernel 寫成 16K page，實際上是 4K（`linux-4k-page-size.fragment`），已更正。為什麼改成 4K，還待驗證。

**MMU 的驗證題（2026-12-14 回答）**

① `VmSize` 大、`VmRSS` 小，是因為要實際讀到才會載入記憶體嗎？ ✅

- 我的結果：`VmSize: 9288 kB`、`VmRSS: 2436 kB`。
- 補充：對，這就是 demand paging。兩個原因讓 VmSize 變大：(a) libc 等檔案整個被映射進位址空間，但只有用到的頁會讀進 RAM；(b) 程式預留了 heap、stack 的空間但還沒使用。也要注意 RSS 會把共用的 libc 頁算進每個行程，所以把所有行程的 RSS 加起來，會比實際使用的 RAM 多。實驗：[MMU 筆記的 mmap 實驗](../../common/mmu.md)。

② 查 fragment 的 commit：結果錯了，只看得到開發者？ ✅ 查得對，結論要精確一點

- 實際結果：只有一個 commit `d9a0954`（作者 Gaël PORTAY，2024-02-09），訊息只寫「configs: add raspberrypi 5 defconfig」，**沒有說明為什麼改成 4K**。
- 所以不是「推測錯了」，而是 **commit message 無法證明也無法否定**，推測維持「待驗證」。下一步可以查 Buildroot mailing list 上這個 patch 的討論。查證的價值就在這裡：知道「這個來源沒有答案」也是一個結果。

③ STM32 寫到 `0x00000000` 會 HardFault，因為搶佔了它的實體位址；Linux 沒事是因為透過虛擬記憶體發現那個實體位址有人在用，就不載入？ ⚠️ 兩邊的原因都要修正

- STM32：MCU 沒有「搶佔」或「擁有」的概念，任何程式都能存取任何位址。會不會出錯只看硬體能不能那樣存取：**讀**位址 0 會默默成功（那是 flash 的別名，讀到的是初始 SP）；**寫** flash 才會產生 BusFault／HardFault（待 M1 實機驗證）。最危險的是寫到另一個合法的 SRAM 位址：完全不會出錯，資料被默默蓋掉。
- Linux：kernel 不是在存取時「檢查那個實體位址有沒有人在用」。每個行程有自己的 page table，位址 0 附近刻意不建立對應（`vm.mmap_min_addr` = 65536），所以一定 page fault，只有那個行程收到 SIGSEGV。A 的表裡根本沒有指向 B 的記憶體的項目，所以 A 怎麼寫都碰不到 B。→ [MMU](../../common/mmu.md)「寫到位址 0 會怎樣」


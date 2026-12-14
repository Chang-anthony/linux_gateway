# 交叉編譯：host、target、toolchain 與 sysroot

> 來源：[M0 L0](../m0/l0-big-picture/README.md)。2026-12-12。

## 重點

- **host** 是執行編譯的機器（Ubuntu, x86_64），**target** 是程式最後執行的機器（Pi 5, aarch64）。
- 交叉編譯器「在 host 上執行，產生 target 的機器碼」，我們的是 `output/host/bin/aarch64-linux-gcc`（L2 實際確認）。
- 只換掉指令集還不夠：程式要連結 **target 上的 C 函式庫與標頭檔**，這組檔案叫 **sysroot**（Buildroot 的 `output/staging/`）。
- **tuple** `aarch64-buildroot-linux-gnu` = 架構-供應商-作業系統-ABI，用來精確描述 target。工具名稱的前綴可能用完整 tuple，也可能用縮寫：我們的外部 toolchain 在 Buildroot 裡叫 `aarch64-linux-gcc`，完整 tuple 出現在 sysroot 目錄 `host/aarch64-buildroot-linux-gnu/sysroot`。

> 更正紀錄（2026-12-14）：原本寫成編譯器叫 `aarch64-buildroot-linux-gnu-gcc`，L2 建完後查證，實際名稱是 `aarch64-linux-gcc`（前綴來自 `BR2_TOOLCHAIN_EXTERNAL_PREFIX="$(ARCH)-linux"`）。
- 用錯編譯器的典型症狀：在板子上執行時出現 `Exec format error`，或是 `GLIBC_2.xx not found`。

## 為什麼

```mermaid
flowchart LR
    C["hello.c"]
    subgraph HOST["host：Ubuntu x86_64"]
        HG["Ubuntu 的 gcc<br/>+ /usr/include、/usr/lib<br/>（Ubuntu 的 glibc）"]
        XG["交叉編譯器 aarch64-…-gcc<br/>+ sysroot = output/staging/<br/>（target 的 glibc）"]
    end
    C --> HG -->|"x86-64 ELF"| BAD["Pi 5 執行<br/>❌ Exec format error"]
    C --> XG -->|"AArch64 ELF"| OK["Pi 5 執行<br/>✅ 連結 rootfs 裡同一份 glibc"]
```

同一份原始碼，差別在「用哪個編譯器」和「連結哪一份函式庫」。

**為什麼不在 Pi 5 上直接編譯？** 可以，但不適合產品開發：板子比主機慢很多（編一個 kernel 差好幾倍時間）、產品板常常沒有空間或記憶體放編譯器，而且「在板子上編」會讓結果依賴板子當下的狀態，沒辦法重現。所以嵌入式開發一律在主機上建好，再把結果放上板子。

**為什麼不能用 Ubuntu 的 `gcc`？** 有兩個原因：

1. **指令集不同。** Ubuntu 的 `gcc` 產生 x86-64 機器碼，Pi 5 的 Cortex-A76 只看得懂 AArch64 指令。kernel 載入程式時會先檢查 ELF 標頭的架構欄位，不符合就直接拒絕執行（`Exec format error`）。
2. **函式庫與 ABI 不同。** 就算兩邊都是 ARM，程式還要動態連結 libc。主機的 gcc 會去連主機的 `/usr/lib` 和 `/usr/include`，那是 Ubuntu 的 glibc 版本。如果 target 上的 glibc 比較舊，執行時會出現 `version 'GLIBC_2.xx' not found`；如果 target 用的是 musl 或 uClibc，則根本無法執行。

所以 toolchain 的內容是「編譯器 + 對應 target 的 C 函式庫 + 標頭檔」一整組，而且 **toolchain 的 libc 必須和 rootfs 裡的 libc 是同一份**。Buildroot 用兩種方式保證這件事：

- **內部 toolchain**（internal）：Buildroot 自己從原始碼建出 gcc 與 glibc，編譯器、sysroot、rootfs 來自同一次建置。
- **外部 toolchain**（external，例如上游 `raspberrypi5_defconfig` 預設用的 Bootlin toolchain）：下載別人預先建好的 toolchain，Buildroot 再把**這個 toolchain 自帶的** libc 複製進 rootfs。所以 libc 一樣會一致，而且省去自己建 gcc 的時間。

**本專案用外部 Bootlin toolchain**（2026-12-12 決定，見 [M0 L1](../m0/l1-pin-buildroot/README.md) 旁支）。

真正會出問題的，是用 toolchain 以外的地方（例如主機的 `/usr/lib`）拿到的函式庫。

**sysroot 是什麼？** 交叉編譯時，編譯器要找 target 的 `stdio.h`、`libc.so`、你的程式要連結的函式庫（例如 `libiio.so`）。這些檔案不能從主機的 `/usr` 拿，而是從一個「模擬 target 根目錄」的資料夾拿，這個資料夾就叫 sysroot。Buildroot 的 `output/staging/` 就是 sysroot：它和 `output/target/` 的內容相似，但保留了標頭檔、靜態函式庫和 debug symbol，因為這些只有編譯時需要，不必放上板子。

**名詞陷阱：autoconf 的 `--host`。** 在 GNU autoconf（`./configure`）的用語裡，`--build` 是編譯的機器，`--host` 是**程式執行的機器**。所以交叉編譯時寫的是 `./configure --host=aarch64-buildroot-linux-gnu`，這裡的 host 指的其實是 target。Buildroot 的 package 會自動處理這件事，但之後自己手動交叉編譯時要記得。

```text
# 示意：用 file 檢查 ELF 的架構
$ file /bin/ls
/bin/ls: ELF 64-bit LSB pie executable, x86-64, ... dynamically linked ...
$ file output/target/bin/busybox
output/target/bin/busybox: ELF 64-bit LSB executable, ARM aarch64, ... dynamically linked ...

# 在 x86 主機上直接執行 aarch64 程式
$ ./output/target/bin/busybox
bash: ./output/target/bin/busybox: cannot execute binary file: Exec format error
# ↑ 沒裝 qemu-user-static 的機器才會這樣。你的主機裝了，結果不同，見下方更正
```

> 更正紀錄（2026-12-14）：上面「在 x86 主機上直接執行 aarch64 程式會出現 `Exec format error`」只在沒有 qemu-user-static 的機器上成立。Anthony 的主機透過 binfmt_misc 註冊了 qemu-aarch64，實際結果是 `Could not open '/lib/ld-linux-aarch64.so.1'`；設定 `QEMU_LD_PREFIX` 後甚至能執行。CPU 層面「x86 不能執行 aarch64 指令」仍然成立，qemu 是用軟體模擬。詳見 [binfmt_misc 與 qemu-user](binfmt-qemu-user.md)。

## 相關

**用在哪幾課**

- [M0 L0 嵌入式 Linux 的全貌](../m0/l0-big-picture/README.md)：第一次介紹
- 之後：M0 L2 用 `file output-upstream/target/bin/busybox` 實際驗證；M2、M3 自己交叉編譯 driver 與工具

**相關觀念**

- [嵌入式 Linux 的四大件](embedded-linux-components.md)

**文件**

- [docs/architecture.md](../../docs/architecture.md) 圖 3（`output/host/`、`output/staging/`）

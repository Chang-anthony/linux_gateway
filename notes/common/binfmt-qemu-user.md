# binfmt_misc 與 qemu-user：在 x86 主機上執行 aarch64 程式

> 來源：[M0 L2](../m0/l2-upstream-build/README.md) 在主機上直接執行 `target/bin/busybox`，結果不是預期的 `Exec format error`。2026-12-14。

## 重點

- 你的主機裝了 **`qemu-user-static`**，它透過 kernel 的 **binfmt_misc** 機制註冊了 aarch64：kernel 遇到 aarch64 的 ELF 時，不會直接拒絕，而是**交給 `qemu-aarch64-static` 一條一條翻譯成 x86 指令執行**。
- 所以在你主機上直接執行 `busybox`，錯誤不是 `Exec format error`，而是 `Could not open '/lib/ld-linux-aarch64.so.1'`：qemu 啟動了，但在主機的 `/lib` 找不到 **aarch64 的動態連結器**。
- 設定 `QEMU_LD_PREFIX=output-upstream/target`，讓 qemu 到 `target/` 裡找函式庫，busybox 就能在主機上真的跑起來（`uname -m` 會印出 `aarch64`）。
- 沒裝 qemu-user-static 的機器上，結果才會是 `Exec format error`。**「x86 不能執行 aarch64 程式」在 CPU 層面永遠成立**，qemu 是在軟體層用模擬繞過去。
- 用途：在主機上快速測試交叉編譯出來的程式（例如 M3 的 `ota-tool`）。限制：比原生慢、碰不到 Pi 5 的真實硬體（UART、GPIO），最後仍要在板子上驗證。

## 為什麼

```mermaid
flowchart TB
    E["執行 target/bin/busybox"] --> K{"kernel：<br/>看 ELF 標頭的架構"}
    K -->|"x86-64"| N["直接執行"]
    K -->|"aarch64"| B{"binfmt_misc：<br/>有人註冊這種格式嗎？"}
    B -->|"沒有"| X["❌ Exec format error"]
    B -->|"有：qemu-aarch64-static"| Q["qemu 把 aarch64 指令<br/>翻譯成 x86 執行"]
    Q --> L{"找動態連結器<br/>/lib/ld-linux-aarch64.so.1"}
    L -->|"在主機的 /lib 找"| F["❌ Could not open …<br/>exit 255"]
    L -->|"QEMU_LD_PREFIX=target/"| OK["✅ 用 target/lib 裡的<br/>aarch64 glibc，真的跑起來"]
```

kernel 本身還是不能執行 aarch64 指令；是 binfmt_misc 把它轉交給 qemu，qemu 再用軟體模擬。

### binfmt_misc 怎麼認出 aarch64

binfmt_misc 是 kernel 的一個功能：可以註冊「檔案開頭長這樣，就交給某個直譯器」。你主機上的註冊內容：

```text
$ cat /proc/sys/fs/binfmt_misc/qemu-aarch64
enabled
interpreter /usr/libexec/qemu-binfmt/aarch64-binfmt-P
flags: POF
offset 0
magic 7f454c460201010000000000000000000200b700
mask ffffffffffffff00fffffffffffffffffeffffff
```

| 欄位 | 意思 |
|---|---|
| `magic` 開頭 `7f454c46` | `\x7fELF`：ELF 檔案的固定開頭 |
| `02`、`01` | 64 位元、little endian |
| 結尾的 `b700` | ELF 的 `e_machine` 欄位 = `0x00B7`，就是 **AArch64** |
| `mask` | 哪些位元要比對（`00` 的位置不比對） |
| `interpreter` | 符合時交給誰：一個指向 `/usr/bin/qemu-aarch64-static` 的 symlink |
| `flags: P` | 保留原本的 `argv[0]`。**這對 BusyBox 很重要**：沒有它，BusyBox 不知道自己被叫成 `ls` 還是 `init` |
| `flags: O`、`F` | 由 kernel 先打開檔案再交給 qemu；註冊時就把 qemu 載入，在 container 裡也能用 |

這和 `file` 指令判斷架構用的是同一個欄位：`file` 讀 ELF 標頭印出「ARM aarch64」，kernel 和 binfmt_misc 讀的也是同一個位置。

### 為什麼會找不到動態連結器

busybox 是**動態連結**的程式（`file` 輸出裡的 `dynamically linked, interpreter /lib/ld-linux-aarch64.so.1`）。執行它時，要先載入這個 aarch64 版的動態連結器，再由它載入 glibc。qemu 預設到主機的 `/lib` 找，但主機上只有 x86 版本的動態連結器。

`QEMU_LD_PREFIX` 告訴 qemu「把這個目錄當成 `/`」，於是它改到 `output-upstream/target/lib/` 找，那裡有 Buildroot 放進去的 aarch64 glibc。這和[交叉編譯](cross-compilation.md)的 sysroot 是同一個觀念：**aarch64 程式必須配上 aarch64 的函式庫**。

### 實測

```text
# 2026-12-14 在主機上
$ output-upstream/target/bin/busybox ls
aarch64-binfmt-P: Could not open '/lib/ld-linux-aarch64.so.1': No such file or directory
$ echo $?
255

$ export QEMU_LD_PREFIX=$PWD/output-upstream/target
$ output-upstream/target/bin/busybox uname -m
aarch64                                   ← qemu 模擬出來的 CPU
$ output-upstream/target/bin/busybox --list | wc -l
279                                       ← 和建置清單的 279 個 applet 一致
$ output-upstream/target/bin/ls -l output-upstream/target/etc/inittab
-rw-r--r--    1 1000     1000   1339 …   ← 執行的是 symlink「ls」，BusyBox 依 argv[0] 扮演 ls
$ output-upstream/target/bin/busybox ls --version
ls: unrecognized option '--version'       ← BusyBox 的 ls 比 GNU ls 精簡
```

### 這是主機上的設定，不是專案的一部分

`qemu-user-static` 是 2026-12-08 裝到你主機上的（`/var/log/dpkg.log` 有紀錄；執行檔的時間 2026-11-04 是套件打包的時間，不是安裝時間）。Claude 在這個專案裡沒有裝過任何套件。這個專案不依賴它，L2 的建置也沒有用到它。之後如果要用它來測試，要記得：

- 它模擬的是 CPU 指令，**不模擬 Pi 5 的硬體**：沒有 `/dev/ttyAMA0`，也沒有 GPIO。
- 速度比原生慢很多，不適合拿來測效能。
- 系統呼叫是直接交給**主機的 kernel** 處理，所以行為可能和 Pi 5 上的 kernel 有細微差異。

## 驗證

| 要驗證的說法 | 怎麼驗證 | 狀態 |
|---|---|---|
| 主機註冊了 aarch64 的 binfmt | `cat /proc/sys/fs/binfmt_misc/qemu-aarch64` | ✅ 2026-12-14（Claude） |
| 沒有 QEMU_LD_PREFIX 時會找不到動態連結器 | 直接執行 `output-upstream/target/bin/busybox ls` | ✅ 2026-12-14（Claude） |
| 設定 QEMU_LD_PREFIX 後可以執行 | `QEMU_LD_PREFIX=$PWD/output-upstream/target output-upstream/target/bin/busybox uname -m` | ✅ 2026-12-14（Claude）：`aarch64` |
| 沒有 qemu 的機器會是 Exec format error | 在沒裝 qemu-user-static 的機器上試；或暫時停用：`sudo sh -c 'echo 0 > /proc/sys/fs/binfmt_misc/qemu-aarch64'`，測完再寫 `1` 還原（會改主機設定，要不要做由你決定） | 待驗證 |

## 相關

**用在哪幾課**

- [M0 L2 純上游建置](../m0/l2-upstream-build/README.md)：在主機上執行 busybox
- 之後：M3 在主機上先測 `ota-tool` 的邏輯，再上 Pi 5

**相關觀念**

- [交叉編譯](cross-compilation.md)：ELF 的架構欄位、sysroot
- [BusyBox](busybox.md)：argv[0] 與 binfmt 的 `P` flag
- [Exit status](exit-status.md)：qemu 回傳的 255

# BusyBox：一個執行檔扮演幾百個指令

> 來源：[M0 L2](../m0/l2-upstream-build/README.md) 驗證 init 預設值後的提問：「BusyBox init 是什麼 init system？」。2026-12-14。

## 重點

- BusyBox 是一個 **multi-call binary**：只有**一個執行檔**（`/bin/busybox`，約 800 KB），卻能扮演 `ls`、`cat`、`sh`、`mount`、`getty`、`init` 等幾百個指令。每個指令在 BusyBox 裡叫一個 **applet**。
- 每個指令都是一個指向 `busybox` 的 **symlink**。BusyBox 執行時看自己被**用什麼名字叫起來**（`argv[0]`），就扮演那個指令。
- 上游映像裡有 **269 個** symlink 指向 busybox，`/sbin/init` 也是其中之一，所以「BusyBox init」就是 **BusyBox 裡的 init applet**。
- 存在的理由是**小**：Ubuntu 的 coreutils、bash、util-linux、systemd 加起來好幾十 MB，BusyBox 用不到 1 MB 提供精簡版。代價是功能比較少、選項沒那麼完整。
- 改用 systemd 之後（L4），init 換成 systemd，但 `ls`、`sh` 這些指令**通常還是 BusyBox 提供的**。

## 為什麼

```mermaid
flowchart LR
    subgraph LINKS["rootfs 裡的 symlink（269 個）"]
        L1["/bin/ls"]
        L2["/bin/sh"]
        L3["/bin/mount"]
        L4["/sbin/getty"]
        L5["/sbin/init"]
    end
    BB["/bin/busybox<br/>一個 aarch64 執行檔<br/>約 800 KB"]
    L1 --> BB
    L2 --> BB
    L3 --> BB
    L4 --> BB
    L5 --> BB
    BB --> D{"看 argv[0]<br/>我被叫成什麼名字？"}
    D -->|"ls"| A1["執行 ls applet"]
    D -->|"init"| A2["執行 init applet<br/>讀 /etc/inittab"]
    D -->|"getty"| A3["執行 getty applet<br/>顯示 login:"]
```

所有指令都連到同一個檔案；BusyBox 依照「被叫的名字」決定這次要扮演誰。

### argv[0] 是什麼

C 程式的 `main(int argc, char *argv[])` 裡，`argv[0]` 是**執行時用的名字**，不一定是檔案本身的名字。kernel 執行 `/sbin/init` 時，雖然 symlink 最後指到 `/bin/busybox`，但 `argv[0]` 還是 `init`。BusyBox 的 `main()` 第一件事就是看 `argv[0]` 的最後一段，去內部的 applet 表裡找對應的函式。

這個技巧不是 BusyBox 獨有的：用 MCU 的角度來想，它就像一個韌體裡有一張命令表，依照收到的命令名稱跳到不同的處理函式。

### 為什麼嵌入式系統愛用它

| | Ubuntu 主機 | BusyBox |
|---|---|---|
| `ls`、`cp`、`cat`… | GNU coreutils，上百個獨立執行檔 | 同一個 busybox |
| shell | bash（1 MB 以上） | ash（BusyBox 內建） |
| init | systemd（加上相依函式庫幾十 MB） | init applet |
| 總大小 | 數十 MB | 約 800 KB |
| 功能 | 完整，選項多 | 精簡，常用選項都有，少見的選項可能沒有 |

在 MCU 上你會盡量把韌體塞進 512 KB flash；嵌入式 Linux 雖然空間多很多，但原則一樣：**只放需要的東西**。BusyBox 是 Buildroot、OpenWrt、各種路由器和 IoT 裝置的標準配備。

**注意功能差異：** 在 Pi 5 上打指令時，有些 GNU 選項可能不存在。例如 BusyBox 的 `ls` 不一定支援 Ubuntu 上 `ls` 的每一個選項。看到 `invalid option` 時，先想到「這是 BusyBox 版的指令」。

### 在主機上也能執行 busybox（靠 qemu）

`busybox --list` 可以列出所有 applet。busybox 是 aarch64 的程式，但你的主機裝了 qemu-user-static，所以設定 `QEMU_LD_PREFIX` 指到 `target/` 之後，可以直接在主機上執行（見 [binfmt_misc 與 qemu-user](binfmt-qemu-user.md)）：

```text
$ export QEMU_LD_PREFIX=$PWD/output-upstream/target
$ output-upstream/target/bin/busybox --list | wc -l
279
$ output-upstream/target/bin/ls -l output-upstream/target/etc/inittab     ← 執行的是 symlink「ls」
-rw-r--r--    1 1000     1000   1339 … inittab
$ output-upstream/target/bin/busybox ls --version
ls: unrecognized option '--version'                                       ← GNU ls 有，BusyBox 沒有
```

> 更正紀錄（2026-12-14）：原本寫「在 x86 主機上執行會出現 `Exec format error`，L3 開機後才能執行」。實測發現主機有 qemu-user-static，可以執行。

```text
# 2026-12-14 在 output-upstream/ 實際查詢
$ ls -l target/bin/busybox
-rwxr-xr-x 1 anthony anthony 817608 Dec 14 21:02 target/bin/busybox
$ ls -l target/bin/ls target/bin/sh target/sbin/getty
lrwxrwxrwx 1 anthony anthony  7 … target/bin/ls -> busybox
lrwxrwxrwx 1 anthony anthony  7 … target/bin/sh -> busybox
lrwxrwxrwx 1 anthony anthony 14 … target/sbin/getty -> ../bin/busybox
$ find target -lname '*busybox' | wc -l
269
```

## 驗證

| 要驗證的說法 | 怎麼驗證 | 狀態 |
|---|---|---|
| 指令都是指向 busybox 的 symlink | `ls -l output-upstream/target/bin/ \| head -20` | ✅ 2026-12-14（Claude）；待 Anthony |
| 有幾百個 applet | `find output-upstream/target -lname '*busybox' \| wc -l`；建置清單 `output-upstream/build/busybox-*/busybox.links` 的行數 | ✅ 2026-12-14（Claude）：symlink 269 個、清單 279 行 |
| busybox 是 aarch64 程式 | `file output-upstream/target/bin/busybox` | ✅ 2026-12-14（Claude） |
| 主機上直接執行會失敗 | 直接執行它 | ✅ 2026-12-14（Claude）：不是 Exec format error，而是找不到 aarch64 動態連結器（主機有 qemu） |
| BusyBox 靠 argv[0] 決定扮演誰 | 透過 qemu 執行 symlink `target/bin/ls`，它表現得像 ls | ✅ 2026-12-14（Claude，主機 qemu）；2026-12-16 Pi 5 上 `ps` 顯示 PID 1 是 `init`（busybox 的 symlink） |
| BusyBox 的指令比 GNU 精簡 | `busybox ls --version` | ✅ 2026-12-14（Claude）：`unrecognized option` |

## 相關

**用在哪幾課**

- [M0 L2 純上游建置](../m0/l2-upstream-build/README.md)：課後提問
- 之後：M0 L3 在 Pi 5 上用 BusyBox 的 shell 和指令；M0 L4 改用 systemd 後 BusyBox 仍提供一般指令

**相關觀念**

- [Init 系統](init-system.md)：BusyBox 的 init applet 怎麼運作
- [rootfs](rootfs.md)：`/bin`、`/sbin` 裡放的是什麼
- [交叉編譯](cross-compilation.md)：busybox 是 aarch64 程式
- [binfmt_misc 與 qemu-user](binfmt-qemu-user.md)：為什麼在你的主機上還是能執行

**文件**

- BusyBox 官網：https://busybox.net/

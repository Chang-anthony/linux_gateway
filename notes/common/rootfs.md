# Root filesystem（rootfs）：`/` 底下的整個系統

> 來源：M0 L2 開始前的提問：「rootfs 可以理解成主機 Ubuntu 的根目錄嗎？」。2026-12-12。

## 重點

- rootfs 就是**掛在 `/` 的那個檔案系統**。你的 Ubuntu 有一個（`/dev/nvme2n1p2`），Pi 5 上也會有一個（`/dev/mmcblk0p2`），概念完全相同。
- 它不只是「設定」，而是 kernel 以外的**整個系統**：init、shell、指令、函式庫、設定檔、你的程式和資料。
- kernel **不在** rootfs 裡運作。kernel 先由 bootloader 載入，再依 `root=` 找到 rootfs 並掛上，然後執行裡面的 `/sbin/init`。
- `/proc`、`/sys`、`/dev`、`/run` 在 rootfs 裡只是空目錄（掛載點），開機後由 kernel 和 init 掛上虛擬檔案系統。
- Buildroot 的 rootfs：先在主機的 `output/target/` 組好 → 打包成 `rootfs.ext4` → 寫進 SD 卡 p2。大小是幾十 MB，Ubuntu 光是 `/usr` 就有 12 GB。

## 為什麼

```mermaid
flowchart TB
    subgraph UB["你的 Ubuntu 主機"]
        direction TB
        UP["/dev/nvme2n1p2（ext4）"] -->|"掛在 /"| UT["/<br/>bin etc lib usr var home …<br/>/sbin/init → systemd"]
        UK["kernel：GRUB 從 /boot 載入"] -.->|"root= 指到 nvme2n1p2"| UP
    end
    subgraph PI["Pi 5（我們的 Buildroot 映像）"]
        direction TB
        BT["output/target/<br/>主機上組好的目錄樹"] -->|"打包"| EXT["rootfs.ext4"] -->|"genimage 寫進"| PP["SD 卡 p2<br/>/dev/mmcblk0p2"]
        PP -->|"掛在 /"| PT["/<br/>bin etc lib usr var root …<br/>/sbin/init"]
        PK["kernel：EEPROM bootloader 從 p1 載入"] -.->|"cmdline.txt：root=/dev/mmcblk0p2"| PP
    end
```

兩邊的結構一模一樣：**kernel 先被載入，再依 `root=` 掛上一個分割區當 `/`**。差別在於 Ubuntu 的 rootfs 由安裝程式和 apt 填滿，我們的則是由 Buildroot 在主機上組出來。

### 「root」是什麼意思

這裡的 root 指的是**目錄樹的根，也就是 `/`**，和 root 使用者無關。名稱很容易搞混：

| 名稱 | 意思 |
|---|---|
| `/`（root directory） | 目錄樹的最頂端 |
| root filesystem | 掛在 `/` 的那個檔案系統 |
| root 使用者 | UID 0 的管理員帳號 |
| `/root` | root 使用者的家目錄（一般使用者是 `/home/<名字>`） |

### rootfs 裡有什麼

Linux 的目錄配置遵循 FHS（Filesystem Hierarchy Standard），所以你在 Ubuntu 上看到的目錄，在 Buildroot 映像裡大多也會出現，只是內容少很多：

| 目錄 | 放什麼 | 在我們的 Buildroot 映像裡 |
|---|---|---|
| `/sbin/init` | kernel 執行的第一個程式（PID 1） | L4 改成 systemd |
| `/bin`、`/sbin`、`/usr/bin` | 指令 | BusyBox 一個執行檔，用 symlink 提供 `ls`、`cat` 等上百個指令 |
| `/lib`、`/usr/lib` | 共享函式庫（glibc 等） | 從 Bootlin toolchain 複製過來的 glibc，以及各 package 的函式庫 |
| `/etc` | 系統設定檔 | hostname、`os-release`、sshd 設定（L5 的 overlay 會放進來） |
| `/var` | 執行中會變動的資料：log、暫存 | systemd journal |
| `/root`、`/home` | 使用者家目錄 | `/root/.ssh/authorized_keys`（L5 放公鑰） |
| `/proc`、`/sys`、`/dev`、`/run`、`/tmp` | **空的掛載點**，開機後才掛上虛擬檔案系統 | 同左 |

### 為什麼 kernel 不在 rootfs 裡

在 Ubuntu 上，kernel 檔案 `/boot/vmlinuz-…` 看起來好像在 rootfs 裡，但讀取它的是 GRUB，時間點在 rootfs 被掛上**之前**。kernel 一旦被載入記憶體，就在 RAM 裡執行，不再依賴那個檔案。Pi 5 更明顯：kernel 放在 p1（FAT 分割區），rootfs 在 p2，兩者是不同的分割區。

這就是開機交棒的關鍵：kernel 本身沒有任何應用程式，只會掛上 rootfs、執行 `/sbin/init`。所以 rootfs 出問題，看到的錯誤會是：

| 錯誤 | 原因 |
|---|---|
| `VFS: Unable to mount root fs` | `root=` 指錯分割區，或 kernel 缺少該檔案系統的驅動 |
| `No working init found` | rootfs 掛上了，但裡面沒有 `/sbin/init`，或它無法執行（例如架構不對） |

### Linux 是一棵樹，mount 把其他檔案系統接上來

Windows 每個磁碟一個代號（`C:`、`D:`）；Linux 只有**一棵樹**，從 `/` 開始。rootfs 是這棵樹的樹幹，其他檔案系統（另一個分割區、USB 隨身碟、kernel 的虛擬檔案系統）都要 **mount** 到樹上的某個目錄，才看得到。

```mermaid
flowchart TB
    ROOT["/ ← rootfs（mmcblk0p2, ext4）"]
    ROOT --> BIN["/bin /etc /usr /var …<br/>存在 rootfs 裡"]
    ROOT --> BOOT["/boot ← mount mmcblk0p1（vfat）<br/>config.txt、kernel"]
    ROOT --> PROC["/proc ← mount proc<br/>行程資訊，kernel 即時產生"]
    ROOT --> SYS["/sys ← mount sysfs<br/>裝置與驅動"]
    ROOT --> DEV["/dev ← mount devtmpfs<br/>裝置節點：ttyAMA0、mmcblk0…"]
    ROOT --> RUN["/run、/tmp ← mount tmpfs<br/>存在 RAM，重開就消失"]
```

同一棵樹裡的目錄，背後可能是完全不同的東西：磁碟分割區、RAM、kernel 產生的資訊。對程式來說都一樣是「讀寫檔案」。這就是 Unix「一切皆檔案」的意思：M2 的 driver 會在 `/dev` 下建立一個字元裝置，daemon 用 `open()`、`read()` 就能收 STM32 的資料，跟讀一般檔案一樣。

| 指令 | 意思 | 為什麼要打 |
|---|---|---|
| `findmnt` | 以樹狀列出所有 mount | 看你主機上這棵樹是由哪些檔案系統拼起來的 |
| `findmnt -t proc,sysfs,devtmpfs,tmpfs` | 只列出這幾種虛擬檔案系統 | 確認 `/proc`、`/sys`、`/dev`、`/run` 不是存在磁碟上 |

### 為什麼 `/proc`、`/sys`、`/dev` 是空的

這些目錄的內容不是存在磁碟上的檔案，而是 kernel 即時產生的資訊：`/proc` 是行程資訊，`/sys` 是裝置與驅動，`/dev` 是裝置節點（例如之後 M2 的 STM32 字元裝置）。rootfs 只需要提供空目錄當掛載點，開機後 init 會把 `proc`、`sysfs`、`devtmpfs` 掛上去。所以把 rootfs 打包成映像時，這些目錄是空的也完全正常。

### 為什麼 Buildroot 的 rootfs 要先在 `output/target/` 組

Buildroot 在主機上建置，每個 package 的 install 步驟把檔案放進 `output/target/`，overlay 和 post-build 也在這裡加東西。最後才把整個目錄樹打包成 `rootfs.ext4`。不能直接把 `output/target/` 複製到 SD 卡，因為裡面的檔案擁有者是你的主機帳號；打包時 Buildroot 會在 fakeroot 環境裡把擁有者改成 root，並建立 device node（見 [architecture.md 圖 3](../../docs/architecture.md#3-buildroot-建置流水線)）。

### 自己看看

在你的 Ubuntu 上：

| 指令 | 意思 | 為什麼要打 |
|---|---|---|
| `findmnt /` | 查詢掛在 `/` 的裝置與檔案系統 | 找出你主機的 rootfs 是哪個分割區 |
| `ls /` | 列出根目錄 | 對照上面的目錄表 |
| `ls -l /sbin/init` | 看 `/sbin/init` 是什麼 | Ubuntu 上它是指向 systemd 的 symlink，這就是 PID 1 |
| `findmnt /proc` | 查詢 `/proc` 掛的是什麼 | 會看到檔案系統類型是 `proc`，證明它不是磁碟上的檔案 |

L2 建完後，在主機上：

| 指令 | 意思 | 為什麼要打 |
|---|---|---|
| `ls output-upstream/target/` | 列出 Buildroot 組好的目錄樹 | 和你主機的 `ls /` 對照，看出少了哪些東西 |
| `ls -l output-upstream/target/bin/ \| head` | 看 `/bin` 裡的檔案 | 會看到很多指令都指向 `busybox` |
| `ls -lh output-upstream/images/rootfs.ext4` | 看打包後的大小 | 和 Ubuntu 的十幾 GB 比較 |

```text
# 你的主機（2026-12-12 實際輸出）
$ findmnt /
TARGET SOURCE         FSTYPE OPTIONS
/      /dev/nvme2n1p2 ext4   rw,relatime
$ ls -l /sbin/init
lrwxrwxrwx 1 root root 22 Oct 15 23:58 /sbin/init -> ../lib/systemd/systemd
$ du -sh /usr
12G	/usr
```

## 相關

**用在哪幾課**

- [M0 L0 嵌入式 Linux 的全貌](../m0/l0-big-picture/README.md)：四大件之一
- 之後：M0 L2 看 `output-upstream/target/`；M0 L3 開機時看 rootfs 掛上的 log；M0 L4 選 init 系統；M0 L5 用 overlay、post-build 加檔案；M4 A/B 兩份 rootfs；M5 唯讀 rootfs

**相關觀念**

- [嵌入式 Linux 的四大件](embedded-linux-components.md)
- [Init 系統](init-system.md)：rootfs 裡的 `/sbin/init`
- [Buildroot 的 output 目錄](buildroot-output-dirs.md)：`target/` 打包後就是 rootfs
- [MCU 用位址，Linux 用名字](mcu-vs-linux-boot-addressing.md)：kernel 怎麼找到 rootfs，和 MCU 的差別
- [Linux 的三層位址](virtual-vs-physical-address.md)：檔案背後的區塊、記憶體位址
- [Pi 5 的開機鏈](pi5-boot-chain.md)：kernel 依 `root=` 掛上 rootfs
- [SD 卡裝置名稱](sd-card-device-names.md)：為什麼是 `/dev/mmcblk0p2`
- [映像式系統 vs 套件管理](image-based-system.md)：rootfs 的內容在什麼時候決定

**文件**

- [docs/architecture.md](../../docs/architecture.md#4-sd-卡分割區配置) 圖 4：SD 卡分割區配置

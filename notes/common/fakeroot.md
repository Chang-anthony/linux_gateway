# fakeroot：不是 root，也能做出擁有者是 root 的映像

> 來源：[M0 L2](../m0/l2-upstream-build/README.md) 驗證 ②：「target/ 不是正常的根目錄，要打包才能用？」。2026-12-14。

## 重點

- Buildroot 以你的帳號（UID 1000）執行，所以 `target/` 裡的檔案擁有者都是你，也無法建立 device node。這就是 `THIS_IS_NOT_YOUR_ROOT_FILESYSTEM` 在警告的事。
- 修正發生在 **打包成 `rootfs.ext4` 的那一步**（Buildroot 的 filesystem image 步驟），不是燒錄時：Buildroot 在 **fakeroot** 裡執行 `chown -R 0:0`、`makedevs`，再用 `mkfs.ext4 -d` 把目錄樹寫成映像。
- **fakeroot** 讓程式「以為」自己是 root：`chown`、`mknod` 看起來都成功了，其實只記在 fakeroot 的資料庫裡；同一個 fakeroot 裡執行的 `mkfs.ext4` 讀到的是這份假資料，就把 UID 0 寫進映像。
- 從目錄到 SD 卡一共三步：**`target/` →（fakeroot + mkfs.ext4）→ `rootfs.ext4` →（genimage）→ `sdcard.img` →（dd，L3）→ SD 卡**。前兩步建置時就自動完成了。
- 實際證據：`/etc/passwd` 在 `target/` 裡擁有者是 1000，在 `rootfs.ext4` 裡是 0。

## 為什麼

```mermaid
flowchart LR
    T["target/<br/>擁有者 1000（你）<br/>沒有 device node"]
    T -->|"rsync 複製"| C["build/buildroot-fs/ext2/target<br/>（副本，原本的 target/ 不動）"]
    subgraph FR["fakeroot 環境（Buildroot 自動執行）"]
        direction TB
        F1["chown -h -R 0:0<br/>擁有者改成 root（假的）"]
        F2["makedevs<br/>依 device table 設權限、建 device node（假的）"]
        F3["清掉 /run、/tmp"]
        F4["mkfs.ext4 -d …<br/>讀到假的 root 擁有者，<br/>寫進映像"]
        F1 --> F2 --> F3 --> F4
    end
    C --> F1
    F4 --> R["images/rootfs.ext4<br/>擁有者 0（root）"]
    R -->|"genimage"| SD["sdcard.img"]
    SD -->|"dd（L3）"| CARD["SD 卡"]
```

`target/` 永遠保持「你擁有」的狀態，方便下次增量建置；只有打包進映像的那份才是 root 擁有。

### 為什麼不直接用 root 執行 Buildroot

用 root 跑建置的話，任何一個 package 的 Makefile 寫錯，例如 `rm -rf $(UNDEFINED)/`，都可能刪掉你主機的系統檔案。Buildroot 刻意**禁止以 root 執行**，所以需要另一種方法產生「擁有者是 root」的映像。

### fakeroot 怎麼騙過程式

fakeroot 透過 `LD_PRELOAD`，在程式和 C 函式庫之間插入一層：

| 程式呼叫 | 真正的系統 | fakeroot 裡 |
|---|---|---|
| `chown(file, 0, 0)` | 一般使用者沒權限，失敗 | 回報成功，把「這個檔案擁有者是 0」記在 fakeroot 的資料庫 |
| `mknod("/dev/console", …)` | 一般使用者沒權限，失敗 | 回報成功，記下「這是一個 device node」 |
| `stat(file)` | 回傳真正的擁有者 1000 | 回傳資料庫裡的擁有者 0 |

`mkfs.ext4 -d <目錄>` 會用 `stat` 讀目錄裡每個檔案的擁有者和權限，再寫進 ext4 映像。它在同一個 fakeroot 裡執行，讀到的都是假資料，於是映像裡的擁有者就是 root。**磁碟上真正的檔案從頭到尾都沒被改過。**

### Buildroot 實際產生的打包腳本

Buildroot 會把要在 fakeroot 裡執行的步驟寫成一個腳本：

```text
# output-upstream/build/buildroot-fs/ext2/fakeroot（路徑縮短）
chown -h -R 0:0 …/buildroot-fs/ext2/target
…/host/bin/makedevs -d …/buildroot-fs/full_devices_table.txt …/buildroot-fs/ext2/target
find …/ext2/target/run/ -mindepth 1 -prune -print0 | xargs -0r rm -rf --
find …/ext2/target/tmp/ -mindepth 1 -prune -print0 | xargs -0r rm -rf --
…/host/sbin/mkfs.ext4 -d …/buildroot-fs/ext2/target -N 0 -m 5 -L "rootfs" -I 256 -O ^64bit …/images/rootfs.ext2 "120M"
```

| 步驟 | 意思 |
|---|---|
| `chown -h -R 0:0` | 所有檔案改成 root 擁有；`-h` 改 symlink 本身而不是它指向的檔案，`-R` 遞迴 |
| `makedevs -d full_devices_table.txt` | 依 device table 設定特殊權限、建立需要預先存在的 device node |
| `find … /run/ … rm`、`/tmp/` | 清空執行期才用的目錄 |
| `mkfs.ext4 -d target … "120M"` | 把整個目錄樹做成 120 MB 的 ext4 映像；`-L "rootfs"` 是 label |

**擁有者是哪一行改的？** 是第一行 `chown -h -R 0:0`，不是 `mkfs.ext4` 那一行。`mkfs.ext4` 本身不會改擁有者，它只是**照它讀到的**（fakeroot 給的假資料）寫進映像。分工是：`chown` 和 `makedevs` 負責「讓檔案看起來是對的」，`mkfs.ext4` 負責「把看到的東西寫成映像」。

**`mkfs.ext4` 那一行逐項拆解**（每個值都來自 defconfig 的選項，見 `buildroot/fs/ext2/ext2.mk`）：

| 部分 | 意思 | 來自哪個選項（預設值） |
|---|---|---|
| `rm -f …/rootfs.ext2` | 先刪掉舊的映像，確保從零開始 | — |
| `mkfs.ext4` | 建立 ext4 檔案系統的工具（e2fsprogs 的 `mke2fs`）；這是 Buildroot 建的 host 版本 | — |
| `-d …/ext2/target` | **用這個目錄的內容填滿**新的檔案系統；沒有 `-d` 就只會產生一個空的檔案系統 | — |
| `-N 0` | inode 數量（每個檔案佔一個 inode）；0 表示自動計算 | `BR2_TARGET_ROOTFS_EXT2_INODES`（0） |
| `-m 5` | 保留 5% 的區塊給 root，磁碟被一般程式寫滿時 root 還能登入處理 | `BR2_TARGET_ROOTFS_EXT2_RESBLKS`（5） |
| `-L "rootfs"` | 檔案系統的 label（名稱），之後可以用 `LABEL=rootfs` 指定它 | `BR2_TARGET_ROOTFS_EXT2_LABEL` |
| `-I 256` | 每個 inode 256 bytes | `BR2_TARGET_ROOTFS_EXT2_INODE_SIZE`（256） |
| `-O ^64bit` | `-O` 設定功能，`^` 表示**關閉**；關閉 64bit 功能，因為 2017.02 以前的 U-Boot 讀不了 | `BR2_TARGET_ROOTFS_EXT2_MKFS_OPTIONS`（`-O ^64bit`） |
| `…/images/rootfs.ext2` | 輸出的映像檔 | — |
| `"120M"` | 映像大小 120 MB | `BR2_TARGET_ROOTFS_EXT2_SIZE`（上游 defconfig 設成 120M） |
| `\|\| { ret=$?; echo "*** Maybe you need to increase …"; exit $ret; }` | mkfs 失敗（exit status 非 0）時，提示「可能是空間不夠，請加大 SIZE」，再用同一個 exit status 結束 | 見 [Exit status](exit-status.md) |

最後那段 `||` 是一個很好的例子：`target/` 的內容超過 120 MB 時，mkfs 會失敗，Buildroot 就直接告訴你該調哪個選項。L4 加入 systemd、OpenSSH 之後，可能就會碰到，這也是 m0-buildroot.md 計畫把它加到 256M 的原因。

### 意外發現：busybox 在映像裡是 setuid

用 `debugfs` 看映像，和 `ls -ln` 看 `target/`，busybox 的權限不一樣：

```text
# target/（ls -ln）
-rwxr-xr-x 1 1000 1000 817608 … busybox          ← 0755

# rootfs.ext4（debugfs -R 'ls -l /bin'）
  18  104755 (1)  0  0  817608 … busybox          ← 4755
```

debugfs 的 mode 是八進位：前兩位是檔案類型（`10` 一般檔案、`12` symlink、`4` 目錄），後四位是權限。`4755` 開頭的 `4` 是 **setuid** 位元：不管誰執行這個程式，它都以**檔案擁有者（root）的身分**執行。

為什麼要這樣？`su`、`passwd`、`ping`、`login` 這些 applet 需要 root 權限（例如 `passwd` 要寫 `/etc/shadow`）。但它們全都是同一個 busybox 執行檔，只能整個設成 setuid。BusyBox 內部會對不需要 root 的 applet 主動放棄權限（`CONFIG_FEATURE_SUID`，**待驗證**）。

這個權限是在 fakeroot 裡由 `makedevs` 設定的：

```mermaid
flowchart LR
    A["busybox.mk<br/>BUSYBOX_PERMISSIONS<br/>/bin/busybox f 4755 0 0"] --> B["build/buildroot-fs/<br/>full_devices_table.txt"]
    B --> C["fakeroot 裡的 makedevs<br/>chmod 4755"]
    C --> D["rootfs.ext4 裡<br/>busybox = 4755、root 擁有"]
```

每個 package 都可以用 `<PKG>_PERMISSIONS` 宣告「我的哪些檔案需要特殊權限」，Buildroot 把它們收集成一張表，打包時交給 makedevs 套用。這就是 `target/` 裡看不到、映像裡才有的另一個例子。

這個腳本是在 `fakeroot -- <腳本>` 底下執行的（見 `buildroot/fs/common.mk`）。L5 如果需要在打包前用 root 身分做事（例如設定特殊權限），可以用 `BR2_ROOTFS_POST_FAKEROOT_SCRIPT`，它會被插在 `makedevs` 之後、`mkfs` 之前。

### 小發現

- `/dev` 裡幾乎沒有 device node，只有 `fd`、`stdin` 這類 symlink 和空目錄。因為上游用 `BR2_ROOTFS_DEVICE_CREATION_DYNAMIC_DEVTMPFS=y`：開機時 kernel 的 devtmpfs 會自動建立 device node（見 [rootfs](rootfs.md)「為什麼 `/proc`、`/sys`、`/dev` 是空的」）。
- `images/rootfs.ext4` 其實是指向 `rootfs.ext2` 的 symlink：Buildroot 的 ext2/3/4 共用同一個選項群，檔案統一叫 `rootfs.ext2`，再依版本加一個 symlink。

## 驗證

| 要驗證的說法 | 怎麼驗證 | 狀態 |
|---|---|---|
| target/ 裡的擁有者是你 | `ls -ln output-upstream/target/etc/passwd` | ✅ 2026-12-14（Claude）：UID 1000 |
| rootfs.ext4 裡的擁有者是 root | `output-upstream/host/sbin/debugfs -R 'stat /etc/passwd' output-upstream/images/rootfs.ext4`，看 `User:` | ✅ 2026-12-14（Claude）：`User: 0` |
| 映像裡 /bin 全是 root、target/ 裡全是你 | `debugfs -R 'ls -l /bin'` 對照 `ls -ln output-upstream/target/bin` | ✅ 2026-12-14（Anthony）：`0 0` 對 `1000 1000` |
| busybox 在映像裡是 setuid（4755） | 上面兩個輸出的權限欄；`grep busybox output-upstream/build/buildroot-fs/full_devices_table.txt` | ✅ 2026-12-14（Claude） |
| BusyBox 對不需要的 applet 放棄 root 權限 | 查 `output-upstream/build/busybox-*/.config` 的 `CONFIG_FEATURE_SUID`，讀 BusyBox 原始碼 `libbb/appletlib.c` | 部分：2026-12-14（Claude）確認 `CONFIG_FEATURE_SUID=y`；放棄權限的程式碼還沒讀，仍待驗證 |
| target/ 裡沒有 kernel | `find output-upstream/target -name 'Image*'` 沒有輸出 | ✅ 2026-12-14（Anthony） |
| 打包在 fakeroot 裡執行 | `grep -n fakeroot buildroot/fs/common.mk` | ✅ 2026-12-14（Claude） |
| 開機後 device node 由 devtmpfs 建立 | L3 在 Pi 5 上 `mount \| grep devtmpfs`、`ls /dev/ttyAMA*` | ✅ 2026-12-16（Anthony）：`devtmpfs on /dev type devtmpfs`，`/dev/ttyAMA10` 存在 |

## 相關

**用在哪幾課**

- [M0 L2 純上游建置](../m0/l2-upstream-build/README.md)：驗證 ②
- 之後：M0 L5 選擇 post-build 還是 post-fakeroot 腳本；之後唯讀 rootfs 的權限設定

**相關觀念**

- [Buildroot 的 output 目錄](buildroot-output-dirs.md)：`target/` 與 `images/` 的差別
- [`sdcard.img` 怎麼組出來](sdcard-image-assembly.md)：`rootfs.ext4` 之後的步驟
- [rootfs](rootfs.md)

**文件**

- Buildroot manual「Customizing the generated target filesystem」

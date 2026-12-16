# M0 L2：先建一次純上游映像

> 狀態：建置完成、閱讀完成、自我檢查已批改（2026-12-14）。講義：[docs/m0-guide.md L2](../../../docs/m0-guide.md#l2先建一次純上游映像)。
> 上一課：[L1 固定 Buildroot 版本](../l1-pin-buildroot/README.md)　下一課：[L3 燒錄與第一次開機](../l3-flash-first-boot/README.md)

## 這課做了什麼

- 用上游 `raspberrypi5_defconfig` 建出基準線映像，放在 `output-upstream/`。
- 建置時間：`.config` 產生於 20:43，`sdcard.img` 完成於 21:02，總共約 **19 分鐘**（含下載）；`build/build-time.log` 記錄的建置步驟約 14 分鐘。
- 產物大小：`sdcard.img` 153 MB（p1 boot 32 MB + p2 rootfs 120 MB）、kernel `Image` 24 MB、3 個 DTB 各 77 KB。
- 讀完上游的 `config_5.txt`、`cmdline_5.txt`、`genimage.cfg.in`、`post-image.sh`，以及 `rpi-firmware` 的兩個選項。

## 這課學到什麼

```mermaid
flowchart LR
    DC["raspberrypi5_defconfig<br/>約 30 行"] -->|"make …_defconfig"| CFG[".config<br/>幾千行（含預設值）"]
    CFG -->|"make"| B["build/<br/>45 個 package"]
    B --> H["host/<br/>x86 工具、編譯器"]
    B --> T["target/<br/>rootfs 內容"]
    B --> K["images/Image、*.dtb"]
    T -->|"打包"| R["rootfs.ext4"]
    RF["rpi-firmware 選項<br/>→ config.txt、cmdline.txt"] --> PI["post-image.sh<br/>→ genimage.cfg"]
    K --> PI
    R --> PI
    PI -->|"genimage"| SD["sdcard.img<br/>p1 FAT + p2 ext4"]
```

一個 30 行的 defconfig，經過「展開設定 → 逐一建 package → 分成 host、target、images → genimage 組裝」，變成一個 153 MB 的可開機映像。

- **defconfig 沒寫的就是預設值**：要知道完整設定，看 `.config`，不看 defconfig。上游的 init 系統就是這樣判斷出來的。
- **host、target 是「在哪台機器執行」**，和 kernel 無關：`host/` 在你的主機上跑，`target/` 是要上 Pi 5 的 rootfs 內容，kernel 則在 `images/`。
- **`config.txt`、`cmdline.txt` 由 `rpi-firmware` 的選項決定**；L5 只要把選項指到自己的檔案，不必寫腳本。
- **`sdcard.img` 由 genimage 依 `images/genimage.cfg` 組出**；這份配方是 `post-image.sh` 用範本 `genimage.cfg.in` 填入檔案清單產生的。

## 指令解說

| 指令 | 意思 | 為什麼要打 |
|---|---|---|
| `export BR2_DL_DIR=$HOME/.cache/buildroot/dl` | 設定環境變數，讓 Buildroot 把原始碼下載到共用快取 | 不弄髒 submodule；L4 換 output 目錄時不必重新下載 |
| `make -C buildroot O=$PWD/output-upstream raspberrypi5_defconfig` | 在 `buildroot/` 執行 make；產物寫到 `O=` 指定的絕對路徑；目標是上游 defconfig | 產生完整的 `.config`，建置前必須有 |
| `time make -C buildroot O=$PWD/output-upstream 2>&1 \| tee output-upstream.log` | 建置整個系統；stderr 一起導出；同時印到螢幕並存成 log；`time` 量測時間 | 真正的建置。log 用來找錯誤；`time` 的結果只印在終端機，不在 log 裡 |
| `grep -v '^#' … \| grep -v '^$'` | 去掉註解行和空行 | 只看上游 defconfig 真正的設定 |
| `cat buildroot/board/raspberrypi/config_5.txt`、`cmdline_5.txt` | 讀開機設定與 kernel 參數 | 找出 `kernel=`、`console=`、`root=` |
| `cat …/post-image.sh`、`…/genimage.cfg.in` | 讀組裝腳本與分割區範本 | 了解 `sdcard.img` 是怎麼組出來的 |
| `grep -n 'CONFIG_FILE\|CMDLINE_FILE' buildroot/package/rpi-firmware/Config.in` | 在 rpi-firmware 的 Kconfig 定義裡找這兩個選項；`-n` 顯示行號，`\|` 是「或」 | 確認 `config.txt`、`cmdline.txt` 是用選項指定的，決定 L5 的做法 |

## 觀念筆記

這課的觀念之後都會再用到，所以都放在 `common/`：

| 觀念 | 一句話 |
|---|---|
| [Init 系統](../../common/init-system.md) | kernel 交棒後的第一個程式；上游用 BusyBox init，我們 L4 改 systemd |
| [Buildroot 的 output 目錄](../../common/buildroot-output-dirs.md) | host 在主機跑、target 上板子、kernel 在 images |
| [`sdcard.img` 怎麼組出來](../../common/sdcard-image-assembly.md) | rpi-firmware 選項 → post-image.sh → genimage |
| [tty 與 console](../../common/tty-and-console.md) | `ttyAMA10` 的名字拆解；console 與 getty 的差別 |
| [BusyBox](../../common/busybox.md) | 一個執行檔用 symlink 扮演幾百個指令（課後提問） |
| [fakeroot](../../common/fakeroot.md) | 打包時讓映像裡的擁有者變成 root（驗證 ②） |
| [Exit status](../../common/exit-status.md) | `&&`、`set -e` 靠程式回傳的數字決定（驗證 ③） |
| [binfmt_misc 與 qemu-user](../../common/binfmt-qemu-user.md) | 主機為什麼能執行 aarch64 的 busybox（課後實測） |

也用到：[交叉編譯](../../common/cross-compilation.md)（`aarch64-linux-gcc`、`file busybox`）、[MMU](../../common/mmu.md)（kernel 確認為 4K page）。

## 自我檢查問答

**1. 上游 `raspberrypi5_defconfig` 用的 init 系統是什麼？為什麼這樣判斷？** ❌

- 我的回答：aarch64？看它的核心架構是 ARM 架構。
- 訂正：`aarch64` 是 **CPU 架構**，init 系統是 kernel 啟動後第一個執行的**程式**（PID 1），兩者是不同的東西。上游用的是 **BusyBox init**。判斷方式：defconfig 裡找不到 `BR2_INIT_*`，表示用預設值；再到建出來的結果確認：`.config` 有 `BR2_INIT_BUSYBOX=y`、`target/sbin/init` 指向 `busybox`、`target/etc/init.d/` 裡是 `S01…` 這種 SysV 腳本。→ [Init 系統](../../common/init-system.md)

**2. `build/`、`host/`、`staging/`、`target/`、`images/` 各放什麼？** ⚠️ 三個對、兩個錯

- 我的回答：build = 每個原始碼的編譯過程 ✅；host = rpi 主機的 kernel 層？❌；staging = 給交叉編譯用的 sysroot ✅；target = 目標板子的 kernel 層架構？❌；images = 最終編譯出來的產物 ✅。
- 訂正：
  - `host/` 是**在你的 x86 主機上執行的工具**：交叉編譯器、genimage、mkfs 等。交叉編譯的用語裡，host 永遠指執行建置的那台機器。
  - `target/` 是 **rootfs 的內容**（BusyBox、glibc、`/etc`…），**不含 kernel**。kernel 在 `images/Image`。
  - 補充：`staging/` 其實是 symlink，指向 `host/aarch64-buildroot-linux-gnu/sysroot`。
  - → [Buildroot 的 output 目錄](../../common/buildroot-output-dirs.md)

**3. `sdcard.img` 是由哪個工具、依據哪個設定檔組出來的？** ⚠️ 大致對，缺了中間一步

- 我的回答：透過分割區的檔案（在哪裡？），然後使用 `genimage.cfg.in` 建立出來的。
- 訂正：工具是 **genimage**，由 `post-image.sh` 呼叫。設定檔不是直接用 `genimage.cfg.in`，而是 `post-image.sh` 拿這個**範本**把 `#BOOT_FILES#` 換成實際檔案清單，寫成 **`output-upstream/images/genimage.cfg`**。分割區的內容（`boot.vfat`、`rootfs.ext4`）都在 `output-upstream/images/`。→ [`sdcard.img` 怎麼組出來](../../common/sdcard-image-assembly.md)

**4. 上游的 `config.txt` 指定的 kernel 檔名是什麼？`cmdline.txt` 把 console 放在哪個 UART？** ✅

- 我的回答：kernel 檔名是 Image；console 是 `ttyAMA10, 115200`。
- 補充：大小寫要精確：`Image`（大寫 I），對應 `images/Image`。`cmdline` 裡其實有兩個 console：`console=tty1 console=ttyAMA10,115200`，最後一個成為 `/dev/console`。

**5. 為什麼頂層 `make` 不用加 `-j12`？** ✅

- 我的回答：因為一次建立一個 package，頂層再加也沒有幫助，反而輸出會交錯更難閱讀。
- 補充：log 的第 2 行就是證據：`/usr/bin/make -j1 O=…`，Buildroot 自己用 `-j1` 呼叫下一層。每個 package 內部的平行度由 `BR2_JLEVEL=0`（自動 = 核心數 + 1）決定。

## 課後提問

**閱讀 ④e（`grep CONFIG_FILE\|CMDLINE_FILE`）的結果是什麼意思？**

- 那兩行是 `rpi-firmware` package 在 Kconfig（`Config.in`）裡**定義的兩個字串選項**：「要把哪個檔案放進 boot 分割區當 `config.txt`、`cmdline.txt`」。上游 defconfig 把它們設成 `config_5.txt`、`cmdline_5.txt`，rpi-firmware 安裝時就把這兩個檔案複製到 `images/rpi-firmware/`，再由 genimage 放進 boot 分割區。`config_5.txt` 開頭的註解「You should override this file using BR2_PACKAGE_RPI_FIRMWARE_CONFIG_FILE」就是在說：要客製，就把選項指到你自己的檔案。→ [`sdcard.img` 怎麼組出來](../../common/sdcard-image-assembly.md)「第一段」

**tty 代表什麼？**

- teletypewriter（電傳打字機），Linux 用它來稱呼任何終端裝置。`ttyAMA10` = tty + AMA（ARM PL011 UART 驅動）+ 10（第 10 號 UART，Pi 5 的 debug 接頭）；`tty1` 是 HDMI 的虛擬終端機。→ [tty 與 console](../../common/tty-and-console.md)

**驗證 ①：`grep -n -A2 'prompt "Init system"' buildroot/system/Config.in` 顯示 `default BR2_INIT_BUSYBOX`。BusyBox init 是什麼 init system？**

- 先要知道 **BusyBox** 是什麼：一個約 800 KB 的執行檔，透過 269 個 symlink 扮演 `ls`、`sh`、`mount`、`getty`、`init` 等指令，執行時看 `argv[0]`（被叫的名字）決定扮演誰。→ [BusyBox](../../common/busybox.md)
- **BusyBox init** 就是其中的 init applet：一個精簡的 SysV 風格 init。它照著 `/etc/inittab` 先執行 sysinit 項目，再由 `/etc/init.d/rcS` 依檔名數字順序啟動 `S01…S50…` 腳本，最後用 `respawn` 開 getty；關機時 `rcK` 反向停止。→ [Init 系統](../../common/init-system.md)「BusyBox init 怎麼運作」

**驗證 ②：`target/` 有 kernel 嗎？擁有者是誰？和 `THIS_IS_NOT_YOUR_ROOT_FILESYSTEM` 有什麼關係？** ✅ 方向對，流程要精確

- 我的回答：`find` 沒有輸出。引用了警告檔的內容：Buildroot 不是以 root 執行，無法建立 device file、無法正確設定擁有者與權限，所以 target 不是正常的根目錄；要根目錄的話，就要啟用打包機制，把 image 打包到 SD 卡中？
- 補充：
  - `find` 沒有輸出 ✅，證明 kernel 不在 `target/`。UID 這題沒有回報數字，實際是 **1000**。
  - 打包機制**已經啟用了**（上游 defconfig 的 `BR2_TARGET_ROOTFS_EXT2=y`），每次建置都會自動執行。修正擁有者是在「`target/` → `rootfs.ext4`」這一步，在 **fakeroot** 裡用 `chown -R 0:0`、`makedevs` 處理，再用 `mkfs.ext4` 寫成映像；燒錄時不會再修正任何東西。
  - 完整的三步是：`target/` →（fakeroot + mkfs.ext4）→ `rootfs.ext4` →（genimage）→ `sdcard.img` →（dd，L3）→ SD 卡。
  - 證據：`/etc/passwd` 在 `target/` 是 UID 1000，在 `rootfs.ext4` 裡是 `User: 0`。→ [fakeroot](../../common/fakeroot.md)

**驗證 ③：`diff config_5.txt images/rpi-firmware/config.txt && echo 相同`** ✅ 結論對，補一個區別

- 我的回答：diff 有差異才印內容，`&& echo 相同` 只在 diff 沒找到差異時才執行；所以照著 defconfig 產生出來的是相同的。
- 補充：
  - 判斷依據其實是 diff 的 **exit status**：0 相同、1 不同、2 出錯，`&&` 只看這個數字。→ [Exit status](../../common/exit-status.md)
  - 「照著 defconfig」要分兩種：`config.txt`、`cmdline.txt` 是 rpi-firmware 用 `install -m 0644` **原封不動複製**的，所以相同；`genimage.cfg` 則是 `post-image.sh` 由範本**產生**的，和 `genimage.cfg.in` 不同（diff 回傳 1）。
  - 再往下一層也相同：`boot.vfat` 裡的 `config.txt` 和來源一模一樣（用 mtools 的 `mtype` 取出比對）。

**驗證：`debugfs -R 'ls -l /bin'` 映像裡的擁有者是 `0 0` 還是 `1000 1000`？** ✅

- 我的回答：`0 0`；`ls -ln output-upstream/target/bin` 則是 `1000 1000`。
- 補充：截圖裡還有一個發現：busybox 在 `target/` 是 `-rwxr-xr-x`（0755），在映像裡是 `104755`，也就是 **setuid（4755）**，由 fakeroot 裡的 `makedevs` 依 `BUSYBOX_PERMISSIONS` 設定。→ [fakeroot](../../common/fakeroot.md)「意外發現」

**`mkfs.ext4 … rootfs.ext2 "120M"` 這行是把擁有者改成 root，然後產生 120 MB 的 rootfs.ext2？** ⚠️ 後半對，前半不對

- 後半 ✅：這行產生 120 MB 的 `rootfs.ext2`（`rootfs.ext4` 是指向它的 symlink）。
- 前半 ❌：改擁有者的是腳本**第一行** `chown -h -R 0:0`。`mkfs.ext4` 不改任何東西，它用 `-d` 讀目錄內容，把讀到的（fakeroot 提供的假擁有者）寫進映像。每個參數的意思和來源選項，見 [fakeroot](../../common/fakeroot.md)「`mkfs.ext4` 那一行逐項拆解」。

**三個收尾驗證（Anthony 請 Claude 直接做，2026-12-14）**

1. **讀 inittab，哪幾行是 sysinit、哪幾行是 respawn？**
   - 17 行有效設定：第 1–12 行是 `sysinit`（掛 `/proc`、把 `/` 重新掛成可寫、`mount -a`、建 `/dev/fd` 等 symlink、設 hostname，最後執行 `rcS`）；第 13–14 行是 `respawn`（`console` 和 `tty1` 的 getty）；第 15–17 行是 `shutdown`。
   - 值得注意：`rcS` 啟動的 syslogd、crond 都**不是** respawn，掛掉沒人重啟。→ [Init 系統](../../common/init-system.md)「上游 inittab 逐行」
2. **在主機上直接執行 busybox 會出現什麼錯誤？** 和預期不同，見下方旁支的 Claude 更正。
   - 實際是 `aarch64-binfmt-P: Could not open '/lib/ld-linux-aarch64.so.1'`，exit 255。主機裝了 qemu-user-static，kernel 透過 binfmt_misc 把 aarch64 程式交給 qemu；qemu 在主機的 `/lib` 找不到 aarch64 的動態連結器。
   - 設定 `QEMU_LD_PREFIX=$PWD/output-upstream/target` 後就能執行：`busybox --list` 有 279 個 applet，執行 symlink `target/bin/ls` 會表現得像 ls。→ [binfmt_misc 與 qemu-user](../../common/binfmt-qemu-user.md)
3. **新的 daemon 要取名 S30 還是 S60？** **S60**。
   - `rcS` 依檔名順序執行，網路在 `S40network`；S30 會在網路設定之前啟動。
   - 但檔名順序只保證「執行過」，不保證「準備好」，也沒有相依性和自動重啟。我們改用 systemd 的 `After=`、`Wants=network-online.target`、`Restart=on-failure` 解決。→ [Init 系統](../../common/init-system.md)「靠檔名排順序」

## 旁支

- **Claude 的更正（2026-12-14）**：[BusyBox](../../common/busybox.md) 和 [交叉編譯](../../common/cross-compilation.md) 原本寫「在 x86 主機上直接執行 busybox 會出現 `Exec format error`，要等 L3 才能執行」。實測在你的主機上不是這樣：主機裝了 qemu-user-static，錯誤是找不到 aarch64 動態連結器，設定 `QEMU_LD_PREFIX` 後可以執行。「x86 CPU 不能執行 aarch64 指令」仍然成立，是 qemu 用軟體模擬。兩份筆記都已更正並加上更正紀錄。

- **Claude 的更正**：筆記和講義原本寫交叉編譯器叫 `aarch64-buildroot-linux-gnu-gcc`。實際查 `output-upstream/host/bin/`，外部 Bootlin toolchain 在 Buildroot 裡叫 **`aarch64-linux-gcc`**（前綴來自 `BR2_TOOLCHAIN_EXTERNAL_PREFIX="$(ARCH)-linux"`），而且是指向 `toolchain-wrapper` 的 symlink；完整 tuple 只出現在 sysroot 的目錄名稱。已更正 [交叉編譯](../../common/cross-compilation.md) 與講義 L0、L2。
- **MMU 筆記的待驗證項目有結果了**：kernel `.config` 確認為 `CONFIG_ARM64_4K_PAGES=y`，Raspberry Pi 的 `bcm2712_defconfig` 確認為 16K。
- **p1 從第 1 個磁區開始**：`fdisk -l` 顯示 boot 分割區緊接在 MBR 後面，沒有對齊 1 MB。一般建議對齊，L5 寫自己的 genimage 設定時再討論。

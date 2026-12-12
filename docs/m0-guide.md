# M0 學習講義：從零到 Pi 5 開機

> 狀態：v1（2026-12-09）。
> 這份是「為什麼」，[m0-buildroot.md](m0-buildroot.md) 是「做什麼」，[architecture.md](architecture.md) 是圖。三份對照著看。

## 怎麼用這份講義

- 一次一課。每課的格式固定：**觀念 → 你要打的指令 → 預期結果 → 常見坑 → 自我檢查**。
- 指令由你自己打，把輸出貼給 Claude 解讀。看不懂的輸出不要跳過，那通常就是要學的地方。
- 自我檢查的問題答得出來，才進下一課。答不出來就回頭看「觀念」或問。
- 長時間建置、燒錄 SD 卡、安裝套件，都是你自己決定什麼時候做。
- 每上完一課，課程筆記與觀念筆記記在 [notes/](../notes/README.md)，下表的「筆記」欄連過去。

| 課 | 主題 | 對應 m0-buildroot.md | 大約時間 | 筆記 |
|---|---|---|---|---|
| [L0](#l0嵌入式-linux-的全貌) | 嵌入式 Linux 的全貌 | — | 30 分鐘閱讀 | [L0 筆記](../notes/m0/l0-big-picture/README.md) |
| [L1](#l1host-環境與固定-buildroot-版本) | Host 環境與固定 Buildroot 版本 | 步驟 1–2 | 20 分鐘 | [L1 筆記](../notes/m0/l1-pin-buildroot/README.md) |
| [L2](#l2先建一次純上游映像) | 先建一次純上游映像 | 步驟 3 | 1 小時（多數在等） |  |
| [L3](#l3燒錄與第一次開機) | 燒錄與第一次開機 | 步驟 3、8、9 | 45 分鐘 |  |
| [L4](#l4br2-external-與自己的-defconfig) | br2-external 與自己的 defconfig | 步驟 4–5 | 1 小時 |  |
| [L5](#l5board-檔案overlaypost-buildpost-image) | Board 檔案：overlay、post-build、post-image | 步驟 6 | 1.5 小時 |  |
| [L6](#l6一條-make燒錄驗收) | 一條 make、燒錄、驗收 | 步驟 7–9 | 1.5 小時 |  |
| [L7](#l7文件與收尾) | 文件與收尾 | 步驟 10 | 30 分鐘 |  |

---

## L0：嵌入式 Linux 的全貌

> 課程筆記：[l0-big-picture](../notes/m0/l0-big-picture/README.md)

### 觀念

**1. 任何一個嵌入式 Linux 系統都由四大件組成：**

| 元件 | 做什麼 | 在我們的 Pi 5 上 |
|---|---|---|
| Toolchain | 在 x86 主機上產生 ARM 程式的編譯器、連結器、C 函式庫 | Bootlin 預先建好、由 Buildroot 下載管理的 aarch64 glibc toolchain |
| Bootloader | 上電後把 kernel 載入記憶體並跳過去執行 | Pi 5 的 EEPROM bootloader（不是 U-Boot） |
| Kernel | 管理硬體、行程、記憶體、檔案系統 | Raspberry Pi 維護的 Linux kernel 分支 |
| Root filesystem | `/` 底下的一切：init、shell、函式庫、設定檔、你的程式 | Buildroot 產生的 `rootfs.ext4` |

記住這張表。之後遇到任何問題，先問自己「這是四大件中哪一件的問題」，範圍就縮小了。

**2. 交叉編譯（cross compilation）。** 你的主機是 x86_64，Pi 5 是 aarch64。在主機上用 `gcc` 編出來的程式 Pi 5 跑不了，所以需要一個「在 x86 上執行、產生 aarch64 程式」的編譯器。名詞對照：

- **host**：你正在打指令的電腦（Ubuntu）
- **target**：最後要跑程式的板子（Pi 5）
- **tuple**：`aarch64-buildroot-linux-gnu` = 架構-供應商-作業系統-ABI，toolchain 的工具都以它為前綴

**3. 為什麼用 Buildroot？**

| 選項 | 優點 | 為什麼這個專案不選 |
|---|---|---|
| Raspberry Pi OS（Debian） | 最快能用，`apt install` 什麼都有 | 映像很大、內容不是你決定的、無法重現；學不到系統怎麼組起來 |
| Yocto | 業界大型產品常用，功能最完整 | 學習曲線陡，第一次建置要好幾個小時；對一個人的 side project 太重 |
| **Buildroot** | 一個 defconfig 檔決定整個系統；準備 toolchain，從原始碼建出 kernel、rootfs、SD 卡映像；可重現 | 沒有套件管理（`apt`），改東西要重建映像，這正是嵌入式產品的常態 |

Buildroot 的核心想法：**映像是建置的產物，不是在板子上一個一個裝出來的。** 板子上的狀態永遠可以從 git 裡的設定重新建出來。這也是 M4 OTA「整顆映像更新」能成立的前提。

**4. 開機流程與建置流程。** 先看 [architecture.md](architecture.md) 的圖 1、2、3。現在不用全懂，L2、L3 會實際對照。

### 你要打的指令

這課只讀不做。讀這兩樣：

- [architecture.md](architecture.md) 全文
- Bootlin 的 [Buildroot 訓練投影片](https://bootlin.com/doc/training/buildroot/)：先看到「Buildroot basics」那段即可

### 自我檢查

1. 四大件分別是什麼？Pi 5 的 bootloader 是哪一個？
2. host 和 target 差在哪？為什麼不能直接用 Ubuntu 的 `gcc`？
3. 在 Raspberry Pi OS 上 `apt install mosquitto`，和在 Buildroot 裡加 mosquitto，差別在哪？
4. Pi 5 開機時，第一個讀 SD 卡的是誰？它讀的第一個檔案是什麼？

---

## L1：Host 環境與固定 Buildroot 版本

> 課程筆記：[l1-pin-buildroot](../notes/m0/l1-pin-buildroot/README.md)

### 觀念

**1. Host 套件。** Buildroot 盡量自己建出所有工具，但仍需要主機有基本的 `make`、`gcc`、`perl`、`python3` 等。已確認你的主機都有，`libncurses-dev`（menuconfig 的文字介面）與 `picocom` 也已安裝。

**2. 為什麼用 git submodule 固定版本。** Buildroot 每季發一版（`.02`、`.05`、`.08`、`.11`），每一版的 package 版本、選項名稱都可能改。如果只寫「去下載 Buildroot」，半年後別人（或你自己）就建不出同一個映像。submodule 把「用的是 Buildroot 哪一個 commit」記在你的 repo 裡，`git clone --recursive` 就能拿到完全相同的版本。

**3. 為什麼選 `.02`。** Buildroot 的 `YYYY.02` 是長期維護版（LTS），一整年都會有 `.02.1`、`.02.2` 這種只修 bug 和安全問題的小版本。

### 你要打的指令

```bash
cd ~/work/linux/linux-gateway
git status                          # 確認在 feat/boot、工作區乾淨

git submodule add https://gitlab.com/buildroot.org/buildroot.git buildroot
git -C buildroot tag -l '2026.02*'  # 列出可用的 2026.02.x
git -C buildroot checkout 2026.02.<最新小版號>

git submodule status                # 應顯示 commit 與 tag
ls buildroot/configs/raspberrypi5_defconfig
ls buildroot/board/raspberrypi5/ buildroot/board/raspberrypi/
make -C buildroot help | head -40
```

確認無誤後 commit：

```bash
git add .gitmodules buildroot
git commit -m "Add Buildroot 2026.02.<x> as a submodule"
```

### 預期結果

- `git submodule status` 印出一行 `<commit> buildroot (2026.02.x)`。
- `raspberrypi5_defconfig` 存在。
- `make help` 列出 `menuconfig`、`savedefconfig`、`list-defconfigs` 等目標。

### 常見坑

- **clone 很慢**：Buildroot 完整歷史幾百 MB，第一次 clone 需要幾分鐘。
- **在 `buildroot/` 裡改檔案**：絕對不要。所有自訂都放 `br2-external/`。`git -C buildroot status` 應該永遠是乾淨的。

### 自我檢查

1. submodule 在主 repo 裡實際記錄了什麼？（提示：`git ls-tree HEAD buildroot`）
2. 別人 clone 你的 repo 時，要怎麼拿到 Buildroot？
3. 為什麼不直接把 Buildroot 的原始碼複製進 repo？

---

## L2：先建一次純上游映像

### 觀念

**1. 為什麼先建「沒改過」的版本。** 第一次開機失敗的原因可能有很多：電源、SD 卡、EEPROM 版本、線材、建置環境。如果一開始就加了自己的設定，失敗時分不清是誰的錯。先用上游 `raspberrypi5_defconfig` 建一次、開機成功，就把硬體與工具鏈這些變數全部排除。之後再壞，一定是你改的東西造成的。這是嵌入式除錯最重要的習慣：**先建立已知可用的基準線，再一次改一個變數。**

**2. defconfig 與 `.config`。** `make raspberrypi5_defconfig` 會把那個只記差異的小檔展開成完整的 `output/.config`。L4 會再深入。

**3. out-of-tree 建置（`O=`）。** 所有產物寫到 `O=` 指定的目錄，Buildroot 原始碼樹保持乾淨。不同設定可以用不同的 output 目錄並存，砍掉 output 目錄就等於全部重來。

**4. 平行建置。** Buildroot 會自動用多核心編譯「每一個 package 內部」（`BR2_JLEVEL`，預設 = 核心數 + 1）。但 package 之間預設是一個接一個做，**頂層不要加 `-j`**。

**5. 下載快取。** 設定 `BR2_DL_DIR` 讓下載的原始碼放在 output 之外，之後砍掉 output 重建就不用重新下載。

### 你要打的指令

```bash
export BR2_DL_DIR=$HOME/.cache/buildroot/dl

make -C buildroot O=$PWD/output-upstream raspberrypi5_defconfig
time make -C buildroot O=$PWD/output-upstream 2>&1 | tee output-upstream.log
```

建置約 20–40 分鐘（toolchain 是下載預建的，主要時間花在 kernel）。**等待期間做這些閱讀**（這段才是這課的重點）：

```bash
# 1. 上游 defconfig：哪些設定和預設不同？
cat buildroot/configs/raspberrypi5_defconfig

# 2. board 檔案：Pi 5 專用的與 Pi 家族共用的
ls -l buildroot/board/raspberrypi5/ buildroot/board/raspberrypi/
cat buildroot/board/raspberrypi/post-image.sh
cat buildroot/board/raspberrypi*/genimage*.cfg*

# 3. config.txt、cmdline.txt 從哪來？
grep -n 'CONFIG_FILE\|CMDLINE' buildroot/package/rpi-firmware/Config.in
```

建完後看產物：

```bash
ls output-upstream/
ls output-upstream/images/ output-upstream/images/rpi-firmware/
cat output-upstream/images/rpi-firmware/config.txt
cat output-upstream/images/rpi-firmware/cmdline.txt
ls output-upstream/host/bin/ | grep gcc
file output-upstream/target/bin/busybox
du -sh output-upstream/images/*
```

### 預期結果

- 最後一行沒有 `Error`，`output-upstream/images/sdcard.img` 存在。
- `file .../busybox` 顯示 `ELF 64-bit LSB ... ARM aarch64`，證明是交叉編譯出來的。
- 把 `config.txt` 裡的 `kernel=`、`cmdline.txt` 裡的 `console=` 和 `root=` 記下來，L3 會用到。

### 常見坑

- **建置中斷**：再跑一次同一條指令即可，Buildroot 會從中斷的 package 繼續（靠 `output/build/<pkg>/.stamp_*`）。
- **某個 package 下載失敗**：通常是網路問題，重跑即可；一直失敗就把 log 最後 30 行貼出來。
- **改了設定以為重跑 `make` 就會生效**：Buildroot 不追蹤設定變更對已建 package 的影響。這課不改設定，L4 會講什麼時候要 `make <pkg>-rebuild` 或整個重建。

### 自我檢查

1. 上游 `raspberrypi5_defconfig` 用的 init 系統是什麼？為什麼這樣判斷？
2. `output/` 底下的 `build/`、`host/`、`staging/`、`target/`、`images/` 各放什麼？（對照 architecture.md 圖 3 的表）
3. `sdcard.img` 是由哪個工具、依據哪個設定檔組出來的？
4. 上游的 `config.txt` 指定的 kernel 檔名是什麼？`cmdline.txt` 把 console 放在哪個 UART？
5. 為什麼頂層 `make` 不用加 `-j12`？

---

## L3：燒錄與第一次開機

### 觀念

**1. 燒錄是把整個磁碟映像寫進 SD 卡。** `dd` 不認檔案系統，它就是把 `sdcard.img` 的每個位元組依序寫到 `/dev/sdX`。寫錯裝置就會把那顆磁碟（可能是你的系統碟）整個蓋掉，無法還原。所以每次都要：

1. 插卡前 `lsblk` 一次，插卡後再 `lsblk` 一次，多出來的那個才是 SD 卡。
2. 確認容量和 SD 卡相符、`RM`（removable）欄是 1。
3. 寫的是整顆裝置（`/dev/sdX`），不是分割區（`/dev/sdX1`）。

**2. Debug Probe 與 serial console。** Debug Probe 的 **U 埠**（UART）用 3-pin JST-SH 線接到 Pi 5 兩個 micro-HDMI 之間的 debug UART 接頭；USB 接到主機後出現 `/dev/ttyACM0`。`picocom` 是終端機程式，把你的鍵盤輸入送到 UART、把 UART 收到的字印出來。115200 8N1 = 每秒 115200 bit、8 個資料位元、無同位元、1 個停止位元，兩端必須一致。

**3. 讀開機 log 就是在讀 architecture.md 的圖 2。** 你會依序看到：

| log 的樣子 | 對應階段 |
|---|---|
| `RPi: BOOTLOADER release ...`、`Read config.txt` 等 | ③④ EEPROM bootloader（Pi 5 出廠 EEPROM 設定通常已開啟 `BOOT_UART`，若完全沒有這段就是沒開） |
| `Booting Linux on physical CPU 0x0` | ⑥ kernel 開始執行 |
| `Kernel command line: ...` | ⑤ 傳給 kernel 的 cmdline |
| `EXT4-fs (mmcblk0p2): mounted filesystem` | ⑥ rootfs 掛上 |
| `Run /sbin/init as init process` | ⑦ 交給 init |
| `Welcome to Buildroot`、`buildroot login:` | ⑧ getty |

### 你要打的指令

**前置：** 確認你的帳號能開 `/dev/ttyACM0`：

```bash
ls -l /dev/ttyACM0         # 群組通常是 dialout
groups                     # 你在 dialout 群組裡嗎？
```

不在的話要 `sudo usermod -aG dialout $USER` 再重新登入（這是改主機設定，你決定）。

**燒錄：**

```bash
lsblk -o NAME,SIZE,RM,TYPE,MODEL,MOUNTPOINTS    # 插卡前
# 插入 SD 卡
lsblk -o NAME,SIZE,RM,TYPE,MODEL,MOUNTPOINTS    # 插卡後，找出新出現的 sdX
# 如果卡上的分割區被自動掛載，先卸載：
#   udisksctl unmount -b /dev/sdX1  （每個掛載的分割區都要）
sudo dd if=output-upstream/images/sdcard.img of=/dev/sdX bs=4M conv=fsync status=progress
sync
```

**開機：**

1. 先開 console：`picocom -b 115200 /dev/ttyACM0`（離開：`Ctrl-A` 再 `Ctrl-X`）
2. SD 卡插進 Pi 5，接網路線，**最後**接 27 W 電源（這樣才看得到最早的 log）
3. 看到 login prompt 後用 `root` 登入，然後：

```bash
uname -a
cat /proc/cmdline
cat /etc/os-release
ps | head            # PID 1 是誰？
mount | grep ' / '
ls /dev/ttyAMA*
```

把整段開機 log 存下來貼給 Claude，一起逐段對照圖 2。

### 預期結果

- 看到完整的開機 log 與 login prompt，`root` 無密碼登入。
- `uname -a` 顯示 `aarch64`。

### 常見坑

| 現象 | 可能原因 |
|---|---|
| picocom 完全沒字 | 接在 Debug Probe 的 D 埠而不是 U 埠；Pi 端接頭沒插緊；`console=` 不是 ttyAMA10 |
| 只有亂碼 | 鮑率不是 115200 |
| 有 bootloader log，kernel 後就沒字 | `cmdline.txt` 的 console 設到別的地方（例如只有 HDMI 的 `tty1`）；接 HDMI 看看 |
| 紅燈亮、綠燈不閃，沒有任何 log | SD 卡沒寫好或沒插好；EEPROM bootloader 太舊（見 m0-buildroot.md 風險表） |
| 開機到一半重開 | 電源不足，換官方 27 W 電源 |
| `Permission denied` 開不了 ttyACM0 | 不在 `dialout` 群組 |

### 自我檢查

1. 怎麼確定 `/dev/sdX` 是 SD 卡而不是你的硬碟？列出至少兩個依據。
2. 為什麼寫 `/dev/sdX` 而不是 `/dev/sdX1`？
3. 從你的 log 指出：bootloader 結束、kernel 開始、rootfs 掛上、init 開始，分別在哪一行？
4. `/proc/cmdline` 的內容和 SD 卡上的 `cmdline.txt` 一樣嗎？不一樣的部分是誰加的？
5. 基準線成功之後，`output-upstream/` 還需要留著嗎？

---

## L4：br2-external 與自己的 defconfig

### 觀念

**1. Kconfig。** Buildroot（和 Linux kernel）用 Kconfig 描述「有哪些選項、選項之間的相依」。`menuconfig` 是它的文字介面。

| 檔案 | 內容 | 要 commit 嗎 |
|---|---|---|
| `output/.config` | **全部**選項的值，幾千行 | 否，它是產物 |
| `*_defconfig` | **只有和預設值不同**的選項，幾十行 | 是，這就是系統的「原始碼」 |

流程永遠是：`make xxx_defconfig`（展開）→ `make menuconfig`（改）→ `make savedefconfig`（壓縮存回 defconfig）→ `git diff` 檢查 → commit。不要手改 `.config`，因為手改不會處理選項之間的相依，容易得到不一致的設定。

**2. br2-external。** 讓你把自己的 defconfig、board 檔案、自訂 package 放在 Buildroot 樹之外。三個必要檔：

| 檔案 | 作用 |
|---|---|
| `external.desc` | 名字（`LINUX_GATEWAY`）。Buildroot 會因此提供變數 `BR2_EXTERNAL_LINUX_GATEWAY_PATH` 指向這個目錄 |
| `Config.in` | 自訂 package 的 Kconfig 選項，會出現在 menuconfig 的「External options」 |
| `external.mk` | 自訂 package 的 make 規則 |

**3. `BR2_EXTERNAL` 會被記住。** 第一次 `make BR2_EXTERNAL=... xxx_defconfig` 後，路徑存進 output 目錄，之後在同一個 output 下執行 `make` 不必再帶。

**4. 改了設定要重建多少。** Buildroot 不會自動判斷。經驗法則：

- 只加新 package：`make` 即可。
- 改了某個 package 的選項：`make <pkg>-dirclean && make`。
- 改了 toolchain、init 系統、C 函式庫這類「全域」選項：砍掉 `output/` 整個重建。這就是 init 要在 M0 先定案的原因。

### 你要打的指令

建骨架：

```bash
mkdir -p br2-external/configs
```

`br2-external/external.desc`：

```
name: LINUX_GATEWAY
desc: Linux IoT gateway for Raspberry Pi 5
```

`br2-external/Config.in`（先只放註解，M2 起加 package）：

```
# Custom packages for linux-gateway are added here from M2 on.
```

`br2-external/external.mk`：

```make
include $(sort $(wildcard $(BR2_EXTERNAL_LINUX_GATEWAY_PATH)/package/*/*.mk))
```

驗證 Buildroot 認得它：

```bash
make -C buildroot BR2_EXTERNAL=$PWD/br2-external list-defconfigs | tail -5
```

做自己的 defconfig：

```bash
cp buildroot/configs/raspberrypi5_defconfig br2-external/configs/linux_gateway_defconfig
make -C buildroot O=$PWD/output BR2_EXTERNAL=$PWD/br2-external linux_gateway_defconfig
make -C output menuconfig
```

在 menuconfig 裡改這些（`/` 可以搜尋選項名稱，例如搜 `INIT_SYSTEMD`）：

| 選單位置 | 選項 | 值 |
|---|---|---|
| Build options | Download dir | `$(HOME)/.cache/buildroot/dl` |
| Build options | Enable compiler cache、Compiler cache location | 開、`$(HOME)/.cache/buildroot/ccache` |
| System configuration | System hostname | `gateway` |
| System configuration | System banner | `linux-gateway` |
| System configuration | Init system | systemd |
| System configuration | Run a getty after boot → TTY port | `ttyAMA10` |
| Target packages → Networking applications | openssh | 開 |
| Filesystem images → ext2/3/4 | exact size | `256M` |

存檔離開，然後：

```bash
make -C output savedefconfig
git diff br2-external/configs/linux_gateway_defconfig
```

overlay 與 script 的路徑設定留到 L5 檔案建好後再加。

### 預期結果

- `list-defconfigs` 最後出現 `External configs in "Linux IoT gateway for Raspberry Pi 5"` 與 `linux_gateway_defconfig`。
- `git diff` 只出現你在表格裡改的項目（選 systemd 時 Buildroot 可能自動帶出幾個相依選項，逐一看懂再接受）。

先不要 `make` 整個建置，L5 加完 board 檔案再一起建。

### 常見坑

- **`savedefconfig` 存到哪？** 存回你上次載入的那個 defconfig 檔（記錄在 `.config` 的 `BR2_DEFCONFIG`）。如果存到 `buildroot/configs/` 就是載入錯了。
- **選項在 menuconfig 裡找不到**：被相依條件隱藏了。用 `/` 搜尋，結果會列出 `Depends on:`。

### 自我檢查

1. `.config` 和 defconfig 哪一個要 commit？為什麼另一個不要？
2. `external.desc` 裡的 `name` 會變成哪個變數？在哪裡會用到它？
3. 從 BusyBox init 改成 systemd，為什麼要整個重建而不是 `make` 就好？
4. defconfig 裡寫 `$(HOME)` 而不是 `/home/anthony`，好處是什麼？

---

## L5：Board 檔案：overlay、post-build、post-image

### 觀念

**1. 三種客製 rootfs 的方式，時機不同：**

| 方式 | 什麼時候執行 | 適合放什麼 |
|---|---|---|
| `rootfs-overlay/` | 所有 package 安裝完、打包前，原樣複製到 `target/` | 固定內容的設定檔（`sshd_config.d/`、`systemd/network/*.network`） |
| `post-build.sh` | overlay 複製完之後，參數 `$1` = target 目錄 | 每次建置會變的內容（版本號）、不能進 git 的內容（SSH 公鑰） |
| `post-image.sh` | rootfs 映像打包完之後，參數 `$1` = images 目錄 | 組合最終磁碟映像（genimage） |

順序請對照 architecture.md 圖 3 的 ③④⑥。

**2. 先找 Buildroot 已經有的選項，再決定要不要自己寫 script。** 例如 L2 你查過 `rpi-firmware` 是否提供指定 `config.txt`、`cmdline.txt` 的選項；如果有，就用選項而不是在 `post-image.sh` 裡替換檔案。同樣，systemd 搭配 `BR2_SYSTEM_DHCP` 時 Buildroot 可能已經會產生 networkd 設定，建完看 `output/target/etc/systemd/network/` 再決定 overlay 需不需要放。**能用設定解決就不寫 script，script 越少越好維護。**

**3. 秘密不進 git。** SSH 公鑰雖然不算秘密，但它是「你個人的」，不該綁在 repo 裡。`post-build.sh` 從環境變數 `GATEWAY_SSH_PUBKEY`（預設 `~/.ssh/id_ed25519.pub`）讀進來。私鑰更是永遠不碰。

**4. SSH 只允許金鑰。** 用 sshd 的 drop-in 設定（`/etc/ssh/sshd_config.d/*.conf`），不改主設定檔：

```
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin prohibit-password
```

注意 root 在 UART console 上仍是無密碼登入，這是開發期的取捨，M5 會收緊。

**5. 版本資訊。** Buildroot 會自己產生 `/etc/os-release`（含 Buildroot 版本 `VERSION_ID`）。我們在 `post-build.sh` 加上 `IMAGE_VERSION=<git describe>`，之後 M4 的 OTA 才知道「板子上跑的是哪一次建置」。

### 你要打的指令

這課的檔案內容在當下對照 L2 的閱讀結果一起寫，Claude 會提供草稿讓你逐行看懂再存檔。要產出的檔案：

```
br2-external/board/raspberrypi5/
├── config.txt              從上游複製，確認 debug UART 相關設定
├── cmdline.txt             console=ttyAMA10,115200 root=/dev/mmcblk0p2 rootwait
├── post-build.sh           SSH 公鑰、IMAGE_VERSION
├── post-image.sh           只有在 rpi-firmware 沒有對應選項時才需要
├── genimage.cfg            M0 沿用上游
└── rootfs-overlay/etc/ssh/sshd_config.d/10-gateway.conf
```

然後在 menuconfig 設定 overlay、post-build、post-image 路徑（用 `$(BR2_EXTERNAL_LINUX_GATEWAY_PATH)/board/raspberrypi5/...`），`savedefconfig`，再建置：

```bash
chmod +x br2-external/board/raspberrypi5/*.sh
make -C output 2>&1 | tee output.log
```

建完先在主機上檢查，不急著燒錄：

```bash
ls -la output/target/root/.ssh/
cat output/target/etc/os-release
cat output/target/etc/ssh/sshd_config.d/10-gateway.conf
ls output/target/etc/systemd/network/
cat output/images/rpi-firmware/cmdline.txt
```

### 預期結果

- `authorized_keys` 是你的公鑰；`os-release` 有 `IMAGE_VERSION`。
- `cmdline.txt` 是我們的版本。

### 常見坑

- **script 沒有執行權限**：建置會在最後失敗，記得 `chmod +x` 並 commit 權限。
- **script 裡用了主機的絕對路徑**：換台電腦就壞。一律用 `$1`、`$BINARIES_DIR`、`$TARGET_DIR` 或相對於 script 本身的路徑。
- **`authorized_keys` 權限太寬**：sshd 會拒絕使用。目錄 700、檔案 600。

### 自我檢查

1. 為什麼 SSH 公鑰用 post-build 放，而 sshd 設定用 overlay 放？
2. post-build.sh 執行時，overlay 的檔案已經在 `target/` 裡了嗎？
3. 如果想改 `config.txt`，要改哪個檔案、跑什麼指令才會進到 `sdcard.img`？
4. `PermitRootLogin prohibit-password` 的意思是什麼？

---

## L6：一條 make、燒錄、驗收

### 觀念

**1. 頂層 Makefile 是「把正確的參數記起來」。** 每次都打 `make -C buildroot O=... BR2_EXTERNAL=...` 容易錯，包成一個頂層 `Makefile`，讓 `make`、`make menuconfig`、`make savedefconfig` 都在 repo 根目錄就能用。內容見 m0-buildroot.md 步驟 7。

**2. 可重現性要實際驗證。** 「我這邊建得出來」不算數，因為你的主機上可能有沒 commit 的檔案、設好的環境變數。真正的測試是：**在全新的 clone 裡，只打一條 `make`**。

**3. 驗收清單就是完成標準。** 每一項都要實際在板子上做過，不靠推論。

### 你要打的指令

寫好頂層 `Makefile` 後（注意 recipe 必須用 Tab 縮排）：

```bash
make savedefconfig && git status         # 不應該有非預期的變更
```

全新 clone 測試（放在 repo 外，建完可刪）：

```bash
git clone --recursive ~/work/linux/linux-gateway /tmp/lg-clean
cd /tmp/lg-clean && git checkout feat/boot && git submodule update --init
time make
ls -lh output/images/sdcard.img
```

燒錄（同 L3，先 `lsblk`），開機後照 m0-buildroot.md 步驟 9 的驗證清單逐項做，結果貼給 Claude 確認：

```bash
# 在 Pi 5 的 console 上
uname -a; cat /etc/os-release; systemctl is-system-running; systemctl --failed
ip addr show eth0; systemd-analyze
# 在主機上
ssh root@<ip>                                     # 應成功
ssh -o PubkeyAuthentication=no root@<ip>          # 應被拒
```

再 `reboot` 三次，每次都回到 login prompt。

### 預期結果

- 全新 clone 不需任何手動步驟就產出 `sdcard.img`，而且第二次建置因為下載快取與 ccache 明顯變快。
- 驗證清單全部通過。

### 常見坑

- **全新 clone 建不起來，但原目錄可以**：有檔案沒 commit（`git status` 看 untracked），或依賴了你 shell 裡的環境變數。
- **`systemctl is-system-running` 回 `degraded`**：用 `systemctl --failed` 看是哪個 unit，逐一判斷是否可接受。
- **SSH 連不上**：先在 console 上看 `ip addr` 有沒有位址、`systemctl status sshd`。

### 自我檢查

1. 為什麼要在全新 clone 測，而不是在原本的目錄 `make clean && make`？
2. `systemd-analyze` 的數字是什麼意思？記下來做什麼用？
3. 第二次建置為什麼比較快？哪些東西被重用了？

---

## L7：文件與收尾

### 觀念

文件是給未來的自己的。M0 結束時寫下的東西，M4 要改分割區、M5 要寫 CI 時都會回來看。

### 要做的事

- `docs/hardware.md`：Pi 5 接頭與腳位表（debug UART、GPIO14/15 保留給 STM32、3.3 V／GND）、Debug Probe 接法、電源規格、接線照片。
- `README.md` 的 Building 章節（英文）：host 需求、`git clone --recursive`、`make`、燒錄、登入方式。
- PLAN.md 與 README 勾選 M0；記下首次建置時間、映像大小、開機時間。
- 合併回 `main` 前，先讓 Anthony 確認。

### 自我檢查（M0 總複習）

1. 不看文件，畫出 Pi 5 從上電到 login prompt 的流程，並標出每一步的設定檔在 repo 哪裡。
2. 解釋 defconfig、overlay、post-build、post-image 各自的角色。
3. 如果明天要把 hostname 改成 `gw-01`，要改哪裡、跑哪些指令、要不要重燒？
4. M2 要加 kernel module 時，會動到這次建立的哪些檔案？

---

## 參考資料

| 資料 | 什麼時候看 |
|---|---|
| [The Buildroot user manual](https://buildroot.org/downloads/manual/manual.html) | 隨時查。重點章節：Getting started、Buildroot configuration、Keeping customizations outside of Buildroot（br2-external）、Customizing the generated target filesystem |
| [Bootlin Buildroot 訓練教材](https://bootlin.com/doc/training/buildroot/) | L0、L4、L5 |
| [Bootlin Embedded Linux 訓練教材](https://bootlin.com/doc/training/embedded-linux/) | 想更深入理解 toolchain、bootloader、kernel 時 |
| [Raspberry Pi：config.txt](https://www.raspberrypi.com/documentation/computers/config_txt.html) | L2、L5 |
| [Raspberry Pi：bootloader 與 EEPROM](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html) | L3（開不了機時） |
| [Raspberry Pi Debug Probe](https://www.raspberrypi.com/documentation/microcontrollers/debug-probe.html) | L3 接線 |

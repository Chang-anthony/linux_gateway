# M0 學習講義：從零到 Pi 5 開機

> 狀態：v1（2026-12-09）。
> 這份是「為什麼」，[m0-buildroot.md](m0-buildroot.md) 是「做什麼」，[architecture.md](architecture.md) 是圖。三份對照著看。

## 怎麼用這份講義

- 一次一課。每課的格式固定：**觀念 → 你要打的指令 → 預期結果 → 常見坑 → 自我檢查**。
- 指令由你自己打，把輸出貼給 Claude 解讀。看不懂的輸出不要跳過，那通常就是要學的地方。
- 每條指令都附「意思」（每個部分在做什麼）和「為什麼要打」。只知道要打、不知道為什麼的指令，就先停下來問。
- 自我檢查的問題答得出來，才進下一課。答不出來就回頭看「觀念」或問。
- 長時間建置、燒錄 SD 卡、安裝套件，都是你自己決定什麼時候做。
- 每上完一課，課程筆記與觀念筆記記在 [notes/](../notes/README.md)，下表的「筆記」欄連過去。

| 課 | 主題 | 對應 m0-buildroot.md | 大約時間 | 筆記 |
|---|---|---|---|---|
| [L0](#l0嵌入式-linux-的全貌) | 嵌入式 Linux 的全貌 | — | 30 分鐘閱讀 | [L0 筆記](../notes/m0/l0-big-picture/README.md) |
| [L1](#l1host-環境與固定-buildroot-版本) | Host 環境與固定 Buildroot 版本 | 步驟 1–2 | 20 分鐘 | [L1 筆記](../notes/m0/l1-pin-buildroot/README.md) |
| [L2](#l2先建一次純上游映像) | 先建一次純上游映像 | 步驟 3 | 1 小時（多數在等） | [L2 筆記](../notes/m0/l2-upstream-build/README.md) |
| [L3](#l3燒錄與第一次開機) | 燒錄與第一次開機 | 步驟 3、8、9 | 45 分鐘 | [L3 筆記](../notes/m0/l3-flash-first-boot/README.md) |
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
- **tuple**：`aarch64-buildroot-linux-gnu` = 架構-供應商-作業系統-ABI，用來精確描述 target。我們的外部 toolchain 在 Buildroot 裡的工具名稱用較短的前綴 `aarch64-linux-`（例如 `aarch64-linux-gcc`），完整 tuple 則出現在 sysroot 的目錄名稱裡（2026-12-14 更正）

**3. 為什麼用 Buildroot？**

| 選項 | 優點 | 為什麼這個專案不選 |
|---|---|---|
| Raspberry Pi OS（Debian） | 最快能用，`apt install` 什麼都有 | 映像很大、內容不是你決定的、無法重現；學不到系統怎麼組起來 |
| Yocto | 業界大型產品常用，功能最完整 | 學習曲線陡，第一次建置要好幾個小時；對一個人的 side project 太重 |
| **Buildroot** | 一個 defconfig 檔決定整個系統；準備 toolchain，從原始碼建出 kernel、rootfs、SD 卡映像；可重現 | 沒有套件管理（`apt`），改東西要重建映像，這正是嵌入式產品的常態 |

Buildroot 的核心想法：**映像是建置的產物，不是在板子上一個一個裝出來的。** 板子上的狀態永遠可以從 git 裡的設定重新建出來。這也是 M5 OTA「整顆映像更新」能成立的前提。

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

> 課程筆記：[l2-upstream-build](../notes/m0/l2-upstream-build/README.md)

### 觀念

**1. 為什麼先建「沒改過」的版本。** 第一次開機失敗的原因可能有很多：電源、SD 卡、EEPROM 版本、線材、建置環境。如果一開始就加了自己的設定，失敗時分不清是誰的錯。先用上游 `raspberrypi5_defconfig` 建一次、開機成功，就把硬體與工具鏈這些變數全部排除。之後再壞，一定是你改的東西造成的。這是嵌入式除錯最重要的習慣：**先建立已知可用的基準線，再一次改一個變數。**

**2. defconfig 與 `.config`。** `make raspberrypi5_defconfig` 會把那個只記差異的小檔展開成完整的 `output/.config`。L4 會再深入。

**3. out-of-tree 建置（`O=`）。** 所有產物寫到 `O=` 指定的目錄，Buildroot 原始碼樹保持乾淨。不同設定可以用不同的 output 目錄並存，砍掉 output 目錄就等於全部重來。

**4. 平行建置。** Buildroot 會自動用多核心編譯「每一個 package 內部」（`BR2_JLEVEL`，預設 = 核心數 + 1）。但 package 之間預設是一個接一個做，**頂層不要加 `-j`**。

**5. 下載快取。** 設定 `BR2_DL_DIR` 讓下載的原始碼放在 output 之外，之後砍掉 output 重建就不用重新下載。

### 你要打的指令

這課分三段：**設定 → 建置 → 閱讀與檢查產物**。先看整體，再逐條解釋。

```mermaid
flowchart LR
    E["① export BR2_DL_DIR<br/>告訴 Buildroot 下載放哪"] --> D["② make … raspberrypi5_defconfig<br/>產生 output-upstream/.config"]
    D --> B["③ make（建置）<br/>下載 → 編譯 → 打包"]
    B --> I["output-upstream/images/<br/>sdcard.img"]
    B --> L["output-upstream.log<br/>完整建置紀錄"]
    E -.->|"原始碼存到"| DL["~/.cache/buildroot/dl/<br/>砍掉 output 也不會不見"]
    B -.->|"讀取／寫入"| DL
```

① 和 ② 只花幾秒，③ 才是那 20–40 分鐘。建置期間做「閱讀」那一段。

#### ① 設定下載快取的位置

```bash
export BR2_DL_DIR=$HOME/.cache/buildroot/dl
```

| 部分 | 意思 |
|---|---|
| `export` | 設定一個環境變數，並讓這個 shell 之後啟動的程式（例如 `make`）都看得到 |
| `BR2_DL_DIR` | Buildroot 會讀的環境變數：原始碼 tarball 要下載到哪裡 |
| `$HOME/.cache/buildroot/dl` | 放在家目錄的快取資料夾，不在 repo 裡，也不在 output 裡 |

**為什麼要打：** 不設的話，Buildroot 會把原始碼下載到 `buildroot/dl/`，那會弄髒 submodule；換一個 output 目錄時也要重新下載（kernel 原始碼就有兩百多 MB）。放到共用快取後，L4 建自己的映像、砍掉 output 重建，都可以直接重用這些下載。

**注意：** `export` 只對**目前這個終端機**有效。開新的終端機要再打一次，否則 Buildroot 又會回去用 `buildroot/dl/`。L4 會把這個路徑寫進我們的 defconfig，之後就不必每次 export。

#### ② 產生設定檔

```bash
make -C buildroot O=$PWD/output-upstream raspberrypi5_defconfig
```

| 部分 | 意思 |
|---|---|
| `make` | 執行 Makefile 裡的目標 |
| `-C buildroot` | 先切換到 `buildroot/` 目錄再執行，等於 `cd buildroot && make …`，但不會改變你目前所在的目錄 |
| `O=$PWD/output-upstream` | out-of-tree：所有產物寫到這個目錄。`$PWD` 是目前的絕對路徑，因為 `-C` 會切換目錄，所以這裡一定要用**絕對路徑**；寫相對路徑的話，output 會建在 `buildroot/` 裡面 |
| `raspberrypi5_defconfig` | 目標名稱。Buildroot 會去 `configs/` 找同名檔案，展開成完整設定 |

**為什麼要打：** Buildroot 建置前必須有一份完整的設定 `.config`。這條指令讀取上游的 `configs/raspberrypi5_defconfig`（只有約 30 行差異），加上幾千個選項的預設值，寫出 `output-upstream/.config`。它同時會在 `output-upstream/` 裡放一個小 `Makefile`，所以之後也可以用 `make -C output-upstream …` 操作。

**為什麼目錄叫 `output-upstream` 而不是 `output`：** 這是「純上游」的基準線，驗證完就刪掉。`output/` 留給 L4 之後我們自己的設定，兩者不混在一起。

**跑完可以確認：**

```bash
ls -a output-upstream/          # 應該有 .config 和 Makefile
grep -c '=' output-upstream/.config   # 有幾千行設定，和 defconfig 的 30 行對比
```

#### ③ 建置

```bash
time make -C buildroot O=$PWD/output-upstream 2>&1 | tee output-upstream.log
```

| 部分 | 意思 |
|---|---|
| `time` | 指令結束時印出花了多少時間（`real` 就是實際經過的時間） |
| `make -C buildroot O=$PWD/output-upstream` | 沒有指定目標，就是預設的 `all`：依 `.config` 建出整個系統 |
| `2>&1` | 把 stderr（錯誤訊息，2 號）也導到 stdout（1 號），這樣錯誤訊息也會被寫進 log |
| `\| tee output-upstream.log` | `tee` 會同時把輸出印在螢幕上**並且**寫進檔案，就像水管的 T 型接頭 |

**為什麼要打：** 這就是真正的建置：下載 Bootlin toolchain、下載並編譯 kernel 與每個 package、組出 rootfs、最後呼叫 genimage 產生 `sdcard.img`。

- **為什麼加 `time`**：記下首次建置時間，M0 完成時要寫進 PLAN.md，之後比較 ccache 和快取帶來的加速效果。**注意：`time` 的結果印在終端機上，不會進 log**，因為 `time` 是 shell 的關鍵字，它的輸出直接寫到 shell 的 stderr，不經過後面的 pipe。沒記到的話，可以看 `output-upstream/build/build-time.log`：Buildroot 把每個 package 每一步的開始、結束時間都記在這裡。
- **為什麼加 `2>&1 | tee`**：建置輸出有幾萬行，失敗時錯誤訊息通常在最後面。存成 log 之後，可以用 `tail -50 output-upstream.log` 或 `grep -n 'Error' output-upstream.log` 找問題，也方便貼給 Claude。
- **為什麼不加 `-j12`**：Buildroot 一次建一個 package，每個 package 內部會自動用多核心編譯（`BR2_JLEVEL`）。頂層加 `-j` 沒有幫助，還可能讓輸出交錯，難以閱讀。
- **`output-upstream.log` 不會被 commit**：`.gitignore` 已經排除了 `/output*.log`。

#### ④ 等待期間的閱讀

建置會佔住目前的終端機，**另開一個終端機**來讀這些檔案：

```bash
cd ~/work/linux/linux-gateway

# a. 上游 defconfig 的內容
grep -v '^#' buildroot/configs/raspberrypi5_defconfig | grep -v '^$'
```

`grep -v '^#'` 去掉以 `#` 開頭的註解行，`grep -v '^$'` 去掉空行，只留下真正的設定。**為什麼要讀：** 這約 30 行就是「Pi 5 跟預設值不一樣的地方」，L4 我們的 defconfig 會以它為基礎。請特別找：toolchain、kernel 從哪裡下載、`RPI_FIRMWARE_CONFIG_FILE`、`ROOTFS_EXT2_SIZE`，以及**沒有出現**的 init 設定（沒寫就是用預設值）。

```bash
# b. board 資料夾的結構
ls -l buildroot/board/ | grep raspberrypi
ls buildroot/board/raspberrypi/
```

第一條列出所有 Pi 相關的 board 目錄，`ls -l` 會顯示 `raspberrypi5 -> raspberrypi`，代表它是 **symlink**。**為什麼要讀：** 這樣你就知道所有 Pi 型號共用同一個資料夾，用 `config_5.txt`、`cmdline_5.txt` 這種檔名來區分型號。L5 我們要寫自己的版本時，會以這裡的檔案為範本。

```bash
# c. 開機設定與 kernel 參數
cat buildroot/board/raspberrypi/config_5.txt
cat buildroot/board/raspberrypi/cmdline_5.txt
```

**為什麼要讀：** 這兩個檔案分別是 [Pi 5 開機鏈](../notes/common/pi5-boot-chain.md) 第 ② 步讀的 `config.txt`，以及第 ④ 步交給 kernel 的 `cmdline.txt`。請找出：kernel 檔名（`kernel=`）、console 設在哪個 UART（`console=`）、rootfs 在哪個分割區（`root=`）。

```bash
# d. 映像是怎麼組出來的
cat buildroot/board/raspberrypi/post-image.sh
cat buildroot/board/raspberrypi/genimage.cfg.in
```

**為什麼要讀：** `post-image.sh` 是建置最後一步執行的腳本，它用 `genimage.cfg.in` 這個範本產生「分割區配方」，再呼叫 genimage 組出 `sdcard.img`（[architecture.md 圖 3 的 ⑥](architecture.md#3-buildroot-建置流水線)）。請看配方裡有幾個分割區、各是什麼檔案系統、放了哪些檔案。

```bash
# e. config.txt 和 cmdline.txt 是怎麼被選中的
grep -n 'CONFIG_FILE\|CMDLINE_FILE' buildroot/package/rpi-firmware/Config.in
```

`grep -n` 搜尋並顯示行號，`\|` 表示「或」。**為什麼要讀：** 這裡會看到 `rpi-firmware` package 提供兩個選項，可以指定要用哪個 `config.txt` 和 `cmdline.txt`。這決定了 L5 的做法：直接用這兩個選項指到我們自己的檔案，就**不需要**另外寫腳本去替換。

#### ⑤ 建完後檢查產物

```bash
tail -20 output-upstream.log
```

看 log 的最後 20 行。**為什麼：** 成功的建置最後會是 genimage 產生映像的訊息，以及 `time` 印出的時間；失敗的話，錯誤訊息也在這裡。

```bash
ls output-upstream/
ls -lh output-upstream/images/ output-upstream/images/rpi-firmware/
```

`ls -lh` 以人類好讀的單位（K、M、G）顯示大小。**為什麼：** 對照 [architecture.md 圖 3 的 output 目錄表](architecture.md#3-buildroot-建置流水線)，親眼確認每個目錄都在，以及 `sdcard.img`、`rootfs.ext4`、`Image`、`*.dtb` 各有多大。

```bash
cat output-upstream/images/rpi-firmware/config.txt
cat output-upstream/images/rpi-firmware/cmdline.txt
```

**為什麼：** 確認真正放進 boot 分割區的檔案，和 ④c 讀到的上游原始檔是同一份。這就是 `rpi-firmware` 選項生效的證據。

```bash
ls output-upstream/host/bin/ | grep -- '-gcc$'
file output-upstream/target/bin/busybox
```

第一條列出 toolchain 的交叉編譯器（`grep -- '-gcc$'` 找以 `-gcc` 結尾的檔名；`--` 告訴 grep 後面不是選項）。第二條用 `file` 讀取 ELF 標頭，看它是給哪個架構的。**為什麼：** 這是 [交叉編譯](../notes/common/cross-compilation.md) 的實際證據：編譯器叫 `aarch64-linux-gcc`（不是主機的 `gcc`），而 busybox 是 `ARM aarch64`，不是你主機的 `x86-64`。

```bash
du -sh output-upstream/*/
```

`du -sh` 顯示每個目錄的總大小。**為什麼：** 讓你對「建置要多少空間」有概念：`build/` 最大（原始碼和中間產物），`images/` 才是真正要燒的東西。

### 預期結果

- 最後一行沒有 `Error`，`output-upstream/images/sdcard.img` 存在。
- `file .../busybox` 顯示 `ELF 64-bit LSB ... ARM aarch64`，證明是交叉編譯出來的。
- 把 `config.txt` 裡的 `kernel=`、`cmdline.txt` 裡的 `console=` 和 `root=` 記下來，L3 會用到。
- 把 `time` 印出的 `real` 時間和 `sdcard.img` 的大小記下來，L2 課程筆記會記錄。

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

> 課程筆記：[notes/m0/l3-flash-first-boot](../notes/m0/l3-flash-first-boot/README.md)

### 觀念

**1. 燒錄是把整個磁碟映像寫進 SD 卡。** `dd` 不認檔案系統，它就是把 `sdcard.img` 的每個位元組依序寫到 `/dev/sdX`：MBR、boot 分割區、rootfs 分割區，原封不動。寫錯裝置就會把那顆磁碟整個蓋掉，無法還原。

你的主機有**三顆 NVMe 硬碟**，所以這件事不是理論。而且它們的名字**會變**：2026-12-14 系統碟（KINGSTON）叫 `nvme2n1`，2026-12-16 重開機後變成 `nvme1n1`。所以要靠**型號、容量、掛載點**認出哪顆是哪顆，不能背名字。每次燒錄都要：

1. 插卡前 `lsblk` 一次，插卡後再 `lsblk` 一次，**多出來的那個**才是 SD 卡。
2. 確認容量和 SD 卡相符、`RM`（removable）是 1、`TRAN`（傳輸介面）是 `usb`。
3. 寫的是整顆裝置（`/dev/sdX`），不是分割區（`/dev/sdX1`）。

裝置名稱為什麼是 `sdX`、什麼時候會變成 `mmcblk0`，見 [SD 卡裝置名稱](../notes/common/sd-card-device-names.md)。

**2. Debug Probe 與 serial console。** Debug Probe 的 **U 埠**（UART）用附的 3-pin JST-SH 線，接到 Pi 5 兩個 micro-HDMI 之間標著 `UART` 的接頭；Debug Probe 的 USB 接到主機後，主機上出現 `/dev/ttyACM0`。`picocom` 是終端機程式，把你的鍵盤輸入送到 UART、把 UART 收到的字印出來。115200 8N1 = 每秒 115200 bit、8 個資料位元、無同位元、1 個停止位元，兩端必須一致。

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

這課分四段：**準備主機 → 燒錄 → 開機看 log → 在板子上檢查**。

```mermaid
flowchart TB
    subgraph host["主機（你的 PC）"]
        P["① 加入 dialout 群組<br/>（一次就好）"] --> F["② lsblk 插卡前後<br/>找出 SD 卡"]
        F --> U["③ 卸載自動掛上的分割區"]
        U --> W["④ dd 寫入<br/>⑤ cmp 驗證<br/>⑥ power-off 退卡"]
        C["⑦ picocom 開 console<br/>（同時存 log）"]
    end
    subgraph pi["Pi 5"]
        B["⑧ 插卡、接網路線<br/>最後接電源"] --> L["⑨ root 登入、檢查"]
        L --> O["⑩ poweroff 再拔電"]
    end
    W -->|"SD 卡"| B
    C <-->|"Debug Probe<br/>ttyACM0 ⇄ ttyAMA10"| L
```

① 只做一次；②–⑥ 以後每次燒錄都一樣（L6 會再做）；⑦ 要在 ⑧ 接電源**之前**開好。

#### ① 讓你的帳號能開 `/dev/ttyACM0`（一次就好）

```bash
groups
```

| 部分 | 意思 |
|---|---|
| `groups` | 列出你目前這個登入階段（session）所屬的群組 |

**為什麼要打：** serial 裝置（`/dev/ttyACM0`、`/dev/ttyUSB0`）的擁有者是 `root`、群組是 `dialout`、權限 `crw-rw----`：只有 root 和 dialout 群組的人能讀寫。這條規則來自主機的 udev（`/lib/udev/rules.d/50-udev-default.rules` 第 45 行 `KERNEL=="tty[A-Z]*[0-9]…", GROUP="dialout"`）。

**你的主機現況（2026-12-14 Claude 查過）：** `groups` 輸出是 `anthony adm cdrom sudo dip plugdev users lpadmin lxd kvm`，**沒有 `dialout`**。所以現在開 picocom 會 `Permission denied`。要加入：

```bash
sudo usermod -aG dialout $USER
```

| 部分 | 意思 |
|---|---|
| `sudo` | 用 root 權限執行（改使用者帳號要 root） |
| `usermod` | 修改使用者帳號設定 |
| `-a` | append：**加入**，保留原本的群組。少了 `-a`，`-G` 會把你的補充群組整個換掉，你會失去 `sudo` 群組 |
| `-G dialout` | 要加入的補充群組 |
| `$USER` | 你的帳號名稱（shell 自動帶入 `anthony`） |

**注意：** 這是改主機設定，要不要做由你決定。改完**不會立刻生效**：群組是在登入時決定的，要登出再登入（或重開機）。登入後再打一次 `groups`，看到 `dialout` 才算好。只想在這個終端機先用，可以打 `newgrp dialout`，它會開一個帶有新群組的 shell。

**不建議的替代方案：** `sudo picocom …` 也能開，但這樣整個終端機程式都用 root 執行，而且每次都要打 sudo。

#### ② 找出 SD 卡是哪個裝置

```bash
lsblk -d -e7 -o NAME,SIZE,RM,TRAN,MODEL    # 插卡前
# 插入讀卡機與 SD 卡，等 2–3 秒
lsblk -d -e7 -o NAME,SIZE,RM,TRAN,MODEL    # 插卡後
lsblk -o NAME,SIZE,FSTYPE,LABEL,MOUNTPOINTS /dev/sdX   # 把 sdX 換成多出來的那個
```

| 部分 | 意思 |
|---|---|
| `lsblk` | list block devices：列出所有區塊裝置（硬碟、SD 卡、分割區） |
| `-d` | 只列整顆裝置，不列分割區，畫面比較乾淨 |
| `-e7` | exclude 主裝置號 7，也就是 `loop` 裝置。你的主機有 15 個 snap 用的 loop，不排除會蓋掉重點 |
| `-o NAME,SIZE,RM,TRAN,MODEL` | 只顯示這幾欄：名稱、容量、是否可移除、傳輸介面、型號 |
| 第三行 `FSTYPE,LABEL,MOUNTPOINTS` | 看那張卡上現有的分割區：檔案系統類型、標籤、有沒有被掛載 |

**為什麼要打兩次：** 只看一次，你得靠「看起來像」判斷；前後比對，**有變化的那一行**就是 SD 卡，不用猜。你 2026-12-16 實際的結果（讀卡機先插著、卡片後插）：

```text
# 插卡前
NAME      SIZE RM TRAN MODEL
sda         0B  1 usb  DDR225A Reader             ← 讀卡機在，但沒有卡：容量 0B
nvme1n1 953.9G  0 nvme KINGSTON SKC3000S1024G     ← 系統碟（/ 和 /boot/efi 在這）
nvme2n1 931.5G  0 nvme WDC WDS100T2B0C-00PXH0
nvme0n1 931.5G  0 nvme CT1000P510SSD8

# 插卡後
sda     238.3G  1 usb  DDR225A Reader             ← 只有這行變了：256 GB 的卡
```

USB 讀卡機即使沒插卡，也會先佔一個 `sdX`，容量顯示 `0B`；插卡後容量才出現。如果讀卡機和卡一起插，就會是「多出一行」。容量會比卡片標示小一點（256 GB 的卡顯示 238.3G），因為卡片廠商用 10 進位（1 GB = 10⁹ bytes），lsblk 用 2 進位（1 GiB = 2³⁰ bytes）。`RM` 是 1、`TRAN` 是 `usb`。三顆 nvme 的名字都不能當成燒錄目標，而且如上面所說，它們的編號會在重開機後互換。如果讀卡機是筆電內建的，會是 `mmcblk0`、`TRAN` 空白，後面指令的 `/dev/sdX` 都換成 `/dev/mmcblk0`。

**之後的指令都用變數，避免打錯字：**

```bash
SD=/dev/sdX            # 換成你確認過的名字，例如 SD=/dev/sda
lsblk -o NAME,SIZE,RM,TRAN,MODEL $SD    # 再看一次，確定是卡
```

`SD=…` 設一個 shell 變數，後面寫 `$SD` 時 shell 會換成它的值。只要確認一次，後面的 `dd`、`cmp` 都不必再手打裝置名稱。變數只在這個終端機有效。

#### ③ 卸載被自動掛上的分割區

```bash
lsblk -o NAME,MOUNTPOINTS $SD
udisksctl unmount -b ${SD}1     # 有幾個掛載的分割區就做幾次（${SD}2 …）
```

| 部分 | 意思 |
|---|---|
| `udisksctl unmount` | 請桌面的磁碟服務 udisks 卸載。不需要 sudo，因為它是你插的卡 |
| `-b ${SD}1` | 要卸載的區塊裝置，例如 `/dev/sda1`。`${SD}1` 的大括號把變數名稱和後面的 `1` 隔開 |

**為什麼要打：** Ubuntu 插卡時會自動把卡上的分割區掛到 `/media/anthony/…`。如果 `dd` 寫入時分割區還掛著，桌面系統可能同時寫入舊的檔案系統，和 `dd` 寫的內容互相覆蓋，結果是一張壞掉的卡。`MOUNTPOINTS` 那欄全部空白才往下。

#### ④ 寫入映像

```bash
sudo dd if=output-upstream/images/sdcard.img of=$SD bs=4M conv=fsync status=progress
```

| 部分 | 意思 |
|---|---|
| `sudo` | `/dev/sdX` 的權限是 `root:disk 0660`，一般使用者不能直接寫整顆磁碟 |
| `dd` | 逐區塊複製資料的工具，不管內容是什麼 |
| `if=…sdcard.img` | input file：讀這個檔案 |
| `of=$SD` | output file：寫到這個裝置。**這是整行唯一危險的地方**，寫錯就蓋掉那顆硬碟 |
| `bs=4M` | 一次讀寫 4 MiB。預設是 512 bytes，一次太小會非常慢 |
| `conv=fsync` | 寫完後呼叫 `fsync`，等資料真的寫進卡片才結束。不加的話，`dd` 可能在資料還在記憶體的 page cache 裡就回報完成 |
| `status=progress` | 寫入過程中顯示進度 |

**為什麼要打：** 這就是燒錄。`sdcard.img` 是 159384064 bytes（152 MiB），剛好 38 個 4 MiB 區塊，所以結尾應該看到 `38+0 records in`、`38+0 records out`。卡片其餘的空間不會被動到，也用不到（L5 之後可以讓 rootfs 自動長大，現在不用）。

#### ⑤ 驗證寫進去的內容

```bash
sudo blockdev --flushbufs $SD
sudo cmp -n $(stat -c %s output-upstream/images/sdcard.img) output-upstream/images/sdcard.img $SD && echo 一致
```

| 部分 | 意思 |
|---|---|
| `blockdev --flushbufs` | 清掉 kernel 為這個裝置保留的讀取快取。不清的話，`cmp` 可能讀到記憶體裡剛寫的那份，而不是卡片上的內容 |
| `stat -c %s …` | 印出檔案大小（bytes）；`%s` 是 size |
| `$( … )` | 命令替換：先執行括號裡的指令，把輸出放進這個位置 |
| `cmp -n <大小> A B` | 逐 byte 比對 A 和 B 的前 `<大小>` 個 bytes。卡片比映像大，只比映像那一段 |
| `&& echo 一致` | `cmp` 的 exit status 是 0（相同）才印。不同會印出第一個不同的位置，exit 1 |

**為什麼要打：** `dd` 結束只代表「寫了」，不代表「卡片上的內容正確」。假卡、壞卡、讀卡機接觸不良都可能寫進錯的資料，這時開機會出現很難懂的錯誤。先在主機上比對，開不了機時就能先排除「卡片沒寫好」。`&&` 的原理見 [Exit status](../notes/common/exit-status.md)。

#### ⑥ 安全退卡

```bash
udisksctl power-off -b $SD
```

`power-off` 會先把所有快取寫回、再切斷那個 USB 裝置的電源，之後才能拔。燒錄後 Ubuntu 可能又自動掛上新的 `bootfs`、`rootfs` 分割區，`power-off` 也會處理。

#### ⑦ 開 console（在接 Pi 5 電源之前）

先把 Debug Probe 的 USB 接到主機，確認裝置出現：

```bash
ls -l /dev/ttyACM0 /dev/serial/by-id/
```

| 部分 | 意思 |
|---|---|
| `/dev/ttyACM0` | Debug Probe 的 UART 通道。ACM 是 USB 的「通訊裝置類別」，Linux 用通用驅動 `cdc_acm`，不必裝驅動 |
| `/dev/serial/by-id/` | udev 依「廠商＋型號＋序號」建立的固定名稱。插好幾個 USB serial 裝置時，`ttyACM0`、`ttyACM1` 的順序可能變，這個名字不會 |

```bash
picocom -b 115200 -g l3-boot.log /dev/ttyACM0
```

| 部分 | 意思 |
|---|---|
| `picocom` | serial 終端機程式 |
| `-b 115200` | baud rate，必須和 `cmdline.txt` 的 `console=ttyAMA10,115200` 一致。8N1、不使用流量控制是 picocom 的預設，不必另外寫 |
| `-g l3-boot.log` | 把收到的所有內容同時存進這個檔案，事後可以整份貼給 Claude |
| `/dev/ttyACM0` | 要打開的 serial 裝置 |

離開 picocom：按 `Ctrl-A`，再按 `Ctrl-X`。

**為什麼要在接電源之前開：** bootloader 的 log 在通電後一兩秒內就印完了，serial 不會幫你暫存。晚開就看不到最前面那段，而那段正是判斷「卡在 bootloader 還是 kernel」的依據。

**log 只留在本機，不進 git：** `.gitignore` 排除所有 `*.log`，放在哪個資料夾都一樣。log 裡有板子序號和 MAC 位址；需要保留的段落，遮掉這些資料後再貼進課程筆記。

#### ⑧ 開機

1. SD 卡插進 Pi 5 的卡槽（金屬接點朝上，朝板子方向）。
2. 接網路線（這次不一定用得到，但上游設定會跑 DHCP，可以順便看）。
3. **最後**接 27 W 電源。

接上電源後 picocom 應該開始出現文字。先不要打字，讓它跑到 `buildroot login:`。

#### ⑨ 在 Pi 5 上檢查

用 `root` 登入（上游映像沒有密碼）。下面的指令都在 **Pi 5 上**執行：

| 指令 | 意思 | 為什麼要打 |
|---|---|---|
| `uname -a` | 印出 kernel 名稱、版本、架構 | 確認跑的是我們建的 kernel，架構是 `aarch64` |
| `cat /proc/cmdline` | kernel 實際收到的 command line | 和 SD 卡上的 `cmdline.txt` 比較（自我檢查 4） |
| `cat /proc/consoles` | kernel 目前把 console 輸出送到哪些裝置 | 驗證「最後一個 `console=` 是 `/dev/console`」（見 [tty 與 console](../notes/common/tty-and-console.md)） |
| `cat /etc/os-release` | 這個系統是什麼發行版、版本 | 確認是 Buildroot 2026.02.3 |
| `ps \| head` | 列出前幾個程序；這是 BusyBox 的 ps | 看 PID 1 是誰：應該是 `init`（BusyBox） |
| `mount \| grep -E ' / \|devtmpfs'` | 列出掛載點，只留根目錄和 devtmpfs 那兩行 | 看 `/` 是 `rw` 還是 `ro`（inittab 第 2 行的效果）、`/dev` 是不是 devtmpfs |
| `ls -l /dev/fd /dev/stdin` | 看這兩個 symlink 是否存在 | 是 inittab 第 7–8 行建立的（見 [Init 系統](../notes/common/init-system.md)） |
| `ls /dev/ttyAMA*` | 列出 PL011 UART 裝置 | 應該看到 `ttyAMA10`（console）；`ttyAMA0`（GPIO14/15，M1 給 STM32）在這個映像裡不一定出現 |
| `exit` | 登出 | 會再出現新的 `login:`，這是 inittab 的 `respawn` 效果 |

#### ⑩ 關機

```bash
poweroff
```

在 Pi 5 上執行。等 picocom 出現 `reboot: Power down`，綠燈停止閃爍後再拔電源。

**為什麼不能直接拔電：** rootfs 掛成可寫（`rw`），kernel 會把寫入先放在記憶體裡。直接拔電可能讓 ext4 留下沒寫完的資料，下次開機要檢查修復。`poweroff` 會走 inittab 的 `shutdown` 那三行：停止服務、`umount -a -r` 把檔案系統改成唯讀，然後才斷電。

### 預期結果

- `dd` 印出 `38+0 records out`；`cmp` 印出 `一致`。
- picocom 看到完整的開機 log 與 `buildroot login:`，`root` 不用密碼就能登入。
- `uname -a` 顯示 `aarch64`，`ps` 顯示 PID 1 是 `init`。
- `l3-boot.log` 存有從 bootloader 開始的完整 log。

### 常見坑

| 現象 | 可能原因 |
|---|---|
| `picocom: cannot open /dev/ttyACM0: Permission denied` | 不在 `dialout` 群組，或加了但還沒重新登入（`groups` 看不到 dialout） |
| `No such file or directory` 開不了 ttyACM0 | Debug Probe 的 USB 沒接好；用 `sudo dmesg \| tail` 看插上時 kernel 認到什麼。如果出現的是 `ttyUSB0`，接的是 CH340／FTDI 之類的 USB 轉 TTL 轉接板，不是 Debug Probe |
| picocom 完全沒字 | 接在 Debug Probe 的 D 埠而不是 U 埠；Pi 端接頭沒插緊；`console=` 不是 ttyAMA10 |
| 只有亂碼 | 鮑率不是 115200 |
| 有 bootloader log，kernel 後就沒字 | `cmdline.txt` 的 console 設到別的地方（例如只有 HDMI 的 `tty1`）；接 HDMI 看看 |
| 紅燈亮、綠燈不閃，沒有任何 log | SD 卡沒寫好或沒插好（先看 ⑤ 的 cmp 結果）；EEPROM bootloader 太舊（見 m0-buildroot.md 風險表） |
| 開機到一半重開 | 電源不足，換官方 27 W 電源 |
| `dd: failed to open '/dev/sdX': No medium found` | 讀卡機在，但卡沒插好 |
| `cmp` 回報 `differ` | 卡片或讀卡機有問題，換一張卡重燒 |
| `udisksctl power-off`：`The drive in use: Device /dev/sdX2 is mounted` | ③ 沒有把**每個**分割區都卸載。先 `udisksctl unmount -b /dev/sdX2`，再 power-off；燒錄後 `lsblk` 顯示的仍是舊分割表，拔插一次才會更新 |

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

注意 root 在 UART console 上仍是無密碼登入，這是開發期的取捨，之後系統強化時再收緊。

**5. 版本資訊。** Buildroot 會自己產生 `/etc/os-release`（含 Buildroot 版本 `VERSION_ID`）。我們在 `post-build.sh` 加上 `IMAGE_VERSION=<git describe>`，之後 M5 的整機 OTA 才知道「板子上跑的是哪一次建置」。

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

文件是給未來的自己的。M0 結束時寫下的東西，M5 要改成 A/B 分割區時都會回來看。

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

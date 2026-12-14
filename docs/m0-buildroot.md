# M0：Buildroot 建置環境與 Pi 5 開機

> 狀態：計畫 v1（2026-12-09）。尚未執行任何建置。
> 上層計畫見 [PLAN.md](../PLAN.md) 的 M0。教學講義（每一步的觀念）見 [m0-guide.md](m0-guide.md)，架構圖見 [architecture.md](architecture.md)。

## 1. 目標與範圍

一條指令從乾淨的 clone 建出 Raspberry Pi 5 可開機的 SD 卡映像；Pi 5 開機後可從 debug UART console 與 SSH 登入。

**做：** Buildroot 版本固定、`br2-external` 骨架、自訂 defconfig、建置腳本、燒錄與開機驗證、`docs/hardware.md`。

**不做（留給後續）：** kernel module 與 DT overlay（M2）、STM32 OTA（M3）、A/B 分割區與 U-Boot（M5，Yocto）、唯讀 rootfs 與 CI（延伸項目）。

## 2. 關鍵決定

| 項目 | 決定 | 理由 |
|---|---|---|
| Buildroot 版本 | 固定在 **2026.02.x**（目前最新的 .02 系列，Buildroot 慣例的長期維護版），以 git submodule 放在 `buildroot/` | 版本可重現；之後升級只要改 submodule commit |
| 基礎 defconfig | `raspberrypi5_defconfig`（AArch64；kernel 以 Raspberry Pi 的 `bcm2712_defconfig` 為基礎，再用 `linux-4k-page-size.fragment` 改成 4K page。2026-12-12 更正：原本誤寫為 16K） | 上游已維護好 firmware、kernel、`genimage` 設定 |
| 建置方式 | out-of-tree：`make -C buildroot O=$PWD/output BR2_EXTERNAL=$PWD/br2-external linux_gateway_defconfig` | 原始碼樹保持乾淨，`output/` 可隨時砍掉重建 |
| 開機流程 | Pi 5 原生 firmware（EEPROM bootloader → `config.txt` → kernel），**M0 不用 U-Boot** | 最少變數；M5 做 A/B 時再決定 tryboot 或 U-Boot |
| Toolchain | **Bootlin 外部 toolchain**（aarch64、glibc、stable），沿用上游 `raspberrypi5_defconfig` 的設定（2026-12-12 確認） | 預先建好，省下自己建 gcc 的時間；上游已在 Pi 5 測過；Buildroot 會把 toolchain 自帶的 glibc 複製進 rootfs，libc 一樣一致 |
| Init 系統 | **systemd**（2026-12-09 確認） | M3 `ota-tool` 等服務自動重啟、M5 RAUC/SWUpdate 整合都較順。改 init 需整個重建，所以 M0 就定案 |
| Console | Pi 5 的 **3-pin debug UART 接頭**（`ttyAMA10`，115200 8N1），接 **Raspberry Pi Debug Probe**（2026-12-09 確認），host 端 `/dev/ttyACM0` | GPIO14/15（`ttyAMA0`）保留給 M1 的 STM32 連線，兩者不衝突 |
| 網路與 SSH | 有線乙太網路 DHCP；OpenSSH（或 Dropbear），只允許金鑰登入 | Wi-Fi 先不做，減少韌體與設定變數 |
| 下載與快取 | `BR2_DL_DIR=~/.cache/buildroot/dl`、`BR2_CCACHE_DIR=~/.cache/buildroot/ccache` | 砍掉 `output/` 重建時不必重新下載與全編 |

## 3. 目錄與檔案

M0 完成後新增的檔案：

```
.
├── .gitignore                         output/ 等建置產物
├── .gitmodules                        buildroot submodule（固定 2026.02.x tag）
├── buildroot/                         submodule，不改動上游
├── Makefile                           頂層包裝：make / make menuconfig / make savedefconfig / make clean
├── br2-external/
│   ├── external.desc                  name: LINUX_GATEWAY
│   ├── Config.in                      之後放自訂 package（M2 起）
│   ├── external.mk                    include $(sort $(wildcard $(BR2_EXTERNAL_LINUX_GATEWAY_PATH)/package/*/*.mk))
│   ├── configs/
│   │   └── linux_gateway_defconfig    以 raspberrypi5_defconfig 為基礎
│   └── board/raspberrypi5/
│       ├── config.txt                 自訂 firmware 設定（開 debug UART）
│       ├── cmdline.txt                console=ttyAMA10,115200 …
│       ├── post-build.sh              寫入 hostname、ssh 公鑰等
│       ├── post-image.sh              呼叫 genimage（沿用上游腳本並換成自己的 config.txt）
│       ├── genimage.cfg               分割區配置（M0 先沿用上游：boot vfat + rootfs ext4）
│       └── rootfs-overlay/
│           └── etc/ssh/sshd_config.d/10-gateway.conf
└── docs/
    ├── m0-buildroot.md                本文件
    └── hardware.md                    接線、腳位、console 接頭
```

開發用的 SSH 公鑰**不進 git**：`post-build.sh` 從環境變數 `GATEWAY_SSH_PUBKEY`（預設 `~/.ssh/id_ed25519.pub`）讀取並放進 `/root/.ssh/authorized_keys`。

## 4. 執行步驟

每一步都有可驗證的結果，做完再進下一步。

### 步驟 1：Host 環境準備

- Host：Ubuntu 24.04（12 核、60 GB RAM、磁碟剩 800 GB 以上，完全足夠；首次建置約需 15–25 GB）。
- 已確認存在（2026-12-09）：`make gcc g++ git rsync bc cpio unzip file perl python3 wget patch`、`libncurses-dev`（menuconfig 用）、`picocom`。
- 可選：`bmap-tools`（燒錄加速），目前未安裝，要裝前會先問你。
- **驗證：** `make -C buildroot help` 能執行，`menuconfig` 能打開。

### 步驟 2：固定 Buildroot 版本

```bash
git submodule add https://gitlab.com/buildroot.org/buildroot.git buildroot
git -C buildroot checkout 2026.02.<最新小版號>
git add buildroot .gitmodules
```

- 小版號在執行當下查 [buildroot.org](https://buildroot.org/download.html) 取最新的 2026.02.x。
- 先確認 `buildroot/configs/raspberrypi5_defconfig` 與 `buildroot/board/raspberrypi5/` 存在，並記下它的內容作為對照基準。
- **驗證：** `git submodule status` 顯示固定的 tag。

### 步驟 3：先建一次「純上游」映像（基準線）

不加任何自訂，先證明工具鏈、硬體、SD 卡都沒問題：

```bash
export BR2_DL_DIR=$HOME/.cache/buildroot/dl
make -C buildroot O=$PWD/output-upstream raspberrypi5_defconfig
make -C buildroot O=$PWD/output-upstream
```

- 頂層不加 `-j`：Buildroot 預設逐一建 package，每個 package 內部已自動用多核心（`BR2_JLEVEL`）。

- 首次建置約 20–40 分鐘（12 核；不必建 gcc，主要時間花在 kernel）。
- 燒錄後開機，只要看到 HDMI 或 UART 有 login prompt 即可。
- **驗證：** 能以 `root` 登入。這一步失敗就是硬體、電源或 SD 卡問題，與自訂內容無關。
- 驗證完就刪 `output-upstream/`。

### 步驟 4：建立 br2-external 骨架

- `external.desc`、`Config.in`（先空的，留註解）、`external.mk`。
- **驗證：** `make -C buildroot BR2_EXTERNAL=$PWD/br2-external list-defconfigs` 會列出 External configs 區段。

### 步驟 5：建立自訂 defconfig

從上游 defconfig 複製後修改，重點設定：

```
# 以 raspberrypi5_defconfig 為基礎，以下為新增或修改
BR2_DL_DIR="$(HOME)/.cache/buildroot/dl"
BR2_CCACHE=y
BR2_CCACHE_DIR="$(HOME)/.cache/buildroot/ccache"

BR2_TARGET_GENERIC_HOSTNAME="gateway"
BR2_TARGET_GENERIC_ISSUE="linux-gateway"
BR2_TARGET_GENERIC_ROOT_PASSWD=""             # 只用金鑰；UART console 仍可 root 登入
BR2_INIT_SYSTEMD=y
BR2_SYSTEM_DHCP="eth0"                         # systemd 下改用 systemd-networkd 設定，見 overlay

BR2_TARGET_GENERIC_GETTY_PORT="ttyAMA10"

BR2_PACKAGE_OPENSSH=y

BR2_ROOTFS_OVERLAY="$(BR2_EXTERNAL_LINUX_GATEWAY_PATH)/board/raspberrypi5/rootfs-overlay"
BR2_ROOTFS_POST_BUILD_SCRIPT="$(BR2_EXTERNAL_LINUX_GATEWAY_PATH)/board/raspberrypi5/post-build.sh"
BR2_ROOTFS_POST_IMAGE_SCRIPT="$(BR2_EXTERNAL_LINUX_GATEWAY_PATH)/board/raspberrypi5/post-image.sh"

BR2_TARGET_ROOTFS_EXT2_SIZE="256M"             # 預留之後放 driver、ota-tool 等自己程式的空間
```

- 實際值在執行當下對照 2026.02.x 的 `raspberrypi5_defconfig` 調整（例如 kernel 與 firmware 的 tarball 版本沿用上游）。
- 存檔一律用 `make savedefconfig`，不手改 `.config`。
- **驗證：** `make linux_gateway_defconfig && make savedefconfig` 後 `git diff` 只有預期的差異。

### 步驟 6：Board 檔案（firmware 設定、console、SSH）

- `config.txt`：沿用上游，加上 `enable_uart=1`；**不**開 `dtoverlay=uart0`（那是 M2 的事）。
- `cmdline.txt`：`console=ttyAMA10,115200 root=/dev/mmcblk0p2 rootwait`。
- `config.txt`、`cmdline.txt` 的放置方式：先查 `package/rpi-firmware/Config.in` 是否有指定自訂檔案的選項，有就用選項；沒有才在 `post-image.sh`（以上游 `board/raspberrypi/post-image.sh` 為基礎）替換後呼叫 `genimage`。
- `post-build.sh`：放入 SSH 公鑰、在 `/etc/os-release` 加上 `IMAGE_VERSION=$(git describe --always --dirty)`（`VERSION_ID` 已由 Buildroot 填入 Buildroot 版本，不覆蓋），方便之後 OTA 辨識版本。
- **驗證：** `output/images/sdcard.img` 產生，`boot.vfat` 內的 `config.txt` 是我們的版本。

### 步驟 7：頂層 Makefile 包裝

```make
BR := $(CURDIR)/buildroot
O  := $(CURDIR)/output
BRMAKE = $(MAKE) -C $(BR) O=$(O) BR2_EXTERNAL=$(CURDIR)/br2-external

all: $(O)/.config
	$(BRMAKE)
$(O)/.config:
	git submodule update --init
	$(BRMAKE) linux_gateway_defconfig
menuconfig linux-menuconfig savedefconfig clean:
	$(BRMAKE) $@
distclean:
	rm -rf $(O)
.PHONY: all menuconfig linux-menuconfig savedefconfig clean distclean
```

- **驗證：** 在全新 clone 下 `make` 一條指令產出 `output/images/sdcard.img`。

### 步驟 8：燒錄

```bash
lsblk                                   # 先確認 SD 卡裝置名稱，避免寫錯磁碟
sudo dd if=output/images/sdcard.img of=/dev/sdX bs=4M conv=fsync status=progress
```

- 燒錄會覆寫整張卡：**每次都要先用 `lsblk` 確認目標**。之後可改用 `bmaptool` 加速。
- 使用 microSD USB 讀卡機（2026-12-12 到手）：卡片在主機上是 `/dev/sdX`（`lsblk -o NAME,SIZE,RM,TRAN` 的 `TRAN` 為 `usb`），不是 `/dev/mmcblk0`。原因見 [notes/common/sd-card-device-names.md](../notes/common/sd-card-device-names.md)。
- 選配：寫一個 `scripts/flash.sh`，只接受可移除裝置（檢查 `/sys/block/*/removable`），避免誤寫系統磁碟。

### 步驟 9：開機驗證

接線（細節寫入 `docs/hardware.md`）：

- 電源：官方 27 W USB-C 電源（電源不足是 Pi 5 不開機的常見原因）。
- Console：Pi 5 的 3-pin debug UART（JST-SH）接頭 → Raspberry Pi Debug Probe 或 3.3 V USB-UART；host 端 `picocom -b 115200 /dev/ttyACM0`（或 `ttyUSB0`）。
- 網路：網路線接到有 DHCP 的區網。

驗證清單：

| 檢查 | 指令或方法 | 預期 |
|---|---|---|
| 開機訊息 | UART console | 看到 kernel log 與 `gateway login:` |
| Kernel | `uname -a` | aarch64，版本與 defconfig 一致 |
| 版本資訊 | `cat /etc/os-release` | 有 git describe 的版本 |
| Init | `systemctl is-system-running` | `running`（或只有可解釋的 `degraded`） |
| 網路 | `ip addr show eth0` | 取得 DHCP 位址 |
| SSH | `ssh root@<ip>`（金鑰） | 可登入；密碼登入被拒 |
| 開機時間 | `systemd-analyze` | 記錄基準值，之後優化時比較 |
| 重開機 | `reboot` 連續 3 次 | 每次都正常回到 login |

### 步驟 10：文件與收尾

- `docs/hardware.md`：Pi 5 腳位表（debug UART、GPIO14/15 保留給 STM32、3.3 V／GND）、接線照片、電源規格。
- `README.md` 的「建置」章節補上：需要的 host 套件、`git clone --recursive`、`make`、燒錄、登入。
- 在 PLAN.md 勾選 M0，記下首次建置時間與映像大小。

## 5. 完成標準（Definition of Done）

- [ ] 在全新 clone 上執行 `git clone --recursive … && make`，不需任何手動步驟就產出 `output/images/sdcard.img`。
- [ ] Buildroot 版本由 submodule 固定，`linux_gateway_defconfig` 由 `savedefconfig` 產生並已 commit。
- [ ] Pi 5 開機後，debug UART console 可登入。
- [ ] SSH 以金鑰登入成功，密碼登入被拒。
- [ ] 連續重開機 3 次皆正常。
- [ ] GPIO14/15 未被 console 佔用（為 M1/M2 保留）。
- [ ] `docs/hardware.md` 與 README 建置步驟已完成。

## 6. 風險與對策

| 風險 | 對策 |
|---|---|
| 沒有 debug UART 線 | 先用 HDMI + USB 鍵盤驗證；或暫時把 console 設在 GPIO14/15，M1 前改回 |
| Pi 5 EEPROM bootloader 太舊，無法開新 kernel | 先用 Raspberry Pi Imager 寫一張「Bootloader update」卡更新 EEPROM |
| 首次建置下載失敗或很慢 | `make source` 先把所有原始碼抓到 `BR2_DL_DIR`，之後可離線建置 |
| 上游 defconfig 在 2026.02.x 有變動 | 步驟 2 先記錄上游內容，自訂 defconfig 只放差異 |
| 誤寫 host 磁碟 | 燒錄前 `lsblk`；`scripts/flash.sh` 只接受 removable 裝置 |
| 改 init 系統或 toolchain 需整個重建 | 步驟 5 前就確定 systemd 或 BusyBox |

## 7. 需要你決定或準備的事

1. ~~Init 系統~~：已確認 systemd。
2. ~~Console 線材~~：已確認 Raspberry Pi Debug Probe。
3. **SSH 公鑰**：預設用 `~/.ssh/id_ed25519.pub`。
4. 指令由你自己執行（見 [m0-guide.md](m0-guide.md)）；裝 host 套件、建置、燒錄都由你決定時機。

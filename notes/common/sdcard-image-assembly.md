# `sdcard.img` 是怎麼組出來的：rpi-firmware 選項 → post-image.sh → genimage

> 來源：[M0 L2](../m0/l2-upstream-build/README.md) 閱讀 ④d、④e 與自我檢查第 3 題。2026-12-14。

## 重點

- `sdcard.img` 由 **genimage** 組出來，呼叫它的是建置最後一步的 **`post-image.sh`**。
- genimage 的設定檔是 **`output-upstream/images/genimage.cfg`**，它是 `post-image.sh` 拿範本 `genimage.cfg.in` 產生的：把 `#BOOT_FILES#` 換成實際要放進 boot 分割區的檔案清單。
- boot 分割區裡的 `config.txt`、`cmdline.txt` 是 **`rpi-firmware` package** 依兩個選項（`BR2_PACKAGE_RPI_FIRMWARE_CONFIG_FILE`、`..._CMDLINE_FILE`）複製到 `images/rpi-firmware/` 的。
- 所以想換成自己的 `config.txt`、`cmdline.txt`，**只要改這兩個選項**，不需要寫腳本（L5 就這樣做）。
- 兩個分割區：p1 `boot.vfat`（FAT32，32 MB，bootable）放 firmware 會讀的檔案；p2 `rootfs.ext4`（ext4，120 MB）放整個 rootfs。

## 為什麼

```mermaid
flowchart TB
    subgraph CFG["defconfig 選項"]
        O1["BR2_PACKAGE_RPI_FIRMWARE_CONFIG_FILE<br/>= board/raspberrypi5/config_5.txt"]
        O2["BR2_PACKAGE_RPI_FIRMWARE_CMDLINE_FILE<br/>= board/raspberrypi5/cmdline_5.txt"]
    end
    subgraph IMG["output-upstream/images/"]
        RF["rpi-firmware/config.txt<br/>rpi-firmware/cmdline.txt"]
        K["Image<br/>（kernel 套件產生）"]
        DTB["*.dtb<br/>（kernel 套件產生）"]
        R["rootfs.ext4<br/>（Buildroot 打包 target/）"]
        GC["genimage.cfg"]
        BV["boot.vfat"]
        SD["sdcard.img"]
    end
    O1 -->|"rpi-firmware 的 install 步驟複製"| RF
    O2 --> RF
    T["board/raspberrypi/genimage.cfg.in<br/>（範本，有 #BOOT_FILES#）"] -->|"post-image.sh 填入檔案清單"| GC
    RF -.->|"列入清單"| GC
    K -.-> GC
    DTB -.-> GC
    GC -->|"genimage"| BV
    RF --> BV
    K --> BV
    DTB --> BV
    BV -->|"genimage：p1"| SD
    R -->|"genimage：p2"| SD
```

由上往下看：選項決定用哪個檔案 → 檔案集中到 `images/` → `post-image.sh` 寫出配方 → genimage 依配方先做 `boot.vfat`，再把它和 `rootfs.ext4` 組成有分割表的 `sdcard.img`。

### 第一段：`config.txt` 是怎麼被選中的（L2 閱讀 ④e）

`grep` 找到的兩行，是 `rpi-firmware` package 在 `Config.in` 裡定義的兩個**字串選項**：

```text
config BR2_PACKAGE_RPI_FIRMWARE_CONFIG_FILE
	string "Path to a file stored as boot/config.txt"

config BR2_PACKAGE_RPI_FIRMWARE_CMDLINE_FILE
	string "Path to a file stored as boot/cmdline.txt"
```

- `Config.in` 是 Kconfig 的格式：它**定義有哪些選項**，menuconfig 的畫面就是從這裡長出來的。
- 上游 defconfig 把這兩個選項設成 `board/raspberrypi5/config_5.txt`、`cmdline_5.txt`。
- `rpi-firmware.mk` 的 install 步驟會讀這兩個選項，把指定的檔案複製成 `images/rpi-firmware/config.txt`、`cmdline.txt`。
- 你在 `config_5.txt` 開頭看到的註解「You should override this file using BR2_PACKAGE_RPI_FIRMWARE_CONFIG_FILE」就是在說這件事：**不要改這個範例檔，用選項指到你自己的檔案**。

這就是 Buildroot 常見的設計：**package 提供選項，你用 defconfig 設定值**，不需要改 Buildroot 本身。

### 第二段：`post-image.sh` 產生配方

`genimage.cfg.in` 是範本，`files = { #BOOT_FILES# }` 那裡要等建置完才知道放哪些檔案。`post-image.sh` 做的事：

1. 收集 `images/*.dtb` 和 `images/rpi-firmware/*`。
2. 讀 `config.txt` 裡 `kernel=` 那一行，得知 kernel 檔名是 `Image`，也加進清單。
3. 用 `sed` 把 `#BOOT_FILES#` 換成這份清單，寫成 `images/genimage.cfg`。
4. 呼叫 `genimage --config images/genimage.cfg`。

實際產生的配方（節錄）：

```text
image boot.vfat {
	vfat {
		files = {
			"bcm2712d0-rpi-5-b.dtb",
			"bcm2712-rpi-500.dtb",
			"bcm2712-rpi-5-b.dtb",
			"rpi-firmware/cmdline.txt",
			"rpi-firmware/config.txt",
			"Image",
		}
	}
	size = 32M
}
```

### 第三段：genimage 組出 `sdcard.img`

| 配方裡的設定 | 意思 |
|---|---|
| `image boot.vfat { vfat { … } size = 32M }` | 先做一個 32 MB 的 FAT 檔案系統映像，把清單裡的檔案放進去 |
| `image sdcard.img { hdimage { } … }` | `hdimage` = 有分割表的整顆磁碟映像（預設 MBR／DOS 分割表） |
| `partition boot { partition-type = 0xC; bootable = "true" }` | p1：類型 `0xC` = FAT32（LBA）；標記為可開機 |
| `partition rootfs { partition-type = 0x83 }` | p2：類型 `0x83` = Linux 檔案系統 |

`fdisk -l` 看到的結果和配方完全對應：

```text
$ fdisk -l output-upstream/images/sdcard.img
Device             Boot Start    End Sectors  Size Id Type
images/sdcard.img1 *        1  65536   65536   32M  c W95 FAT32 (LBA)
images/sdcard.img2      65537 311296  245760  120M 83 Linux
```

`*` 是 bootable、`Id` 是分割區類型。注意 p1 從**第 1 個磁區**開始：配方沒有指定對齊，genimage 就緊接在 MBR 後面放。一般建議分割區對齊 1 MB 或 4 MB，對 SD 卡效能比較好，這點留到 L5 寫自己的 genimage 設定時再討論。

### 為什麼 boot 分割區要用 FAT

Pi 5 的 EEPROM bootloader 只認得 FAT 檔案系統，所以 firmware 要讀的檔案（`config.txt`、kernel、DTB）必須放在 FAT 分割區。rootfs 則用 ext4，因為 Linux 需要權限、擁有者、symlink 這些 FAT 沒有的功能。這也是為什麼至少要兩個分割區。

## 驗證

| 要驗證的說法 | 怎麼驗證 | 狀態 |
|---|---|---|
| `config.txt` 來自 `config_5.txt` | `diff buildroot/board/raspberrypi/config_5.txt output-upstream/images/rpi-firmware/config.txt`，沒有輸出就是完全相同 | ✅ 2026-12-14（Anthony）：相同；`cmdline.txt` 也相同（Claude） |
| genimage.cfg 是由範本產生的 | 比對 `buildroot/board/raspberrypi/genimage.cfg.in` 與 `output-upstream/images/genimage.cfg` 的差別 | ✅ 2026-12-14（Claude） |
| 分割表和配方一致 | `fdisk -l output-upstream/images/sdcard.img` | ✅ 2026-12-14（Claude） |
| boot.vfat 裡真的有這些檔案 | `output-upstream/host/bin/mdir -i output-upstream/images/boot.vfat ::` | 待 Anthony |
| boot.vfat 裡的 config.txt 和來源相同 | `diff <(output-upstream/host/bin/mtype -i output-upstream/images/boot.vfat ::config.txt) output-upstream/images/rpi-firmware/config.txt` | ✅ 2026-12-14（Claude）：相同 |
| EEPROM bootloader 只認 FAT | Raspberry Pi 官方 bootloader 文件 | 待驗證 |

## 相關

**用在哪幾課**

- [M0 L2 純上游建置](../m0/l2-upstream-build/README.md)：閱讀 ④d、④e，自我檢查第 3 題
- 之後：M0 L5 用 rpi-firmware 選項指到自己的 `config.txt`、`cmdline.txt`；M5 做 A/B 分割區（Yocto 用 wic，概念相同）

**相關觀念**

- [Pi 5 的開機鏈](pi5-boot-chain.md)：boot 分割區裡的檔案在開機時誰讀
- [MCU 用位址，Linux 用名字](mcu-vs-linux-boot-addressing.md)：分割表才是記錄分割區起點的地方
- [Buildroot 的 output 目錄](buildroot-output-dirs.md)
- [Exit status](exit-status.md)：`post-image.sh` 的 `set -e`、`exit $?`
- [fakeroot](fakeroot.md)：`rootfs.ext4` 是怎麼從 `target/` 打包出來的

**文件**

- [docs/architecture.md](../../docs/architecture.md#3-buildroot-建置流水線) 圖 3 的 ⑥、圖 4

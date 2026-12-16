# M0 L3：燒錄與第一次開機

> 狀態：完成（2026-12-16）。講義：[docs/m0-guide.md L3](../../../docs/m0-guide.md#l3燒錄與第一次開機)。
> 上一課：[L2 純上游建置](../l2-upstream-build/README.md)　下一課：L4 br2-external 與自己的 defconfig（尚未上課）

## 這課做了什麼

- ① 把 `anthony` 加入 `dialout` 群組並重新開機：2026-12-16 `groups` 已有 `dialout`。
- ② 插卡前後各跑一次 `lsblk`，確認 SD 卡是 **`/dev/sda`**：TCELL DDR225A USB 讀卡機，256 GB 的卡（顯示 238.3G）。卡上原本是 Ubuntu 的 Raspberry Pi 映像（`system-boot` vfat 512M、`writable` ext4 2.9G），兩個分割區都被自動掛載到 `/media/anthony/`。
- ③ 只卸載了 `sda1`，`sda2`（舊 Ubuntu 的 `writable`）還掛著，就執行了 ④ `dd` 和 ⑤ `cmp`（21:05–21:06，由 sudo 紀錄得知）。
- ⑥ `udisksctl power-off` 被拒絕：`The drive in use: Device /dev/sda2 is mounted`。分析見下方旁支「sda2 沒卸載就 dd」。
- 補卸載 `sda2`、重跑 `cmp`（21:08:37）後 power-off 成功。拔插後 `lsblk` 顯示新配置：`sda1 32M vfat`（沒有 label，Ubuntu 用 volume ID `8CB2-56EF` 當掛載名稱）、`sda2 120M ext4 rootfs`（label 來自 `mkfs.ext4 -L "rootfs"`）。
- Claude 從自動掛載的分割區比對：`cmdline.txt`、`config.txt`、`Image` 和 `output-upstream/images/` 一致；`os-release` 是 Buildroot 2026.02.3；`/bin/busybox` 是 `0 0` 且 setuid（`-rwsr-xr-x`），和 L2 的 debugfs 結果相同。

- ⑦⑧ 用 CH340 轉接板（`/dev/ttyUSB0`）接 Pi 5 的 debug UART，`picocom -g l3-boot.log` 存下 496 行 log。第一次開機成功：約 2.4 秒交給 init，看到 `buildroot login:`，`root` 登入。
- ⑨ 板上檢查全部完成；⑩ `poweroff` 後看到 `reboot: Power down`。

### 開機 log 對照（2026-12-16 實際內容）

```mermaid
flowchart LR
    A["EEPROM bootloader<br/>RPi: BOOTLOADER 2024/02/16"] --> B["讀 MBR、FAT16<br/>Read config.txt 548 bytes<br/>Read bcm2712-rpi-5-b.dtb"]
    B --> C["BL31（ARM Trusted Firmware）"]
    C --> D["0.000 s<br/>Booting Linux"]
    D --> E["2.38 s<br/>root 以唯讀掛上"]
    E --> F["2.40 s<br/>Run /sbin/init"]
    F --> G["2.48 s re-mounted r/w<br/>rcS: S01…S50"]
    G --> H["Welcome to Buildroot<br/>buildroot login:"]
```

約 2.4 秒從 kernel 到 init；bootloader 那段沒有時間戳，但也只有一兩秒。

| log | 階段（architecture.md 圖 2） | 說明 |
|---|---|---|
| `RPi: BOOTSYS release … 2024/02/16`、`RPi: BOOTLOADER release …` | ③ EEPROM bootloader | EEPROM 版本 2024-02-16；`Initialising SDRAM … 64 Gbit` = 8 GB 記憶體 |
| `Boot mode: SD (01)`、`MBR: 0x00000001, 65536 type: 0x0c`、`MBR: 0x00010001, 245760 type: 0x83` | ④ 找 SD 卡、讀分割表 | 就是 genimage 寫的那兩個分割區：p1 從 sector 1 開始、65536 個 sector（32 MiB）、FAT；p2 從 65537 開始、245760 個 sector（120 MiB）、Linux |
| `FAT16 clusters 16343`、`Read config.txt bytes 548`、`Read bcm2712-rpi-5-b.dtb` | ④⑤ 讀 boot 分割區 | bootloader 只認 FAT，從裡面讀設定和 device tree |
| `NOTICE: BL31: v2.6` | ARM Trusted Firmware | 在 kernel 之前，負責 EL3 的安全韌體（PSCI 關機、開 CPU 都靠它） |
| `[0.000000] Booting Linux on physical CPU 0x0` | ⑥ kernel 開始 | |
| `Kernel command line: reboot=w coherent_pool=1M … root=/dev/mmcblk0p2 rootwait console=tty1 console=ttyAMA10,115200` | ⑤ cmdline | 比 `cmdline.txt` 多了前面一大段（自我檢查 4） |
| `ttyAMA10 at MMIO 0x107d001000 … is a PL011 AXI`、`printk: legacy console [ttyAMA10] enabled` | console 就緒 | 從這行起 kernel 訊息才出現在 serial 上；之前的訊息是事後從緩衝區補印的 |
| `mmcblk0: p1 p2` | ⑥ 找到 SD 卡 | 在 Pi 5 上叫 `mmcblk0`，主機上叫 `sda` |
| `EXT4-fs (mmcblk0p2): mounted filesystem … ro`、`Run /sbin/init as init process` | ⑥→⑦ | 先唯讀掛上 rootfs，再執行 init |
| `re-mounted … r/w`、`Starting syslogd: OK` … `Starting crond: OK` | ⑦ BusyBox init | inittab 第 2 行、rcS |
| `Welcome to Buildroot`、`buildroot login:` | ⑧ getty | |

### 板上檢查結果

| 指令 | 結果 | 驗證了什麼 |
|---|---|---|
| `uname -a` | `Linux buildroot 6.12.61-v8-16k … aarch64` | 跑的是我們 12-14 建的 kernel。**`-v8-16k` 是誤導的名字**，實際是 4K page（見旁支） |
| `cat /proc/consoles` | `ttyAMA10 -W- (EC p a)`、`tty1 -WU (E p)` | 只有 ttyAMA10 有 `C`，是 `/dev/console`：最後一個 `console=` 勝出 ✅ |
| `ps \| head` | `1 root init` | PID 1 是 BusyBox init ✅ |
| `mount \| grep -E ' / \|devtmpfs'` | `/dev/root on / type ext4 (rw,…)`、`devtmpfs on /dev` | inittab 第 2 行改成 rw ✅；`/dev` 由 devtmpfs 提供 ✅ |
| `ls -l /dev/fd /dev/stdin` | 指向 `/proc/self/fd`、`/proc/self/fd/0` | inittab 第 7–8 行 ✅ |
| `ls /dev/ttyAMA*` | 只有 `ttyAMA10` | GPIO14/15 的 `ttyAMA0` 在上游映像沒有啟用（M1 要開） |
| `exit` | 又出現 `buildroot login:` | respawn ✅ |
| `poweroff` | rcK 反向停服務 → `re-mounted … ro` → `reboot: Power down` | shutdown 那三行 ✅ |

## 這課學到什麼

```mermaid
flowchart LR
    subgraph host["主機"]
        IMG["sdcard.img<br/>152 MiB"] -->|"dd（④）"| SDA["/dev/sda<br/>USB 讀卡機"]
    end
    SDA -->|"把卡插到 Pi 5"| MMC["/dev/mmcblk0<br/>Pi 5 的 SD 控制器"]
    MMC --> BOOT["bootloader → kernel → init"]
    PROBE["Debug Probe<br/>/dev/ttyACM0（dialout）"] <-->|"UART 115200"| BOOT
```

同一張卡在主機上叫 `sda`、在 Pi 5 上叫 `mmcblk0`；console 走另一條線，經 Debug Probe 回到主機。

- **燒錄目標要每次重新確認。** 主機上的磁碟名字是 kernel 依偵測順序給的，連 nvme 的編號都會在重開機後互換（見旁支的 Claude 更正）。
- **比對「前後差異」比「看起來像」可靠。** 讀卡機先插著時，沒有卡是 `sda 0B`，插卡後變 `238.3G`：變化的那一行就是卡。
- **serial port 要 dialout 群組才能開。** 權限檢查和一般檔案一樣，群組在登入時才生效。

## 指令解說

| 指令 | 意思 | 為什麼要打 |
|---|---|---|
| `groups` | 列出目前登入階段的群組 | 確認 `dialout` 已生效 |
| `sudo usermod -aG dialout $USER` | 把自己**加入**（`-a`）補充群組 dialout | 讓 picocom 能開 `/dev/ttyACM0`，不必用 sudo |
| `lsblk -d -e7 -o NAME,SIZE,RM,TRAN,MODEL` | 只列整顆碟（`-d`）、排除 loop（`-e7`），顯示名稱、容量、可移除、介面、型號 | 插卡前後各一次，找出變化的那一行 |

詳細拆解見講義 L3 ①②。

## 觀念筆記

| 觀念 | 一句話 |
|---|---|
| [SD 卡裝置名稱](../../common/sd-card-device-names.md) | 主機上 `sdX`、Pi 5 上 `mmcblk0`；名字依偵測順序分配，nvme 也會變 |
| [tty 與 console](../../common/tty-and-console.md) | `ttyAMA10` 是 console；dialout 群組決定誰能開 serial port |
| [Pi 5 的開機鏈](../../common/pi5-boot-chain.md) | 開機 log 每一段對應哪個階段（⑧ 開機時對照） |
| [Exit status](../../common/exit-status.md) | ⑤ `cmp … && echo 一致` |

## 自我檢查問答

（2026-12-16 批改；第 2 題在 Claude 畫圖講解後回答）

**1. 怎麼確定 `/dev/sdX` 是 SD 卡而不是硬碟？至少兩個依據。** ⚠️ 方向對，依據要更精確

- 我的回答：它會顯示不同 label 和多的空間大小。
- 補充：
  - 「空間大小」✅：238.3G 對得上 256 GB 的卡，和三顆 nvme（931.5G、953.9G）明顯不同。
  - 「label」只能當輔助：`lsblk -d` 那兩次根本沒顯示 label；卡上的 `system-boot`、`writable` 是舊 Ubuntu 留下的，換一張空白卡就沒有了。
  - 更可靠的依據：① **插卡前後比對**，只有 `sda` 從 `0B` 變成 `238.3G`；② `RM` 是 1（可移除）、`TRAN` 是 `usb`，nvme 都是 0、`nvme`；③ `MODEL` 是讀卡機 `DDR225A Reader`；④ 沒有掛載 `/` 或 `/boot/efi`。→ [SD 卡裝置名稱](../../common/sd-card-device-names.md)

**2. 為什麼寫 `/dev/sdX` 而不是 `/dev/sdX1`？** ✅ 方向對，補上關鍵的一環

- 第一次沒有回答；Claude 畫圖講解後（[`sdcard.img` 怎麼組出來](../../common/sdcard-image-assembly.md)「為什麼燒到整顆」），我的回答：在 Linux 中，`/dev/sdX` 代表整顆儲存裝置（block device），而 `/dev/sdX1` 代表這顆裝置上的第一個分割區。寫 `sdX1` 會燒錯分割區，bootloader 就不知道要從哪裡啟動了？
- 補充：
  - 前半 ✅：整顆裝置 vs 分割區的定義正確。
  - 後半要補的關鍵：**`sdcard.img` 自己就帶著 MBR（分割表）**，所以它必須從卡片的 sector 0 開始寫。寫到 `sdX1` 時，映像的 MBR 落在舊 p1 的起點（sector 2048），卡片 sector 0 還是舊的分割表。
  - 所以 bootloader 不是「不知道從哪裡啟動」，而是**照著舊的分割表去錯的地方找**：它到 sector 2048 找 FAT，看到的卻是一份 MBR，於是找不到 `config.txt`。

**3. 從 log 指出 bootloader 結束、kernel 開始、rootfs 掛上、init 開始的行。** ⚠️ 三個對，rootfs 掛上漏答

- 我的回答：78 行 bootloader 結束，82 行 kernel 開始，414 行 init 開始（原文寫「414 開始 kernal」）。
- 補充：
  - 78 ✅：bootloader 的最後一行 `dt-match: compatible: brcm,bcm2712 …`。精確地說，79–81 行還有 BL31（ARM Trusted Firmware）的兩行 `NOTICE: BL31`，它不屬於 bootloader 也不屬於 kernel。
  - 82 ✅：`Booting Linux on physical CPU 0x0`。
  - rootfs 掛上沒有回答：是 `EXT4-fs (mmcblk0p2): mounted filesystem … ro` 和 `VFS: Mounted root (ext4 filesystem) readonly`（Claude 數的是第 408–409 行附近）。
  - init 開始：第一次答 414，確認後改成 **412** ✅ `Run /sbin/init as init process`。414 是 `Saving 256 bits of creditable seed`，已經是 rcS 跑的第一個腳本 `S01seedrng` 的輸出。
  - rootfs 掛上是 **408–409**：`EXT4-fs (mmcblk0p2): mounted filesystem … ro`、`VFS: Mounted root (ext4 filesystem) readonly`。410–411 是 `devtmpfs: mounted`、`Freeing unused kernel memory`。
  - 完整 log 只留在本機（本資料夾的 `l3-boot.log`，被 `.gitignore` 排除），不進 git。

**4. `/proc/cmdline` 和 SD 卡上的 `cmdline.txt` 一樣嗎？不一樣的部分是誰加的？** ❌

- 我的回答：defconfig 多新增的？
- 訂正：不是 defconfig。卡上的 `cmdline.txt` 只有 `root=/dev/mmcblk0p2 rootwait console=tty1 console=ttyAMA10,115200`，L2 已經驗證過它和 `cmdline_5.txt` 一模一樣；在 `output-upstream/images/` 裡 `grep coherent_pool` 也找不到。前面那一段 `reboot=w coherent_pool=1M 8250.nr_uarts=1 … smsc95xx.macaddr=xx:xx:xx:xx:xx:xx vc_mem.mem_base=0x3fc00000 …` 是**開機時 Pi 的 firmware（EEPROM bootloader）加上去的**。
- 最明顯的證據：裡面有 `smsc95xx.macaddr=xx:xx:xx:xx:xx:xx`，這是**這一塊** Pi 5 的 MAC 位址。建置時 Buildroot 根本不知道你會把卡插到哪一塊板子上，不可能把它寫進映像。
- 流程：firmware 讀 `cmdline.txt` → 在前面加上自己的參數 → 寫進 device tree 的 `/chosen/bootargs` → kernel 從 device tree 讀出來。每個參數各自的用途，待驗證（查 Raspberry Pi 文件）。

**5. 基準線成功之後，`output-upstream/` 還需要留著嗎？** ⚠️ 結論可以，理由要修正

- 我的回答：可以不用，之後再 build 可以直接讀 cache？
- 補充：
  - 可以刪 ✅，它有 4.6 GB，任務（證明硬體、線材、工具鏈都沒問題）已經完成。
  - 但「直接讀 cache」只對一半：會被重用的是 `~/.cache/buildroot/dl/`（612 MB 的**原始碼壓縮檔**，含 Bootlin toolchain），所以 L4 不必重新下載。**編譯不會被重用**：L4 用新的 `output/` 時，kernel 和每個 package 都要重新編譯，因為我們還沒開 ccache。
  - 建議：留到 L4 做完再刪。L4 要拿自己的 `.config` 和上游比（`diff`），也可以比映像大小。或者先把 `output-upstream/.config` 複製出來，再刪整個目錄。

## 課後提問

**dialout 是幹嘛用的？**（2026-12-14，L3 準備時）

- dialout 是「可以使用 serial port」的群組。`/dev/ttyACM0` 的權限是 `crw-rw---- root dialout`，udev 在裝置出現時依規則設定群組。名字來自以前用 serial port 接數據機撥號（dial out）。
- 對照 `disk` 群組：硬碟是 `root disk`，所以 `dd` 要 sudo；不要加入 disk 群組，那等於能直接改寫系統碟。→ [tty 與 console](../../common/tty-and-console.md)「dialout」

**ARM 架構開機不是通常都從實體 0x00000000 開始嗎？**（2026-12-16，讀開機 log 時）⚠️ 一半對

- 對的部分：**Cortex-M（STM32）** 是架構規定從 0x0 讀 vector table（初始 SP、reset handler），STM32 再用 BOOT0／BOOT1 把 0x0 對應到 flash `0x08000000`。Pi 5 的 A76 也剛好從 DRAM 實體 0x0 開始，因為 firmware 把 BL31 放在那裡（log：`atf@0` 保留 0x0–0x7ffff）。
- 不精確的部分：**Cortex-A 的 reset 位址不是架構固定的**，是 `RVBAR`，由 SoC 廠決定。而且 Pi 5 的 A76 不是第一個跑的，BootROM、EEPROM bootloader 先跑完才放開它。
- log 裡 `Booting Linux on physical CPU 0x0` 的 `0x0` 是 **CPU 編號**，不是位址。
- → [MCU 用位址，Linux 用名字](../../common/mcu-vs-linux-boot-addressing.md)「ARM 一定從實體位址 0x0 開機嗎？」

**如果選整顆 `sda`，`dd` 會自己挑目前第一個分割區燒入映像嗎？**（2026-12-16，第 2 題講解後）❌

- 不會。`dd` 完全不看分割表，也不會「選」任何東西：映像的第 0 個 byte 寫到卡片的第 0 個 byte，依序往後抄 152 MiB。
- 卡片上舊的分割表在第 0 個 sector，第一步就被映像的 MBR 蓋掉。新分割區的位置由映像裡的 MBR 決定（genimage 算好的：p1 從 sector 1、p2 從 sector 65537），和卡片原本有哪些分割區無關。
- 152 MiB 之後的舊資料沒有被清掉，只是沒有分割區指到它。
- 另外：這裡是 SD 卡，不是 SSD。寫整顆 SSD 也是同樣的行為，所以才要用 `lsblk` 確認目標。→ [`sdcard.img` 怎麼組出來](../../common/sdcard-image-assembly.md)「為什麼燒到整顆」

## 旁支

- **`-v8-16k` 的陷阱（2026-12-16）**：`uname` 顯示 `6.12.61-v8-16k`，但 kernel `.config` 是 `CONFIG_ARM64_4K_PAGES=y`。`-v8-16k` 是 `bcm2712_defconfig` 的 `CONFIG_LOCALVERSION`，Buildroot 的 4K fragment 沒有改它。板上確認：`grep KernelPageSize /proc/self/smaps | head -1`（待 Anthony 執行）。→ [MMU](../../common/mmu.md)「Page 大小」
- **toolchain 的版本字串**：`aarch64-linux-gcc.br_real (Buildroot 2021.11-18033-g83947c7bb6) 14.3.0`。這個「Buildroot 2021.11-…」不是我們的 Buildroot，是 **Bootlin 用來建 toolchain 的那份 Buildroot**；我們只是下載它的成品。`.br_real` 是 toolchain-wrapper 背後真正的 gcc。→ [交叉編譯](../../common/cross-compilation.md)
- **時間是 1970 年**：Pi 5 的 RTC 沒有電池時不會保存時間（`setting system clock to 1970-01-01`），上游映像也沒有 NTP，所以檔案時間都是 `Jan 1 00:00`。M0 L5 之後再處理。
- **`udhcpc: no lease`**：網路介面有起來，但沒拿到 DHCP 位址（可能網路線沒接或接的網路沒有 DHCP）。L5 設定網路時再看。
- **`EXT4-fs (mmcblk0p2): orphan cleanup on readonly fs`**：ext4 在掛載時清理「已刪除但還被開著」的檔案紀錄。可能和主機自動掛載過有關，原因待驗證；不影響開機。
- **`login: power off`**：登出後在 login 提示打了指令，被當成使用者名稱，所以 `Login incorrect`。BusyBox 的關機指令是一個字 `poweroff`。

- **接上的是 CH340，不是 Debug Probe（2026-12-16）**：⑦ `ls -l /dev/ttyACM0` 找不到，`/dev/serial/by-id/` 只有 `usb-1a86_USB_Serial-if00-port0 -> ../../ttyUSB0`。kernel log 顯示 `1a86:7523`、`ch341-uart converter`，是 QinHeng CH340 USB 轉 TTL 轉接板。它也能當 console，但要注意電壓 3.3V、TX/RX 交叉、Pi 5 debug 接頭是 3-pin JST-SH。→ [tty 與 console](../../common/tty-and-console.md)「ttyACM0 還是 ttyUSB0」

- **自動掛載後不要再用 `cmp` 比整張卡**：Ubuntu 一插卡就把 ext4 以可寫（rw）掛上，光是掛載，ext4 就會更新 superblock 裡的「上次掛載時間」和「掛載次數」。這時再 `cmp`，rootfs 那段一定會不同，但那不是燒壞。所以 `cmp` 要在 `dd` 之後、拔插之前做；拔插後只比對檔案內容。（ext4 掛載時更新 superblock 欄位是 Claude 依 ext4 設計說明，待驗證：可用 `sudo dumpe2fs -h /dev/sda2 | grep -iE 'mount count|last mount'` 看。）

- **sda2 沒卸載就 dd（2026-12-16）**

  ```text
  卡片上的位置（512-byte sectors）
  0         311297                  1050624                 7178920
  |-- sdcard.img 寫到這 --|            |---- 舊 sda2（還掛著）----|
  |-舊 sda1 (2048–1050623，已卸載)------|
  ```

  新映像只佔卡片前 152 MiB（311297 個 sector）；舊 `sda2` 從第 1050624 個 sector（513 MiB）開始。兩者**沒有重疊**，所以這次運氣好：`dd` 沒寫到掛著的那塊，之後卸載舊 `sda2` 時 kernel 寫回的資料也落在映像之外。如果舊分割區落在前 152 MiB 內，卸載時寫回的 superblock 就可能蓋壞新映像。

  另外，因為有分割區還在使用中，kernel **不會重新讀分割表**，所以 `lsblk` 仍顯示舊的 `sda1 512M`、`sda2 2.9G`；卡片上的 MBR 其實已經是新的。拔插讀卡機後才會看到 `sda1 32M`、`sda2 120M`。


- **Claude 的更正（2026-12-16）**：講義 L3 原本寫「`nvme2n1` 是系統碟」（2026-12-14 查的）。2026-12-16 重開機後，系統碟 KINGSTON 變成 **`nvme1n1`**，WDC 變成 `nvme2n1`。NVMe 控制器是平行初始化的，編號依完成順序分配。已更正講義，並在 [SD 卡裝置名稱](../../common/sd-card-device-names.md) 加上「nvme 的編號也會變」與 `/dev/disk/by-id/`。

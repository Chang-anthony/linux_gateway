# M0 L3：燒錄與第一次開機

> 狀態：進行中（2026-12-16，⑥ 退卡完成；⑦ console 接線待確認）。講義：[docs/m0-guide.md L3](../../../docs/m0-guide.md#l3燒錄與第一次開機)。
> 上一課：[L2 純上游建置](../l2-upstream-build/README.md)　下一課：L4 br2-external 與自己的 defconfig（尚未上課）

## 這課做了什麼

- ① 把 `anthony` 加入 `dialout` 群組並重新開機：2026-12-16 `groups` 已有 `dialout`。
- ② 插卡前後各跑一次 `lsblk`，確認 SD 卡是 **`/dev/sda`**：TCELL DDR225A USB 讀卡機，256 GB 的卡（顯示 238.3G）。卡上原本是 Ubuntu 的 Raspberry Pi 映像（`system-boot` vfat 512M、`writable` ext4 2.9G），兩個分割區都被自動掛載到 `/media/anthony/`。
- ③ 只卸載了 `sda1`，`sda2`（舊 Ubuntu 的 `writable`）還掛著，就執行了 ④ `dd` 和 ⑤ `cmp`（21:05–21:06，由 sudo 紀錄得知）。
- ⑥ `udisksctl power-off` 被拒絕：`The drive in use: Device /dev/sda2 is mounted`。分析見下方旁支「sda2 沒卸載就 dd」。
- 補卸載 `sda2`、重跑 `cmp`（21:08:37）後 power-off 成功。拔插後 `lsblk` 顯示新配置：`sda1 32M vfat`（沒有 label，Ubuntu 用 volume ID `8CB2-56EF` 當掛載名稱）、`sda2 120M ext4 rootfs`（label 來自 `mkfs.ext4 -L "rootfs"`）。
- Claude 從自動掛載的分割區比對：`cmdline.txt`、`config.txt`、`Image` 和 `output-upstream/images/` 一致；`os-release` 是 Buildroot 2026.02.3；`/bin/busybox` 是 `0 0` 且 setuid（`-rwsr-xr-x`），和 L2 的 debugfs 結果相同。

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

（L3 完成後填寫）

## 課後提問

**dialout 是幹嘛用的？**（2026-12-14，L3 準備時）

- dialout 是「可以使用 serial port」的群組。`/dev/ttyACM0` 的權限是 `crw-rw---- root dialout`，udev 在裝置出現時依規則設定群組。名字來自以前用 serial port 接數據機撥號（dial out）。
- 對照 `disk` 群組：硬碟是 `root disk`，所以 `dd` 要 sudo；不要加入 disk 群組，那等於能直接改寫系統碟。→ [tty 與 console](../../common/tty-and-console.md)「dialout」

## 旁支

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

# SD 卡在 Linux 的裝置名稱：`/dev/sdX` 與 `/dev/mmcblk0`

> 來源：M0 L3 燒錄（[docs/m0-guide.md](../../docs/m0-guide.md#l3燒錄與第一次開機)）。改用 microSD USB 讀卡機燒錄時整理。2026-12-12。

## 重點

- 同一張 microSD，插在 **USB 讀卡機** 上會是 `/dev/sdX`，插在 **內建讀卡槽**（或 Pi 5 本身）會是 `/dev/mmcblk0`。
- 名字由「中間那層驅動」決定，不是由卡片決定：USB 讀卡機走 USB Mass Storage → SCSI 磁碟（`sd` 驅動）；內建槽走 MMC/SD host 控制器（`mmc_block` 驅動）。
- 分割區命名也不同：`/dev/sdb1` vs `/dev/mmcblk0p1`（名字結尾是數字時要加 `p`）。
- `sdX` 的字母照偵測順序分配，**不是固定的**，所以燒錄前一定要 `lsblk` 確認，不能背 `/dev/sdb`。
- 在 Pi 5 上，開機的那張卡永遠是 `mmcblk0`，所以 `cmdline.txt` 寫 `root=/dev/mmcblk0p2`，和你在主機上看到的名字無關。

## 為什麼

```mermaid
flowchart LR
    CARD["同一張 microSD"]
    subgraph USBR["主機 + USB 讀卡機"]
        direction LR
        R["讀卡機晶片<br/>把 SD 協定轉成 SCSI"] --> US["usb-storage<br/>（USB Mass Storage）"] --> SCSI["SCSI 子系統"] --> SDD["sd 驅動"] --> N1["/dev/sdb<br/>分割區 /dev/sdb1"]
    end
    subgraph NATIVE["Pi 5 或內建讀卡槽"]
        direction LR
        H["SoC 的 SD/MMC<br/>host 控制器"] --> MMC["MMC 子系統"] --> MB["mmc_block 驅動"] --> N2["/dev/mmcblk0<br/>分割區 /dev/mmcblk0p1"]
    end
    CARD --> R
    CARD --> H
```

名字是由路徑最後那個驅動決定的，和卡片本身無關。

Linux 不直接認識「SD 卡」這種東西，它認識的是**匯流排與控制器**。一個區塊裝置叫什麼名字，取決於核心是透過哪一條驅動路徑找到它的。

**USB 讀卡機的路徑：** 讀卡機本身是一顆小晶片，它對主機宣稱自己是 USB Mass Storage 裝置，協定上講的是 SCSI 指令（Bulk-Only Transport）。主機核心看到的只是一個「SCSI 磁碟」，於是交給 `sd`（SCSI disk）驅動，命名為 `sda`、`sdb`……，和 USB 隨身碟、SATA 硬碟用同一套名字。卡片的 SD 協定細節全部被讀卡機晶片藏起來了，所以主機也拿不到卡片的 CID、CSD 等原生資訊。

**內建讀卡槽的路徑：** 筆電內建槽（部分機型）或 Pi 5 的 microSD 槽，是直接接在 SoC 的 SD/MMC host 控制器上。核心用 MMC 子系統直接跟卡片講 SD 協定，再由 `mmc_block` 驅動把它變成區塊裝置，命名為 `mmcblk<控制器編號>`。因為名字以數字結尾，分割區要加 `p` 分隔，否則 `mmcblk01` 會分不清是「裝置 0 的分割區 1」還是「裝置 01」。SCSI 那邊名字以字母結尾，所以直接接數字（`sdb1`）。

**為什麼 `sdX` 不固定：** SCSI 磁碟的字母依「被偵測到的順序」分配。主機上已經有 SATA/USB 磁碟時，讀卡機可能拿到 `sdb`，也可能是 `sdc`；換個 USB 埠或重開機後也可能改變。這就是 `dd` 危險的地方：`dd` 不檢查目標是什麼，寫錯字母就會把另一顆磁碟蓋掉。所以每次燒錄都要用 `lsblk` 比對**插卡前後**的差異、看容量、看 `RM`（removable）欄。

**為什麼 Pi 5 上的名字和主機無關：** 名字是每台機器的核心各自分配的。卡片在主機上叫 `sdb`，插到 Pi 5 後是 Pi 5 的核心透過自己的 SD 控制器找到它，所以叫 `mmcblk0`。`cmdline.txt` 的 `root=` 是給 Pi 5 的核心看的，必須用 Pi 5 上的名字（或更穩的 `PARTUUID=`）。

```text
# 主機（USB 讀卡機），容量數字為示意
$ lsblk -o NAME,SIZE,RM,TRAN
sdb      29.7G  1 usb
├─sdb1     32M  1
└─sdb2    120M  1

# Pi 5 上（同一張卡）
$ lsblk -o NAME,SIZE
mmcblk0      29.7G
├─mmcblk0p1    32M
└─mmcblk0p2   120M
```

`TRAN` 欄顯示 `usb` 是另一個確認讀卡機的好依據。

### 不只 sdX，nvme 的編號也會變

> 2026-12-16 L3 實測。**Claude 更正**：2026-12-14 Claude 把「系統碟是 `nvme2n1`」寫進講義，兩天後重開機就變成 `nvme1n1` 了。

```text
2026-12-14                          2026-12-16（重開機後）
nvme2n1  KINGSTON  /、/boot/efi     nvme1n1  KINGSTON  /、/boot/efi
nvme1n1  WDC                        nvme2n1  WDC       (NTFS「Game」)
nvme0n1  Crucial                    nvme0n1  Crucial
```

```mermaid
flowchart LR
    B["開機"] --> P["kernel 平行偵測<br/>三個 NVMe 控制器"]
    P -->|"誰先完成初始化"| N["依完成順序給編號<br/>nvme0、nvme1、nvme2"]
    N --> X["名字可能每次不同"]
    U["udev"] --> ID["/dev/disk/by-id/<br/>型號＋序號，永遠一樣"]
```

kernel 給的名字反映「這次開機誰先被偵測到」，不代表是哪一顆硬碟；要認出硬碟，看型號和序號。

NVMe 的編號和 `sdX` 一樣，是 kernel 在開機時依偵測完成的先後順序分配的。現代 kernel 會**平行**初始化多個控制器，誰先準備好誰就拿到比較小的號碼，所以順序可能因為一點時間差就互換。系統本身不受影響，因為 `/etc/fstab` 用 UUID 找檔案系統，不用名字。

所以認硬碟要用不會變的資訊：

- **型號與容量**：`lsblk` 的 `MODEL`、`SIZE` 欄。
- **掛載點**：有掛 `/` 的就是系統碟。
- **`/dev/disk/by-id/`**：udev 用「型號＋序號」建立的 symlink，指向這次開機的 kernel 名字：

```text
$ ls -l /dev/disk/by-id/ | grep -E 'usb|KINGSTON'
nvme-KINGSTON_SKC3000S1024G_50026B768647B0F3 -> ../../nvme1n1
usb-TCELL_DDR225A_Reader_000000000001-0:0 -> ../../sda
```

`dd of=/dev/disk/by-id/usb-TCELL_DDR225A_Reader_…` 寫的永遠是讀卡機，不會因為重開機寫到別顆。代價是名字很長，所以講義仍用 `lsblk` 比對再存進 `SD=` 變數；兩種方法的目的都一樣：**每次燒錄前重新確認，不靠記憶。**

## 相關

**用在哪幾課**

- [M0 L3 燒錄與第一次開機](../m0/l3-flash-first-boot/README.md)：用 `lsblk` 找出讀卡機上的 `/dev/sda`；發現 nvme 編號會變
- M0 L5 寫 `cmdline.txt` 的 `root=/dev/mmcblk0p2`
- M0 L6 每次重新燒錄

**相關觀念**

- [Pi 5 的開機鏈](pi5-boot-chain.md)

**文件**

- [docs/m0-guide.md](../../docs/m0-guide.md#l3燒錄與第一次開機) L3
- [docs/architecture.md](../../docs/architecture.md#4-sd-卡分割區配置) SD 卡分割區配置

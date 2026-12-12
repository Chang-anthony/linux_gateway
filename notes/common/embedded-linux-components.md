# 嵌入式 Linux 的四大件

> 來源：[M0 L0](../m0/l0-big-picture/README.md)。2026-12-12。

## 重點

- 任何嵌入式 Linux 系統都由四大件組成：**toolchain、bootloader、kernel、root filesystem**。
- 四件各有自己的原始碼、設定與版本，Buildroot 的工作就是把四件一起從原始碼建出來並組成一個映像。
- toolchain 只存在於建置主機上，另外三件會放上板子（SD 卡）。
- 除錯時先判斷「是哪一件的問題」：卡在 bootloader、kernel panic、init 起不來、某個程式壞掉，查的地方完全不同。

## 為什麼

```mermaid
flowchart LR
    subgraph HOST["開發主機（x86_64）"]
        TC["① Toolchain<br/>交叉編譯器 + sysroot"]
        SRC["原始碼<br/>kernel、BusyBox、OpenSSH…"]
    end
    subgraph SD["SD 卡 → Pi 5（aarch64）"]
        direction TB
        BL["② Bootloader<br/>（Pi 5 在板上 EEPROM，不在 SD 卡）"]
        K["③ Kernel<br/>p1: Image + DTB"]
        RFS["④ Root filesystem<br/>p2: rootfs.ext4"]
        BL -->|"載入"| K -->|"掛載並執行 /sbin/init"| RFS
    end
    SRC --> TC
    TC -->|"編出"| K
    TC -->|"編出"| RFS
```

toolchain 只待在主機上，用來產生另外三件；開機時是 ②→③→④ 依序交棒。

**為什麼拆成四件，而不是一個大程式？** 每一件解決的問題不同，所以由不同的專案維護、用不同的方式設定：

| 元件 | 解決什麼問題 | 我們的 Pi 5 上 | 由什麼設定 |
|---|---|---|---|
| Toolchain | 板子不適合自己編譯（慢、資源少），要在主機上產生板子能跑的程式 | Bootlin 預先建好、由 Buildroot 下載管理的 aarch64 glibc toolchain（沿用上游設定） | defconfig 的 Toolchain 選單 |
| Bootloader | 上電時 RAM 還沒初始化、kernel 還在儲存裝置上，需要有人先把硬體準備好、把 kernel 搬進記憶體 | Pi 5 的 EEPROM bootloader | EEPROM 設定、`config.txt` |
| Kernel | 管理硬體、行程、記憶體、檔案系統，對上提供統一的系統呼叫 | Raspberry Pi 維護的 Linux 分支 | kernel 的 defconfig、Device Tree、`cmdline.txt` |
| Root filesystem | kernel 本身什麼應用都沒有，`/sbin/init`、shell、函式庫、設定檔、你的程式都在這裡 | Buildroot 產生的 `rootfs.ext4` | Buildroot defconfig、overlay、post-build |

**交棒順序就是開機流程：** bootloader 載入 kernel → kernel 掛載 rootfs → kernel 執行 rootfs 裡的 `/sbin/init`。每一件只要知道下一件「在哪裡」就好：bootloader 從 `config.txt` 知道 kernel 檔名，kernel 從 `cmdline.txt` 的 `root=` 知道 rootfs 在哪個分割區。

**用來縮小除錯範圍：**

| 症狀 | 大概是哪一件 |
|---|---|
| UART 完全沒字、LED 異常 | bootloader（或硬體、電源） |
| 有 bootloader log，之後就沒有 kernel 訊息 | bootloader 找不到 kernel，或 kernel 的 console 設定不對 |
| `Kernel panic - not syncing: VFS: Unable to mount root fs` | kernel 找不到或讀不了 rootfs（`root=` 錯、缺驅動） |
| kernel 起來了，但 `/sbin/init` 失敗或服務起不來 | rootfs 內容 |
| 程式在板子上跑出 `Exec format error` | toolchain：用錯編譯器 |

**跟 PC 對照：** PC 也是同樣四件。BIOS/UEFI + GRUB 是 bootloader，`/boot/vmlinuz` 是 kernel，`/` 是 rootfs，toolchain 就是發行版拿來編套件的 gcc。差別是在 PC 上這些都由發行版替你決定好；在嵌入式系統，四件都是你自己選、自己建的。

## 相關

**用在哪幾課**

- [M0 L0 嵌入式 Linux 的全貌](../m0/l0-big-picture/README.md)：第一次介紹
- 之後：M0 L3 讀開機 log、判斷卡在哪一件

**相關觀念**

- [Root filesystem（rootfs）](rootfs.md)：第四件的詳細說明
- [Pi 5 的開機鏈](pi5-boot-chain.md)
- [交叉編譯](cross-compilation.md)
- [映像式系統 vs 套件管理](image-based-system.md)

**文件**

- [docs/architecture.md](../../docs/architecture.md) 圖 1、圖 2

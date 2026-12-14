# 映像式系統 vs 套件管理：Buildroot 與 apt 的根本差別

> 來源：[M0 L0](../m0/l0-big-picture/README.md) 自我檢查第 3 題。2026-12-12。

## 重點

- 根本差別在**系統內容什麼時候、在哪裡決定**：apt 是在板子上、執行時一個一個安裝；Buildroot 是在主機上、建置時一次決定，再整個編進映像。
- apt 裝的是發行版預先編好的 binary；Buildroot 用你的 toolchain、依你的選項從原始碼編譯，所以能裁掉用不到的功能。
- 映像式系統的狀態存在 git 裡的 defconfig，任何時候都能重建出一模一樣的系統；apt 系統的狀態存在板子上，用越久越難複製。
- 代價：Buildroot 的 target 上沒有套件管理器，想改什麼都要改設定、重建、重新燒錄或 OTA。
- 「輕量、可客製」是這個設計帶來的**結果**，不是原因。

## 為什麼

```mermaid
flowchart TB
    subgraph APT["套件管理（Raspberry Pi OS）"]
        direction LR
        A1["燒錄通用映像"] --> A2["開機"] --> A3["apt install …<br/>在板子上逐個安裝"] --> A4["板子的狀態<br/>= 安裝歷史的累積"]
    end
    subgraph IMG["映像式（Buildroot）"]
        direction LR
        B1["git：defconfig<br/>+ br2-external"] --> B2["主機上 make<br/>從原始碼建置"] --> B3["sdcard.img<br/>有版本號"] --> B4["燒錄或 OTA<br/>整顆替換"]
        B4 -.->|"要改東西：改設定、重建"| B1
    end
```

上面那條路，系統狀態留在板子上；下面那條路，系統狀態留在 git 裡。

**兩種模型的對照：**

| | Raspberry Pi OS + `apt install mosquitto` | Buildroot 加入 mosquitto |
|---|---|---|
| 什麼時候決定 | 開機後，在板子上執行時 | 建置時，在主機上 |
| 裝進去的是什麼 | Debian 預先編好、為所有使用者準備的 binary | 用你的 toolchain 從原始碼編譯、只開你要的功能 |
| 相依套件 | apt 自動拉進一大串 | 只有你選的，加上必要相依 |
| 系統狀態存在哪 | 板子上的 `/var/lib/dpkg`，每台板子可能都不一樣 | git 裡的 defconfig + `br2-external/` |
| 想改的話 | 再 `apt install` 或修改設定檔 | 改設定 → 重建 → 重燒或 OTA |
| 更新方式 | 逐個套件更新，更新中斷可能留下半套狀態 | 整顆映像替換（M5 的 A/B OTA） |

**為什麼產品要用映像式？**

1. **可重現。** 1000 台出貨的閘道器必須完全一樣。用 apt 的話，裝的時間點不同，套件版本就可能不同；有人登入手動改過，整台就和其他台不一樣了（configuration drift）。映像式系統裡，每台的內容就是某一次建置的結果，由 git commit 唯一決定。
2. **可驗證、可回滾。** 整顆映像有一個版本號（M0 的 `IMAGE_VERSION`），測試過的就是那一顆。更新失敗時切回上一顆映像就好，不需要去追蹤「哪幾個套件更新到一半」。這是 M4 A/B OTA 的前提。
3. **只放需要的東西。** 編譯選項在建置時決定，用不到的功能不會被編進去。映像變小，開機變快，可被攻擊的面也變少。Buildroot 的 package 常見的做法是：你有選某個函式庫，對應的功能才會打開（例如有選 OpenSSL，相關 package 才會編入 TLS 支援）。

**代價是什麼？** 開發時的迭代比較慢：想試一個工具不能直接 `apt install`，要加進 defconfig 再重建。實務上的做法是：

- 開發期在 defconfig 多開一些除錯工具，正式版再拿掉
- 自己的程式用 `make <pkg>-rebuild` 只重建那一個 package，再 `scp` 到板子上測試，最後才重建整顆映像
- 真的需要套件管理的大型系統會改用 Yocto（有 package feed）或 Debian 系的方案

**為什麼這個專案適合 Buildroot：** 我們要學的就是「系統是怎麼組起來的」，而且 M5 要做整機映像 OTA。在 apt 系統上，這兩件事都會被隱藏起來。

## 相關

**用在哪幾課**

- [M0 L0 嵌入式 Linux 的全貌](../m0/l0-big-picture/README.md)：自我檢查第 3 題
- 之後：M0 L4 defconfig 就是系統的「原始碼」；M5 整機映像 OTA

**相關觀念**

- [嵌入式 Linux 的四大件](embedded-linux-components.md)
- [用 git submodule 固定上游版本](../m0/l1-pin-buildroot/git-submodule-pinning.md)：可重現建置的另一半

**文件**

- [PLAN.md](../../PLAN.md) M3 STM32 OTA、M5 整機 A/B OTA

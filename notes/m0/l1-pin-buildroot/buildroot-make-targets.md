# Buildroot 的 make 目標與 package 建置步驟

> 來源：[M0 L1](README.md) 執行 `make -C buildroot help`。2026-12-12。

## 重點

- `make help` 把目標分成六類：清除、建置、設定、單一 package、文件、雜項。M0 最常用的是 `make`、`menuconfig`、`savedefconfig`、`<pkg>-rebuild`、`list-defconfigs`。
- 每個 package 都走固定的流水線：**下載 → 解壓 → patch → 相依 → configure → build → install**。每完成一步，就在 `output/build/<pkg>-<版本>/` 留下一個 `.stamp_*` 檔。
- Buildroot 靠 stamp 檔判斷要從哪裡繼續，所以建置中斷後再跑 `make` 會接續上次的進度；但它**不會**偵測你改了設定，要自己用 `-rebuild`、`-reconfigure`、`-dirclean` 讓某個 package 重做。
- `<pkg>-rebuild` 只重做那個 package；要讓結果進到映像，後面還要再跑一次 `make`，或直接合在一起寫成 `make <pkg>-rebuild all`。
- `-show-depends`、`graph-depends` 用來回答「為什麼這個 package 被拉進來」。

## 為什麼

### 六類目標

| 類別 | 目標 | 做什麼 | 什麼時候用 |
|---|---|---|---|
| Cleaning | `clean` | 刪掉所有建置產物，保留 `.config` | 想整個重建，但保留設定 |
| | `distclean` | 連 `.config` 一起刪 | 從頭來過。我們用 `O=`，直接 `rm -rf output/` 效果一樣 |
| Build | `all`（就是單打 `make`） | 建出整個系統與映像 | 平常 |
| | `toolchain` | 只準備 toolchain | 只想先確認 toolchain 沒問題 |
| | `sdk` | 打包成可攜帶的 toolchain + sysroot | M3 要在 Buildroot 之外編 daemon 時 |
| Configuration | `menuconfig` | 文字選單，編輯 `.config` | 改設定 |
| | `savedefconfig` | 把 `.config` 壓成最小差異，存回 `BR2_DEFCONFIG` | 改完設定後，準備 commit 前 |
| | `olddefconfig` | 新版 Buildroot 多出的選項一律填預設值 | 升級 Buildroot 之後 |
| | `<名稱>_defconfig` | 從 defconfig 產生 `.config`（`help` 沒列出，但最常用） | 第一次設定 output 目錄 |
| Package-specific | `<pkg>`、`<pkg>-rebuild` 等 | 只處理單一 package（見下一節） | 開發自己的 package、除錯 |
| Documentation | `graph-build`、`graph-size` | 畫出各 package 的建置時間、檔案系統大小 | M5 要優化建置時間或映像大小時 |
| Miscellaneous | `source` | 先把所有原始碼下載完 | 網路不穩、想離線建置時 |
| | `legal-info` | 收集所有 package 的授權資訊 | 產品出貨前 |
| | `list-defconfigs` | 列出所有 defconfig，包含 br2-external 裡的 | L4 驗證 br2-external 有沒有被認到 |

最下面還有兩個參數：`V=1` 印出完整的編譯指令，除錯時很有用；`O=dir` 是 out-of-tree 建置，我們一直都在用。

### 每個 package 的建置流水線

```mermaid
flowchart LR
    S["source<br/>下載到 BR2_DL_DIR"] --> E["extract<br/>解壓到 output/build/pkg-ver/"]
    E --> P["patch<br/>套用 Buildroot 與 board 的 patch"]
    P --> D["depends<br/>先把相依的 package 建好"]
    D --> C["configure<br/>./configure、cmake…"]
    C --> B["build<br/>編譯"]
    B --> I["install<br/>裝到 target/、staging/、host/ 或 images/"]

    R1(["-reconfigure"]) -.->|"從這裡重來"| C
    R2(["-rebuild"]) -.->|"從這裡重來"| B
    R3(["-reinstall"]) -.->|"從這裡重來"| I
    DC(["-dirclean"]) -.->|"刪掉整個目錄，從 extract 重來"| E
```

每完成一步，Buildroot 就在 package 的建置目錄留下一個空檔案當作記號：

```text
output/build/busybox-1.37.0/        ← 版本號為示意
├── .stamp_downloaded
├── .stamp_extracted
├── .stamp_patched
├── .stamp_configured
├── .stamp_built
└── .stamp_target_installed
```

**為什麼用 stamp 檔？** 這是 make 最基本的機制：目標檔案已經存在，就不重做。所以建置中斷後再跑一次 `make`，已經有 `.stamp_built` 的 package 都會跳過，從斷掉的地方繼續。

**為什麼改了設定它不知道？** stamp 檔只記錄「這一步做過了」，不記錄「當時用的是什麼設定」。假設你在 menuconfig 打開 busybox 的某個選項，busybox 的 `.stamp_built` 已經存在，`make` 就會直接跳過它，新設定根本沒生效。這時要依改動的範圍選擇：

| 改了什麼 | 用什麼 |
|---|---|
| 只改了 package 的原始碼（例如自己的 daemon） | `make <pkg>-rebuild all` |
| 改了會影響 configure 的選項 | `make <pkg>-reconfigure all` |
| 換了 package 版本、patch，或不確定 | `make <pkg>-dirclean all` |
| 改了 toolchain、init 系統、C 函式庫這類全域選項 | `rm -rf output/` 整個重建 |

這也是為什麼 init 系統要在 M0 一開始就決定：它影響每一個 package 的安裝內容，只能整個重建。

## 相關

**用在哪幾課**

- [M0 L1 固定 Buildroot 版本](README.md)：第一次看 `make help`
- 之後：M0 L2 建置中斷時繼續、看 `output/build/`；M0 L4 `list-defconfigs`、`savedefconfig`；M2、M3 用 `<pkg>-rebuild` 開發自己的 package

**相關觀念**

- [Buildroot 的發行週期與 LTS](buildroot-releases.md)：升級後用 `olddefconfig`

**文件**

- Buildroot manual「Understanding how to rebuild packages」
- [docs/architecture.md](../../../docs/architecture.md#3-buildroot-建置流水線) 圖 3

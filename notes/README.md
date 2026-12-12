# 學習筆記

做這個專案時學到的基礎觀念。每篇只講一個觀念，重點是「**為什麼**是這樣」；操作步驟放在 [docs/](../docs/)。

## 索引

### 嵌入式 Linux 基礎 — [embedded-linux/](embedded-linux/)

| 筆記 | 一句話 | 來源 |
|---|---|---|
| [四大件](embedded-linux/embedded-linux-components.md) | toolchain、bootloader、kernel、rootfs，除錯先判斷是哪一件 | M0 L0 |
| [交叉編譯](embedded-linux/cross-compilation.md) | host 與 target、tuple、sysroot，為什麼不能用 Ubuntu 的 gcc | M0 L0 |
| [映像式系統 vs 套件管理](embedded-linux/image-based-system.md) | Buildroot 和 apt 差在系統內容「何時、何處」決定 | M0 L0 |

### 建置系統與版本管理 — [build-system/](build-system/)

| 筆記 | 一句話 | 來源 |
|---|---|---|
| [git submodule 固定上游版本](build-system/git-submodule-pinning.md) | `.gitmodules` 記 URL，gitlink 記 commit hash | M0 L1 |
| [Buildroot 發行週期與 LTS](build-system/buildroot-releases.md) | 每季一版，`.02` 是 LTS，只升小版號 | M0 L1 |

### 開機與儲存 — [boot-and-storage/](boot-and-storage/)

| 筆記 | 一句話 | 來源 |
|---|---|---|
| [Pi 5 開機鏈](boot-and-storage/pi5-boot-chain.md) | BootROM → EEPROM bootloader → config.txt → kernel → init | M0 L0 |
| [SD 卡裝置名稱](boot-and-storage/sd-card-device-names.md) | USB 讀卡機是 `/dev/sdX`，內建槽與 Pi 5 上是 `/dev/mmcblk0` | M0 L3 |

## 怎麼寫

- 一個觀念一個檔案，放進對應的主題資料夾：`notes/<主題>/<觀念>.md`，名稱都用英文 kebab-case。沒有合適的主題才開新資料夾（之後預計會有 `kernel/`、`mcu/`、`networking/` 等）。
- 已經有同一個觀念的筆記，就擴充它，不要另開新檔。
- 從 [_template.md](_template.md) 複製開始：先寫「重點」，再寫「為什麼」。
- 寫完把它加進上面的索引表。
- 用繁體中文；指令、路徑、專有名詞保留原文。

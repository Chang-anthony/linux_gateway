# M0 L1：Host 環境與固定 Buildroot 版本

> 狀態：完成（2026-12-12）。講義：[docs/m0-guide.md L1](../../../docs/m0-guide.md#l1host-環境與固定-buildroot-版本)。
> 上一課：[L0 嵌入式 Linux 的全貌](../l0-big-picture/README.md)　下一課：L2 純上游建置（尚未上課）

## 這課做了什麼

- 加入 Buildroot submodule，固定在 **2026.02.3**（commit `f8f4efa`）。
- 確認 `buildroot/configs/raspberrypi5_defconfig` 存在，`make -C buildroot help` 可以執行。
- 主機套件都已具備，不需要另外安裝。

## 這課學到什麼

- submodule 在主 repo 存兩樣東西：`.gitmodules` 記 URL，gitlink 記 commit hash；tag 名稱不會被記錄。
- clone 之後要 `git submodule update --init`（或 `git clone --recursive`）；pull 到 submodule 換版本的 commit 時要再 `update` 一次。
- 不直接複製原始碼的原因：上游和自己的修改分開、升級只要改一個 hash、來源可追溯、主 repo 保持很小。
- Buildroot 每年的 `.02` 是 LTS，只升小版號；`-rc` 版不要用。

## 觀念筆記

只在這課用到的觀念，放在這個資料夾：

| 觀念 | 一句話 |
|---|---|
| [用 git submodule 固定上游版本](git-submodule-pinning.md) | `.gitmodules` 記 URL，gitlink 記 commit hash |
| [Buildroot 的發行週期與 LTS](buildroot-releases.md) | 每季一版，`.02` 是 LTS |

也用到 `common/` 的：[映像式系統 vs 套件管理](../../common/image-based-system.md)（固定版本是可重現建置的前提）。

## 自我檢查問答

**1. submodule 在主 repo 裡實際記錄了什麼？** ⚠️ 大致對

- 我的回答：記錄引入 module 的位址和版本 commit 點。
- 補充：兩者存在不同地方。位址存在 `.gitmodules`；版本只以 gitlink（`git ls-tree HEAD buildroot` 看到的 mode `160000` 項目）存在 git tree 裡。`(2026.02.3)` 是 `git describe` 反查出來的，不是記錄下來的。

**2. 別人 clone 你的 repo 時，要怎麼拿到 Buildroot？** ✅

- 我的回答：`git submodule init && update`。
- 補充：可合併成 `git submodule update --init`，或用 `git clone --recursive`。pull 之後 submodule 不會自動換版本。

**3. 為什麼不直接把 Buildroot 的原始碼複製進 repo？** ⚠️ 理由不夠

- 我的回答：方便管理建置的版本，確保建置的韌體程式一致性。
- 訂正：版本固定用複製也做得到。submodule 真正的好處是：上游與自己的修改分開（`buildroot/` 永遠乾淨）、升級只要改一個 hash、來源可追溯、不把幾百 MB 的歷史塞進主 repo。→ [用 git submodule 固定上游版本](git-submodule-pinning.md)

## 旁支

- **`make help | head -40` 最後出現 `Broken pipe`**：不是錯誤。`head` 讀滿 40 行就結束了，`make` 繼續往已經沒人讀的 pipe 寫資料，收到 `SIGPIPE`。
- **上游 toolchain**：讀 `raspberrypi5_defconfig` 時發現上游用的是 Bootlin 預先建好的外部 toolchain（`BR2_TOOLCHAIN_EXTERNAL_BOOTLIN`），不是 Buildroot 自己建。要不要沿用，留到 L4 決定（建議沿用）。→ [交叉編譯](../../common/cross-compilation.md)

# M0 L1：Host 環境與固定 Buildroot 版本

> 狀態：完成（2026-12-12）。講義：[docs/m0-guide.md L1](../../../docs/m0-guide.md#l1host-環境與固定-buildroot-版本)。
> 上一課：[L0 嵌入式 Linux 的全貌](../l0-big-picture/README.md)　下一課：L2 純上游建置（尚未上課）

## 這課做了什麼

- 加入 Buildroot submodule，固定在 **2026.02.3**（commit `f8f4efa`）。
- 確認 `buildroot/configs/raspberrypi5_defconfig` 存在，`make -C buildroot help` 可以執行；輸出內容的解讀見 [make 目標與 package 建置步驟](buildroot-make-targets.md)。
- 主機套件都已具備，不需要另外安裝。

## 這課學到什麼

```mermaid
flowchart TB
    subgraph REPO["linux-gateway repo（feat/boot）"]
        GM[".gitmodules<br/>URL"]
        GL["buildroot/ gitlink<br/>→ 679b9ea（2026.02.3）"]
        EXT["br2-external/<br/>自己的修改（L4 起）"]
    end
    UP["Buildroot 上游<br/>LTS 分支 2026.02.x"]
    GL -->|"固定在這個 commit"| UP
    GM -.->|"從這裡 clone"| UP
    EXT -.->|"疊加在上游之上，不改 buildroot/"| GL
```

這課建立的結構：**上游放在 submodule 裡、固定版本、永遠不動；自己的修改全部放 `br2-external/`**。之後每一課都是在 `br2-external/` 裡加東西。

- `.gitmodules` 記錄去哪裡抓，gitlink 記錄抓哪一版；兩者合起來，`git clone --recursive` 就能重現完全相同的 Buildroot。
- 選 LTS 分支上的最新小版號，之後只升小版號，風險低。
- `make help` 列出的目標和 stamp 檔機制，決定了之後怎麼建置、怎麼重做單一 package。

重點整理：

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
| [make 目標與 package 建置步驟](buildroot-make-targets.md) | `make help` 六類目標；stamp 檔與 `-rebuild` |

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

- **`make help | head -40` 最後出現 `Broken pipe`**：不是錯誤。

  ```mermaid
  sequenceDiagram
      participant M as make help
      participant P as pipe
      participant H as head -40
      M->>P: 第 1～40 行
      P->>H: 第 1～40 行
      Note over H: 讀滿 40 行，結束並關閉 pipe
      M->>P: 第 41 行之後
      P-->>M: 沒有讀取端 → 送出 SIGPIPE
      Note over M: 印出 Broken pipe，make 回報 Error 2
  ```

  `head` 只要前 40 行，讀完就結束並關閉 pipe 的讀取端。`make` 還有內容要寫，往沒人讀的 pipe 寫入時，kernel 會送出 `SIGPIPE`，所以才出現 `Broken pipe` 和 `Error 2`。輸出本身是完整的；這是 `| head` 的正常現象，不是建置問題。
- **上游 toolchain**：讀 `raspberrypi5_defconfig` 時發現上游用的是 Bootlin 預先建好的外部 toolchain（`BR2_TOOLCHAIN_EXTERNAL_BOOTLIN`），不是 Buildroot 自己建。**決定沿用**（2026-12-12）：省下建 gcc 的時間，上游已在 Pi 5 測過。→ [交叉編譯](../../common/cross-compilation.md)

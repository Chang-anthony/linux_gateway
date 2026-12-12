# 用 git submodule 固定上游版本

> 來源：[M0 L1](README.md) 加入 Buildroot submodule。2026-12-12。

## 重點

- submodule 在主 repo 裡存兩樣東西：`.gitmodules` 記 **路徑與 URL**；git tree 裡的 **gitlink**（mode `160000`）記 **一個 commit hash**。
- 主 repo 不記 tag 名稱。`git submodule status` 顯示的 `(2026.02.3)` 是當下用 `git describe` 從 hash 反查出來的。
- 別人 clone 後要跑 `git submodule update --init`（或一開始就 `git clone --recursive`），否則 `buildroot/` 會是空目錄。
- `git pull` 拉到 submodule 換版本的 commit 時，submodule 不會自動跟著換，要再跑一次 `git submodule update`。
- 好處不只是「固定版本」：上游和自己的修改完全分開，升級只要改一個 hash，來源可以追溯，主 repo 也保持很小。

## 為什麼

```mermaid
flowchart LR
    subgraph MAIN["主 repo（linux-gateway）的某個 commit"]
        GM[".gitmodules<br/>path = buildroot<br/>url = gitlab.com/buildroot.org/buildroot.git"]
        GL["tree 裡的 buildroot 項目<br/>mode 160000（gitlink）<br/>→ 679b9ea…"]
        OWN["br2-external/、docs/…<br/>自己的檔案"]
    end
    subgraph UP["Buildroot 上游 repo"]
        T1["… → 2026.02.2 → 679b9ea（tag 2026.02.3）→ …"]
    end
    GM -.->|"clone 時從哪裡抓"| UP
    GL -->|"checkout 哪一個 commit"| T1
```

`.gitmodules` 回答「去哪裡抓」，gitlink 回答「抓哪一版」。

**問題：** 專案依賴一個很大、持續在變的上游（Buildroot）。半年後要能重建出完全相同的映像，就必須知道當時用的是上游的哪一個版本，而且這個資訊要跟著程式碼一起被版本控制。

**可能的做法與取捨：**

| 做法 | 版本固定 | 看得出自己改了什麼 | 升級成本 | 主 repo 大小 |
|---|---|---|---|---|
| README 寫「請下載 Buildroot」 | 否，每個人拿到的不一樣 | — | — | 小 |
| 整包原始碼複製進 repo | 是 | 否，自己的修改和上游幾萬個檔案混在一起 | 高，要手動 merge | 大 |
| **git submodule** | 是，精確到 commit | 是，`buildroot/` 永遠是乾淨的上游 | 低，改一個 hash | 小，只多一行 gitlink |

整包複製最大的問題，是**你會失去「哪些是我改的」這個資訊**。等到要升級 Buildroot 時，你分不清哪些差異是上游的變更、哪些是自己的修改。submodule 搭配「不改 `buildroot/`，自訂全放 `br2-external/`」這條規則，就從結構上保證上游和自己的修改永遠分開。

**為什麼記 commit hash 而不是 tag？** tag 是可以移動或刪除的名字，hash 則是內容的指紋，同一個 hash 永遠對應同一份內容。所以 gitlink 只記 hash，tag 只是給人看的。

**實際長相：**

```text
$ cat .gitmodules
[submodule "buildroot"]
	path = buildroot
	url = https://gitlab.com/buildroot.org/buildroot.git

$ git ls-tree HEAD buildroot
160000 commit 679b9ead7620bbf193620d1ebf56f53c1764d37a	buildroot

$ git submodule status
 679b9ead7620bbf193620d1ebf56f53c1764d37a buildroot (2026.02.3)
```

`git submodule status` 開頭的字元也有意義：空白表示正常；`-` 表示還沒 init（目錄是空的）；`+` 表示 submodule 目前 checkout 的 commit 和主 repo 記錄的不同，通常是 pull 之後忘了 `update`。

**升級流程（之後換 2026.02.4 時）：**

```bash
git -C buildroot fetch --tags
git -C buildroot checkout 2026.02.4
git add buildroot          # 主 repo 記錄新的 hash
git commit -m "Update Buildroot to 2026.02.4"
```

## 相關

**用在哪幾課**

- [M0 L1 固定 Buildroot 版本](README.md)
- 之後：M0 L6 全新 clone 測試（`git clone --recursive`）；升級 Buildroot 小版號時

**相關觀念**

- [Buildroot 的發行週期與 LTS](buildroot-releases.md)
- [映像式系統 vs 套件管理](../../common/image-based-system.md)

**文件**

- `git help submodule`

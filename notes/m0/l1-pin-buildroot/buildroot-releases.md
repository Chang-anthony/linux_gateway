# Buildroot 的發行週期與 LTS

> 來源：[M0 L1](README.md) 挑選 Buildroot 版本。2026-12-12。

## 重點

- Buildroot 每季發一個正式版：`YYYY.02`、`.05`、`.08`、`.11`。
- 每年的 **`.02` 是長期維護版（LTS）**，之後會陸續發 `.02.1`、`.02.2`……，只修 bug 和安全問題，不加新功能。
- `-rc1`、`-rc2` 是正式版之前的測試版，不要拿來用。
- 選版本的原則：用最新 LTS 的最新小版號（我們是 `2026.02.3`），之後只在同一個 LTS 裡升小版號。
- 跨大版本升級（例如換到 `2027.02`）要當成一件獨立的工作：選項可能改名、package 可能被移除，必須重新驗證整個映像。

## 為什麼

```mermaid
gitGraph
    commit id: "開發中"
    commit id: "rc1~rc3" tag: "2026.02"
    branch lts
    checkout lts
    commit id: "修補 1" tag: "2026.02.1"
    checkout main
    commit id: "新功能 A" tag: "2026.05"
    checkout lts
    commit id: "修補 2" tag: "2026.02.2"
    checkout main
    commit id: "新功能 B" tag: "2026.08"
    checkout lts
    commit id: "修補 3" tag: "2026.02.3"
    checkout main
    commit id: "新功能 C" tag: "2026.11"
```

主線每季發一版並持續加新功能；`.02` 分出一條 LTS 分支，只收修補。我們跟著 LTS 分支走。

**為什麼要分 LTS 和一般版？** 一般版每三個月就換，上一版很快就停止維護。產品的生命週期是好幾年，不可能每三個月就重新驗證一次整個系統，但又必須持續拿到安全修補（OpenSSL、kernel 的 CVE）。LTS 剛好解決這兩個需求：

| | 一般版（`.05`、`.08`、`.11`） | LTS（`.02.x`） |
|---|---|---|
| 新功能、新 package | 有 | 沒有 |
| 維護期 | 很短，下一版出來就停 | 約一年 |
| 小版號升級的風險 | — | 低，只有修補 |
| 適合 | 想用最新 package | 產品、需要穩定的專案 |

**小版號升級為什麼風險低？** LTS 的修補只做「向後相容」的修改：package 的安全版本更新、建置錯誤修正，不會改 Kconfig 選項名稱，也不會移除 package。所以 `2026.02.3 → 2026.02.4` 通常只要改 submodule 的 hash 再重建；`2026.02 → 2027.02` 則可能要改 defconfig。

**`Config.in.legacy` 是什麼？** 跨大版本時，被改名或移除的選項會集中列在 Buildroot 根目錄的 `Config.in.legacy`。menuconfig 會在「Legacy config options」選單提醒你哪些舊選項已經失效。升級時先看這裡。

```text
$ git -C buildroot tag -l '2026.02*'
2026.02          ← 正式版
2026.02-rc1      ← 測試版，不用
2026.02-rc2
2026.02-rc3
2026.02.1        ← LTS 修補版
2026.02.2
2026.02.3        ← 我們選的（目前最新）
```

## 相關

**用在哪幾課**

- [M0 L1 固定 Buildroot 版本](README.md)

**相關觀念**

- [用 git submodule 固定上游版本](git-submodule-pinning.md)

**文件**

- Buildroot 下載頁：https://buildroot.org/download.html
- Buildroot manual 的「Release Engineering」與 `buildroot/CHANGES`

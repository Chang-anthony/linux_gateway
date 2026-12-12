# 學習筆記

做這個專案時學到的基礎觀念。每篇只講一個觀念，重點是「**為什麼**是這樣」，不是操作步驟（步驟放在 `docs/`）。

## 怎麼寫

- 一個觀念一個檔案，檔名用英文 kebab-case，例如 `sd-card-device-names.md`。
- 用下面的格式，先給精簡重點，再寫詳細說明。
- 寫完把它加進下方索引，依主題分類。
- 可以用繁體中文；指令、路徑、專有名詞保留原文。

```markdown
# 觀念名稱

> 來源：在哪個里程碑／步驟遇到的（例如 M0 L3 燒錄）。日期。

## 重點

- 3～5 條，每條一句話，看完就能回想起整個觀念。

## 為什麼

詳細說明這個設計背後的原因：它在解決什麼問題、不這樣做會怎樣、
有什麼取捨。必要時附一個最小的例子或指令輸出。

## 延伸

- 相關的筆記、docs、或官方文件連結（選填）。
```

## 索引

### 嵌入式 Linux 基礎

- [嵌入式 Linux 的四大件](embedded-linux-components.md)
- [交叉編譯：host、target、toolchain 與 sysroot](cross-compilation.md)
- [映像式系統 vs 套件管理：Buildroot 與 apt 的根本差別](image-based-system.md)

### 建置系統與版本管理

- [用 git submodule 固定上游版本](git-submodule-pinning.md)
- [Buildroot 的發行週期與 LTS](buildroot-releases.md)

### 儲存裝置與開機

- [Pi 5 的開機鏈：BootROM → EEPROM bootloader → kernel](pi5-boot-chain.md)
- [SD 卡在 Linux 的裝置名稱：`/dev/sdX` 與 `/dev/mmcblk0`](sd-card-device-names.md)

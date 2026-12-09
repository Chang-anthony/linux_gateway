# linux-gateway 計畫（草稿）

> 狀態：草稿 v0.1（2026-12-09）。目前倉庫只有目錄骨架，以下目標是依目錄結構推斷，標示「待確認」的項目需 Anthony 決定後再更新。

## 1. 目標（推斷）

打造一個以嵌入式 Linux 為核心的 IoT 閘道器，完整走過「韌體 → 驅動 → 使用者空間服務 → 系統映像 → 遠端更新」整條嵌入式 Linux 開發鏈：

- **MCU**（`mcu/`）負責感測器／周邊的即時 I/O，透過實體匯流排把資料送給 Linux 主機。
- **Kernel module**（`linux/kernel-module/`）在 Linux 端驅動與 MCU 的連線，對使用者空間提供標準介面（字元裝置或 sysfs）。
- **Daemon**（`linux/daemon/`）讀取資料、處理後轉送到上游（雲端／區網），並接收下行指令。
- **OTA tool**（`linux/ota-tool/`）支援整機映像（以及 MCU 韌體）的安全遠端更新與失敗回滾。
- **Buildroot external tree**（`br2-external/`）把以上全部打包成可重現建置的系統映像。

### 待確認

| 項目 | 預設假設 |
|---|---|
| 專案用途（學習／實際產品） | 學習，重視完整度與文件 |
| Linux 主板 | Raspberry Pi 4（或 QEMU 先行開發） |
| MCU 型號 | STM32（或 RP2040） |
| MCU ↔ Linux 匯流排 | UART（之後可擴充 SPI／I2C） |
| 上游協定 | MQTT |
| OTA 方案 | A/B 分割區（RAUC 或 SWUpdate，或自寫簡易版） |

## 2. 架構概覽

```
[感測器] → MCU 韌體 ──UART/SPI──▶ kernel module ──/dev, sysfs──▶ daemon ──MQTT──▶ 雲端/區網
                                                                    ▲
                                              ota-tool ◀── 更新映像 ┘
                    （整個 Linux 系統由 br2-external 建置）
```

## 3. 里程碑

### M0：開發環境與建置基礎
- 選定主板／MCU，記錄在 `docs/hardware.md`。
- 建立 `br2-external` 骨架（`external.desc`、`Config.in`、`external.mk`、defconfig）。
- 能用 Buildroot 建出可開機映像（QEMU 或實機），並可 SSH／序列埠登入。
- **完成標準**：一條指令從乾淨環境建出映像並成功開機。

### M1：MCU 韌體與通訊協定
- 定義 MCU ↔ Linux 訊框格式（標頭、長度、類型、CRC），寫進 `docs/protocol.md`。
- MCU 韌體能週期性送出感測資料、回應指令（ping、讀版本、設定取樣率）。
- 主機端先用 Python／`picocom` 腳本驗證協定。
- **完成標準**：PC 上的測試腳本能穩定收發 1 小時無 CRC 錯誤。

### M2：Kernel module
- 以 out-of-tree 模組實作（serdev 或 platform driver + Device Tree overlay）。
- 提供字元裝置（read/write/poll）與 sysfs 屬性（韌體版本、統計數據）。
- 透過 Buildroot package 整合進映像，開機自動載入。
- **完成標準**：`cat /dev/<dev>` 可讀出解析後的資料；模組可反覆 insmod/rmmod 無洩漏或 oops。

### M3：Gateway daemon
- 使用者空間服務（C 或 Rust／Go，待定），以 systemd 或 BusyBox init 管理。
- 從裝置節點讀取資料，轉成 JSON 發佈到 MQTT；訂閱指令 topic 並下發給 MCU。
- 設定檔、日誌、斷線重連與離線暫存。
- **完成標準**：拔網路後恢復，資料不遺失；daemon 被 kill 後自動重啟。

### M4：OTA 更新
- A/B 分割區配置與開機計數回滾（U-Boot 環境變數）。
- `ota-tool`：下載、簽章驗證、寫入非使用中分割區、切換、健康檢查後確認。
- 選配：透過 Linux 端更新 MCU 韌體（bootloader 協定）。
- **完成標準**：更新中途斷電仍可開機；故意放入壞映像會自動回滾。

### M5：強化與文件
- 安全：唯讀 rootfs、非 root 執行 daemon、MQTT TLS。
- CI：GitHub Actions 建置映像與單元測試。
- `README.md` 與 `docs/` 補齊架構圖、建置步驟、展示影片／截圖。
- **完成標準**：新人照 README 可在一小時內重現建置。

## 4. 目錄對應

| 目錄 | 內容 | 對應里程碑 |
|---|---|---|
| `br2-external/` | Buildroot 外部樹、defconfig、自訂 package | M0、M2–M4 |
| `mcu/` | MCU 韌體 | M1、M4（選配） |
| `linux/kernel-module/` | 核心驅動 | M2 |
| `linux/daemon/` | 閘道服務 | M3 |
| `linux/ota-tool/` | OTA 更新工具 | M4 |
| `docs/` | 硬體、協定、架構文件 | 全程 |

## 5. 下一步

1. Anthony 確認第 1 節「待確認」表格。
2. 依確認結果更新本文件，然後開始 M0。

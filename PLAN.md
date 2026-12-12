# linux-gateway 計畫

> 狀態：v0.5（2026-12-12）。Side project，以學習為主。

## 1. 目標

在 Raspberry Pi 5 上打造一個嵌入式 Linux IoT 閘道器，完整走過「MCU 韌體 → 核心驅動 → 使用者空間服務 → 系統映像 → 遠端更新」整條開發鏈：

- **STM32F4VET6**（有線節點）：負責感測器／周邊的即時 I/O，透過 UART 連到 Pi 5。
- **Nordic nRF54L15 DK**（無線節點，後續階段）：用 nRF Connect SDK（Zephyr）開發，透過 BLE 把感測資料送到 Pi 5。
- **Kernel module**（`linux/kernel-module/`）：Linux 端驅動 STM32 連線，對使用者空間提供字元裝置與 sysfs。
- **Daemon**（`linux/daemon/`）：整合 STM32（之後加上 BLE 節點）的資料，轉送到上游，並下發指令。
- **OTA tool**（`linux/ota-tool/`）：Pi 5 整機映像的 A/B 更新與失敗回滾，之後擴充到 MCU 韌體。
- **Buildroot external tree**（`br2-external/`）：把以上全部打包成可重現建置的系統映像。

### 已確認

| 項目 | 決定 |
|---|---|
| 專案用途 | Side project（學習） |
| Linux 主板 | Raspberry Pi 5 |
| Init 系統 | systemd |
| Console | Pi 5 debug UART（`ttyAMA10`）+ Raspberry Pi Debug Probe |
| 燒錄 | microSD USB 讀卡機（2026-12-12 到手），主機上為 `/dev/sdX` |
| MCU | STM32F4VET6；Nordic nRF54L15 DK（nRF Connect SDK，延後到 M6） |

### 待確認（先用預設值進行）

| 項目 | 預設假設 |
|---|---|
| STM32 ↔ Pi 5 匯流排 | UART（Pi 5 GPIO14/15），之後可加 SPI |
| nRF ↔ Pi 5 連線（M6） | BLE：nRF 當 peripheral，Pi 5 內建藍牙經 BlueZ 當 central |
| 上游協定 | MQTT（區網內 Mosquitto 起步） |
| OTA 方案 | A/B 分割區，RAUC 或 SWUpdate 擇一 |
| Daemon 語言 | C（貼近底層）；Rust 為備選 |

## 2. 架構概覽

```
[感測器] → STM32F4VET6 ──UART──▶ kernel module ──/dev, sysfs──┐
                                                               ├─▶ gateway daemon ──MQTT──▶ broker / 雲端
[感測器] → nRF54L15 DK ───BLE─▶ BlueZ (D-Bus) ────────────────┘          ▲
                                                                          │
                                               ota-tool ◀── 更新映像 ─────┘
                     （Pi 5 整個 Linux 系統由 br2-external 建置）
```

## 3. 里程碑

### M0：開發環境與建置基礎
> 詳細步驟、設定與驗證清單見 [docs/m0-buildroot.md](docs/m0-buildroot.md)；教學講義見 [docs/m0-guide.md](docs/m0-guide.md)；架構圖見 [docs/architecture.md](docs/architecture.md)。開發分支：`feat/boot`。

- Buildroot 以 git submodule 固定在 2026.02.x，out-of-tree 建置到 `output/`，頂層 `Makefile` 包裝成一條 `make`。
- 建立 `br2-external` 骨架（`external.desc`、`Config.in`、`external.mk`），以 Buildroot 的 `raspberrypi5_defconfig` 為基礎做 `linux_gateway_defconfig`。
- 先建一次純上游映像當基準線，再加自訂（systemd、OpenSSH 金鑰登入、hostname、版本資訊）。
- Pi 5 原生 firmware 開機（M0 不用 U-Boot）；console 走 3-pin debug UART（`ttyAMA10`），GPIO14/15 保留給 STM32。
- 硬體接線與腳位記錄在 `docs/hardware.md`，README 補上建置步驟。
- **完成標準**：全新 clone 下 `make` 一條指令建出映像；Pi 5 開機後 UART console 與 SSH（金鑰）可登入，連續重開機 3 次正常。

### M1：STM32 韌體與通訊協定
- 定義 STM32 ↔ Pi 5 訊框格式（同步字、長度、類型、payload、CRC），寫進 `docs/protocol.md`。
- STM32F4VET6 韌體（STM32CubeIDE 或 CMake + HAL/LL）週期送出感測資料，並回應指令（ping、讀版本、設定取樣率）。
- 先在 PC 上用 Python 腳本驗證協定。
- **完成標準**：測試腳本穩定收發 1 小時無 CRC 錯誤。

### M2：Kernel module
- out-of-tree 模組，以 serdev driver + Device Tree overlay 綁定 Pi 5 UART。
- 提供字元裝置（read/write/poll）與 sysfs 屬性（韌體版本、統計數據）。
- 透過 Buildroot package 整合進映像，開機自動載入。
- **完成標準**：`cat /dev/<dev>` 可讀出解析後的資料；反覆 insmod/rmmod 無洩漏或 oops。

### M3：Gateway daemon
- 使用者空間服務，以 init 系統管理（systemd 或 BusyBox init）。
- 讀取 STM32 裝置節點資料，統一格式成 JSON 發佈到 MQTT；訂閱指令 topic 並下發給對應節點。
- 資料來源設計成可擴充的介面，方便 M6 加入 BLE。
- 設定檔、日誌、斷線重連與離線暫存。
- **完成標準**：拔網路後恢復資料不遺失；daemon 被 kill 後自動重啟。

### M4：OTA 更新
- A/B rootfs 分割區與開機失敗回滾（Pi 5 的 tryboot 機制或 U-Boot）。
- `ota-tool`：下載、簽章驗證、寫入非使用中分割區、切換、健康檢查後確認。
- 選配：由 Pi 5 更新 STM32 韌體（UART bootloader），M6 之後再加 nRF 韌體（MCUboot／DFU）。
- **完成標準**：更新途中斷電仍可開機；放入壞映像會自動回滾。

### M5：強化與文件
- 安全：唯讀 rootfs、非 root 執行 daemon、MQTT TLS。
- CI：GitHub Actions 建置韌體、映像與單元測試。
- 補齊 `README.md` 與 `docs/`：架構圖、建置步驟、展示照片或影片。
- **完成標準**：照 README 可重現整套建置。

### M6（後續）：nRF54L15 DK BLE 節點
- 此部分先擱置，等 M0–M5 穩定後再慢慢做。
- 用 nRF Connect SDK（board target `nrf54l15dk/nrf54l15/cpuapp`）寫 BLE peripheral，提供自訂 GATT service（感測值 notify、設定 characteristic）。
- Pi 5 端用 `bluetoothctl` 驗證連線與 notify。
- daemon 端加上 BlueZ D-Bus 資料來源（M3 先把資料來源設計成可擴充的介面）。
- **完成標準**：Pi 5 能穩定訂閱 nRF 的資料，斷線後自動重連。

## 4. 目錄對應

| 目錄 | 內容 | 對應里程碑 |
|---|---|---|
| `br2-external/` | Buildroot 外部樹、defconfig、自訂 package | M0、M2–M4 |
| `mcu/` | STM32 與 nRF 韌體（建議分 `mcu/stm32/`、`mcu/nrf/`） | M1、M4、M6 |
| `linux/kernel-module/` | STM32 UART 驅動 | M2 |
| `linux/daemon/` | 閘道服務 | M3、M6 |
| `linux/ota-tool/` | OTA 更新工具 | M4 |
| `docs/` | 硬體、協定、架構文件 | 全程 |
| `notes/` | 學習筆記：基礎觀念重點與「為什麼」 | 全程 |

## 5. 下一步

1. 其他待確認項目若無異議就沿用預設。
2. 開始 M0（分支 `feat/boot`）：依 [docs/m0-guide.md](docs/m0-guide.md) 的 L0–L7 逐課進行，對應 [docs/m0-buildroot.md](docs/m0-buildroot.md) 的步驟 1–10。已確認 init 用 systemd、console 用 Raspberry Pi Debug Probe。
3. microSD USB 讀卡機已到手，L3 燒錄與開機驗證（m0-buildroot.md 步驟 8–9）不再受硬體阻擋。
4. 過程中遇到的基礎觀念記在 [notes/](notes/)（索引與寫法見 [notes/README.md](notes/README.md)）。

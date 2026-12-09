# linux-gateway

以 Raspberry Pi 5 為核心的嵌入式 Linux IoT 閘道器 side project。目標是親手走過嵌入式 Linux 的完整開發鏈：MCU 韌體、Linux 核心驅動、使用者空間服務、Buildroot 系統映像，以及 OTA 遠端更新。

## 硬體

| 角色 | 硬體 |
|---|---|
| 閘道主機 | Raspberry Pi 5 |
| 有線感測節點 | STM32F4VET6（經 UART 連接 Pi 5） |
| 無線感測節點 | Nordic nRF54L15 DK（nRF Connect SDK，經 BLE 連接 Pi 5；後續階段） |

## 架構

```
[感測器] → STM32F4VET6 ──UART──▶ kernel module ──┐
                                                  ├─▶ gateway daemon ──MQTT──▶ broker / 雲端
[感測器] → nRF54L15 DK ──BLE──▶ BlueZ ───────────┘
                         ota-tool：A/B 映像更新與回滾
                         br2-external：用 Buildroot 建置整個系統
```

## 目錄結構

```
.
├── br2-external/          Buildroot 外部樹（defconfig、自訂 package、overlay）
├── mcu/                   MCU 韌體（STM32、nRF）
├── linux/
│   ├── kernel-module/     STM32 UART 連線的核心驅動
│   ├── daemon/            閘道服務：收集資料、轉送 MQTT、下發指令
│   └── ota-tool/          OTA 更新工具
├── docs/                  硬體、通訊協定與架構文件
└── PLAN.md                目標與里程碑
```

## 進度

詳細規劃見 [PLAN.md](PLAN.md)。

- [ ] M0：Buildroot 建置環境，Pi 5 可開機
- [ ] M1：STM32 韌體與 UART 通訊協定
- [ ] M2：Kernel module
- [ ] M3：Gateway daemon
- [ ] M4：OTA 更新
- [ ] M5：安全強化、CI 與文件
- [ ] M6（後續）：nRF54L15 DK BLE 節點

## 建置

尚未開始，M0 完成後補上步驟。

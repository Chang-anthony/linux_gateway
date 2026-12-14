# linux-gateway 計畫

> 狀態：v0.6（2026-12-14）。Side project，以學習為主。
> v0.6 重排：主軸改成 Linux driver 打穩、往機器人／底層 driver 發展；MQTT 與 nRF54L15 移出主線，OTA 拆成兩段，新增 PCIe、Yocto、Camera。

## 1. 目標

在 Raspberry Pi 5 上，完整走過「MCU 韌體 → Linux kernel driver → 系統映像 → 安全更新 → camera」整條開發鏈，把 Linux driver 打穩。

### 系統組成

- **STM32F4VET6**：用 I2C 讀 IMU，當 SPI slave 把資料送給 Pi 5，資料備妥時拉 data-ready GPIO 通知 Pi。UART 保留給指令與韌體更新。
- **Kernel driver**（`linux/kernel-module/`）：Pi 5 端的 SPI driver，用 data-ready 中斷觸發讀取，以 IIO 子系統把 IMU 資料提供給 user space。
- **OTA tool**（`linux/ota-tool/`）：從 Linux 經 UART 推送簽章韌體給 STM32，STM32 bootloader 驗章、失敗回滾。Pi 整機 A/B 更新在 Yocto 階段用 RAUC 或 SWUpdate 做。
- **Buildroot external tree**（`br2-external/`）：第一版系統映像；之後移植到 Yocto（`meta-raspberrypi` + 自己的 layer）。
- **Camera**：IMX219（Camera Module v2）sensor bring-up，走 MIPI CSI-2、V4L2、media controller。

### 已確認

| 項目 | 決定 |
|---|---|
| 專案用途 | Side project（學習） |
| Linux 主板 | Raspberry Pi 5 |
| Init 系統 | systemd |
| Console | Pi 5 debug UART（`ttyAMA10`）+ Raspberry Pi Debug Probe |
| 燒錄 | microSD USB 讀卡機（2026-12-12 到手），主機上為 `/dev/sdX` |
| MCU | STM32F4VET6 |
| 資料通道（2026-12-14） | IMU ─I2C→ STM32 ─SPI（STM32 當 slave）＋ data-ready IRQ→ Pi 5，Pi 端寫 SPI IIO driver |
| 指令／更新通道 | UART（Pi 5 GPIO14/15，`ttyAMA0`） |
| OTA 分工（2026-12-14） | Buildroot 階段做 STM32 簽章 OTA；Yocto 階段做 Pi 整機 A/B |
| 主線外（2026-12-14） | MQTT／上雲、nRF54L15 BLE 節點：擱置，見第 4 節延伸項目 |

### 待確認（先用預設值進行）

| 項目 | 預設假設 |
|---|---|
| IMU 型號 | 待 Anthony 確認手上的型號（只有 I2C 介面） |
| Pi 5 SPI 腳位 | SPI0：GPIO8（CE0）、GPIO9（MISO）、GPIO10（MOSI）、GPIO11（SCLK） |
| data-ready GPIO | 待定，選一支不和 SPI0、UART、I2C 衝突的 GPIO（例如 GPIO25） |
| STM32 重置線 | 選配：Pi 一支 GPIO 接 STM32 NRST，方便 OTA 失敗時復原 |
| 簽章演算法 | ECDSA P-256 或 Ed25519，用現成函式庫 |
| OTA 方案（Yocto） | RAUC 或 SWUpdate 擇一 |
| 開機媒介 | M0～M3 用 microSD；PCIe 階段改 NVMe（需確認 M.2 擴充板為 M-key 與 SSD 相容清單） |

## 2. 架構概覽

```
IMU ──I2C──▶ STM32F4VET6 ──SPI + data-ready IRQ──▶ SPI IIO driver ──/sys/bus/iio, /dev/iio:deviceN──▶ user space
                   ▲
                   └──────UART（指令、簽章韌體）────── ota-tool

IMX219 ──MIPI CSI-2──▶ V4L2 / media controller（M6）
（Pi 5 系統先由 br2-external 建置，M5 移植到 Yocto＋RAUC A/B）
```

## 3. 時程與里程碑

| 時間 | 里程碑 | 對應階段 |
|---|---|---|
| 現在 ～ 1 月中下旬 | M0～M3 | ① Buildroot 原型 |
| ① 完成後，約 1 週 | M4 | PCIe 小模組 |
| 1 月底 ～ 2/5（過年前） | M5 | ② 移植到 Yocto |
| 年後，約 2 月中 ～ 3 月 | M6 | ③ Camera |
| 約 3 月之後 | M7 | ④ 二選一 |

**目標**：過年前完成 M0～M5，年後做 Camera。每個里程碑完成都更新 README。

**時程風險**：①（M0～M3）大約 5～6 週，STM32 SPI slave 和簽章 bootloader 最容易超時。M3 先做最小版（兩個 slot、現成函式庫驗章、失敗退回舊 slot）。M4 的 QEMU `edu` driver 不需要硬體，可以穿插在等編譯的空檔做。

### M0：開發環境與建置基礎
> 詳細步驟、設定與驗證清單見 [docs/m0-buildroot.md](docs/m0-buildroot.md)；教學講義見 [docs/m0-guide.md](docs/m0-guide.md)；架構圖見 [docs/architecture.md](docs/architecture.md)。開發分支：`feat/boot`。

- Buildroot 以 git submodule 固定在 2026.02.x，out-of-tree 建置到 `output/`，頂層 `Makefile` 包裝成一條 `make`。
- 建立 `br2-external` 骨架（`external.desc`、`Config.in`、`external.mk`），以 Buildroot 的 `raspberrypi5_defconfig` 為基礎做 `linux_gateway_defconfig`。
- 先建一次純上游映像當基準線，再加自訂（systemd、OpenSSH 金鑰登入、hostname、版本資訊）。
- Pi 5 原生 firmware 開機（M0 不用 U-Boot）；console 走 3-pin debug UART（`ttyAMA10`），GPIO14/15 保留給 STM32。
- 硬體接線與腳位記錄在 `docs/hardware.md`，README 補上建置步驟。
- **完成標準**：全新 clone 下 `make` 一條指令建出映像；Pi 5 開機後 UART console 與 SSH（金鑰）可登入，連續重開機 3 次正常。

### M1：STM32 韌體與通訊協定
- STM32 用 I2C 讀 IMU，固定取樣率放進緩衝區。
- STM32 當 SPI slave（建議用 DMA），資料備妥時拉 data-ready GPIO。
- 定義 SPI 資料格式（同步字、長度、序號、時間戳、payload、CRC）與 UART 指令格式（ping、讀版本、設定取樣率），寫進 `docs/protocol.md`。
- 先用 PC 端工具驗證：UART 用 Python 腳本；SPI 可先用 Pi 5 的 `spidev`（user space）讀。
- **完成標準**：`spidev` 連續讀 10 分鐘無 CRC 錯誤、無掉序號；UART 指令都有正確回應。

### M2：Kernel driver（SPI＋IRQ＋IIO）
- out-of-tree 模組，以 Device Tree overlay 描述 SPI 裝置與 data-ready 中斷（`compatible` 配對、`probe`/`remove`）。
- 中斷：`request_threaded_irq` 或 IRQ＋workqueue，在 bottom half 做 SPI 傳輸。
- 以 IIO 子系統提供資料：channel 定義、`read_raw`、triggered buffer；sysfs 屬性提供韌體版本與統計數據。
- 練到的觀念：driver model、`devm_*` 資源管理、spinlock／mutex 與不能睡眠的情境、DMA 基本概念、`dmesg`／`ftrace` 除錯。
- 透過 Buildroot package 整合進映像，開機自動載入。
- **完成標準**：`iio_readdev` 或 `/sys/bus/iio/devices/` 可讀出正確 IMU 資料；反覆 insmod/rmmod 無洩漏或 oops；拔掉 STM32 不會讓 kernel 掛掉。

### M3：STM32 Secure OTA
- STM32 bootloader：兩個韌體 slot，開機時驗章，驗章失敗或新韌體沒回報健康就退回舊 slot。
- 更新協定（UART）：分段傳輸、每段校驗、重送、完成後切換。
- `ota-tool`：Linux 端推送簽章韌體、回報狀態；做成 systemd 服務或指令工具。簽章金鑰不進 repo。
- **完成標準**：傳到一半斷電、簽章錯誤、韌體損毀三種情境都能自動回到可用的韌體。

### M4：PCIe 小模組（約 1 週）
- 開機改到 NVMe：Buildroot 開 NVMe driver、改 kernel 開機參數的 root、改 Pi 5 EEPROM 開機順序。
- 用 `lspci -vvv`、`dmesg` 觀察 Pi 5 的 PCIe 拓撲（含 RP1）：BAR、MSI、link 速度與寬度。
- 在 QEMU 上替 `edu` 虛擬 PCI 裝置寫完整 driver：註冊、`probe`、映射 BAR、中斷、DMA。
- **完成標準**：Pi 5 從 NVMe 開機；`edu` driver 在 QEMU 上能完成一次 DMA 並收到 MSI 中斷。

### M5：移植到 Yocto＋整機 A/B OTA（過年前）
- `meta-raspberrypi` + 自己的 `meta-linux-gateway` layer。
- M2 kernel module、M3 `ota-tool` 寫成 recipe。
- 整合 RAUC 或 SWUpdate：A/B rootfs、簽章映像、開機失敗回滾（tryboot 或 U-Boot）。
- **完成標準**：Yocto 映像功能與 Buildroot 版相同；更新途中斷電仍可開機，放入壞映像會自動回滾；能說明 Buildroot 與 Yocto 的取捨。

### M6：Camera（年後，約 3～4 週）
- **6a. V4L2 user space**（約 1 週）：用 USB webcam 練開裝置、`VIDIOC_S_FMT`、`mmap` buffer、`QBUF`/`DQBUF`。
- **6b. IMX219 bring-up**（約 2～3 週）：讀主線 `imx219.c`（I2C 暫存器、V4L2 subdev、control）；DT overlay 描述 sensor 與 CSI-2；用 `media-ctl`、`v4l2-ctl` 跑通 media pipeline、抓 raw 影像；進階：自己編成 module、加一個 sensor mode；對照 libcamera 的 `imx219.json` 理解 ISP 與 3A。
- **完成標準**：自己編的 IMX219 module 能抓到 raw 影像，並能說明 media pipeline 每一段。

### M7：二選一（約 3 月之後再決定）
- **A. 自幹 OS**：Cortex-M mini RTOS（PendSV context switch、SysTick scheduler、semaphore、queue），有興趣再往 ARM64（exception level、MMU）。
- **B. Camera 機器人**：IMX296 Global Shutter Camera，STM32 送外部觸發讓相機和 IMU 硬體同步，做 VO/VIO，把 driver、sensor fusion 串成完整作品。

## 4. 延伸項目（主線外，擱置）

- **資料上雲（MQTT）**：Camera 之後有影像資料時再考慮，daemon 把感測／影像資料發到 broker，並訂閱指令 topic 下發給 MCU。
- **nRF54L15 DK BLE 節點**：nRF Connect SDK 寫 BLE peripheral，Pi 5 端走 BlueZ D-Bus。
- **系統強化**：唯讀 rootfs、dm-verity、非 root 執行服務、CI（GitHub Actions）。
- **其他 driver 分支**：remoteproc／rpmsg（Linux + MCU）、Camera Module 3（IMX708，自動對焦 VCM、HDR）。

## 5. 目錄對應

| 目錄 | 內容 | 對應里程碑 |
|---|---|---|
| `br2-external/` | Buildroot 外部樹、defconfig、自訂 package | M0、M2–M4 |
| `mcu/stm32/` | STM32 韌體與 bootloader | M1、M3 |
| `linux/kernel-module/` | STM32 SPI IIO driver | M2 |
| `linux/ota-tool/` | STM32 韌體更新工具 | M3 |
| `linux/pcie-edu/`（預計） | QEMU `edu` PCI driver | M4 |
| `yocto/`（預計） | `meta-linux-gateway` layer | M5 |
| `linux/camera/`（預計） | V4L2 練習與 IMX219 相關程式 | M6 |
| `docs/` | 硬體、協定、架構文件 | 全程 |
| `notes/` | 學習筆記：基礎觀念重點與「為什麼」 | 全程 |

## 6. 下一步

1. 確認 IMU 型號與 data-ready GPIO，寫進 `docs/hardware.md`。
2. 繼續 M0（分支 `feat/boot`）：依 [docs/m0-guide.md](docs/m0-guide.md) 的 L0–L7 逐課進行，對應 [docs/m0-buildroot.md](docs/m0-buildroot.md) 的步驟 1–10。
3. 過程中遇到的基礎觀念記在 [notes/](notes/)（索引與寫法見 [notes/README.md](notes/README.md)）。
4. [docs/architecture.md](docs/architecture.md) 的系統圖仍是 v0.5（UART serdev、MQTT、nRF），M0 結束前更新。

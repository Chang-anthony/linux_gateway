# tty 與 console：`console=ttyAMA10,115200` 在說什麼

> 來源：[M0 L2](../m0/l2-upstream-build/README.md) 讀 `cmdline_5.txt` 時的提問：「tty 代表什麼？」。2026-12-14。

## 重點

- **tty** 是 teletypewriter（電傳打字機）的縮寫。早期的終端機就是一台打字機加印表機，Linux 沿用這個名字，**任何「可以打字進去、印字出來」的終端裝置**都叫 tty。
- `ttyAMA10` = **tty** + **AMA**（ARM AMBA 匯流排上的 PL011 UART 驅動）+ **10**（第 10 號 UART，就是 Pi 5 的 debug 接頭）。`tty1` 則是接 HDMI 螢幕和鍵盤的**虛擬終端機**。
- **console** 是 kernel 印訊息的地方。`cmdline.txt` 可以寫好幾個 `console=`，kernel 會**同時**輸出到每一個；**最後一個**會成為 `/dev/console`，init 和 getty 用的就是它。
- **getty** 是在某個 tty 上顯示 `login:`、等人登入的程式。上游的設定在 `console`（也就是 ttyAMA10）和 `tty1`（HDMI）各跑一個。
- `115200` 是鮑率（bit/s），沒寫的部分預設 8N1：8 個資料位元、無同位元、1 個停止位元。兩端設定必須一致，否則只會看到亂碼。

## 為什麼

```mermaid
flowchart LR
    subgraph PI["Pi 5"]
        K["kernel<br/>printk 訊息"]
        K -->|"console=tty1"| T1["tty1<br/>虛擬終端機"]
        K -->|"console=ttyAMA10,115200<br/>（最後一個 = /dev/console）"| U10["ttyAMA10<br/>PL011 UART 驅動"]
        G1["getty（tty1）"] --> T1
        G2["getty（console）"] --> U10
    end
    T1 --> HDMI["HDMI 螢幕<br/>+ USB 鍵盤"]
    U10 --> J["debug UART 接頭"] --> DP["Debug Probe"] --> H["主機 /dev/ttyACM0<br/>picocom -b 115200"]
```

同一份 kernel 訊息會同時送到 HDMI 和 debug UART；兩邊各有一個 getty 等人登入。

### 名字拆解

| 裝置名稱 | 拆解 | 是什麼 |
|---|---|---|
| `ttyAMA10` | tty + AMA + 10 | ARM PL011 UART 驅動管理的第 10 號 UART：Pi 5 的 debug 接頭 |
| `ttyAMA0` | tty + AMA + 0 | 第 0 號 UART：GPIO14/15，留給 STM32（M1、M2） |
| `tty1` | tty + 1 | 第 1 個虛擬終端機：HDMI 畫面 + 鍵盤（`Ctrl+Alt+F1` 切換的那種） |
| `ttyACM0` | tty + ACM + 0 | **主機上**的 USB CDC ACM 序列裝置：Debug Probe 插上後出現的那個 |
| `ttyUSB0` | tty + USB + 0 | 主機上 USB 轉序列晶片（CP2102、FT232）的裝置 |
| `/dev/console` | — | kernel 的「主要 console」，指向最後一個 `console=` |

前綴說明的是**哪一個驅動**在管理這個終端，數字是編號。Linux 的裝置命名幾乎都遵循這個規則（[SD 卡裝置名稱](sd-card-device-names.md)也是一樣的道理）。

### 為什麼要寫兩個 `console=`

上游的 `cmdline_5.txt` 是 `console=tty1 console=ttyAMA10,115200`，這樣不管你接的是 HDMI 還是 UART，都看得到開機訊息。順序有影響：最後一個成為 `/dev/console`。上游的 getty 設定是 `BR2_TARGET_GENERIC_GETTY_PORT="console"`，所以那個 getty 會跑在 ttyAMA10 上。上游的 `/etc/inittab` 另外寫死了一個 HDMI 用的 getty：

```text
# output-upstream/target/etc/inittab（節錄）
console::respawn:/sbin/getty -L  console 0 vt100 # GENERIC_SERIAL
tty1::respawn:/sbin/getty -L  tty1 0 vt100 # HDMI console
```

### 為什麼 console 和 getty 要分開理解

兩者常被混在一起，其實是不同的東西：

| | console | getty |
|---|---|---|
| 是誰 | kernel 的輸出目的地 | rootfs 裡的一個使用者程式 |
| 由誰設定 | `cmdline.txt` 的 `console=` | init 的設定（BusyBox 是 `/etc/inittab`，systemd 是 `serial-getty@.service`） |
| 什麼時候有作用 | kernel 一開始執行就有 | init 啟動之後才有 |
| 沒設好的症狀 | 看不到 kernel 訊息 | 看得到開機訊息，但沒有 `login:` |

L3 除錯時，這張表可以幫你判斷問題出在 kernel 參數還是 rootfs。

## 驗證

| 要驗證的說法 | 怎麼驗證 | 狀態 |
|---|---|---|
| 上游 getty 跑在 `console` 和 `tty1` | `grep getty output-upstream/target/etc/inittab` | ✅ 2026-12-14（Claude） |
| 最後一個 `console=` 成為 `/dev/console` | L3 在 Pi 5 上 `cat /proc/consoles`：標有 `C`（preferred console）的是哪一個 | 待 L3 |
| ttyAMA10 對應 Pi 5 的 debug 接頭 | L3 接 Debug Probe 看得到 kernel 訊息，且 `ls /dev/ttyAMA*` 有 ttyAMA10 | 待 L3 |
| 主機上的 Debug Probe 是 `/dev/ttyACM0` | 插上 Debug Probe 前後各執行一次 `ls /dev/ttyACM*` | 待 L3 |

## 相關

**用在哪幾課**

- [M0 L2 純上游建置](../m0/l2-upstream-build/README.md)：讀 `cmdline_5.txt`
- 之後：M0 L3 用 picocom 接 console；M0 L4 設定 `BR2_TARGET_GENERIC_GETTY_PORT`；M0 L5 寫自己的 `cmdline.txt`；M1、M2 的 `ttyAMA0`

**相關觀念**

- [Pi 5 的開機鏈](pi5-boot-chain.md)：`cmdline.txt` 是在第 ④ 步交給 kernel
- [SD 卡裝置名稱](sd-card-device-names.md)：同樣是「驅動決定名字」
- [Init 系統](init-system.md)：getty 由 init 啟動

**文件**

- [docs/architecture.md](../../docs/architecture.md#5-uart-分配) 圖 5：UART 分配

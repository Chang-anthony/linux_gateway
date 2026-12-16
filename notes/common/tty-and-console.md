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

### `ttyACM0` 還是 `ttyUSB0`：看 USB 轉 serial 的晶片走哪條驅動

> 2026-12-16 L3：Anthony 接上的是 CH340 轉接板，出現的是 `ttyUSB0`，不是講義預期的 `ttyACM0`。

```mermaid
flowchart LR
    DP["Raspberry Pi Debug Probe<br/>（RP2040，USB 2e8a）"] -->|"USB 標準類別 CDC-ACM"| ACM["cdc_acm 驅動"] --> N1["/dev/ttyACM0"]
    CH["CH340 轉接板<br/>（USB 1a86:7523）"] -->|"廠商自訂協定"| US["usbserial 框架<br/>＋ ch341 驅動"] --> N2["/dev/ttyUSB0"]
    FT["FTDI、CP2102 轉接板"] -->|"廠商自訂協定"| US
```

名字由驅動決定，不是由接到哪塊板子決定：走 USB 標準類別的叫 `ttyACM`，走廠商專屬驅動的叫 `ttyUSB`。

- **`ttyACM`**：裝置宣稱自己是 USB 規格裡的「通訊裝置類別」（CDC-ACM，原本是給數據機用的標準）。Linux 用一個通用驅動 `cdc_acm` 就能支援所有這類裝置。Debug Probe、STM32 Nucleo 板上的 ST-Link 虛擬序列埠都是這種。
- **`ttyUSB`**：裝置用晶片廠自己的協定（CH340、FTDI、CP2102），Linux 為每家寫一個驅動（`ch341`、`ftdi_sio`、`cp210x`），掛在共用的 `usbserial` 框架下，統一命名為 `ttyUSB*`。
- 兩種在使用上沒有差別：權限一樣是 `root dialout`，picocom 一樣用，只是名字不同。
- 判斷方法：`journalctl -k` 或 `dmesg` 看插上時載入哪個驅動；`udevadm info -n /dev/ttyUSB0` 看廠商與型號。

```text
$ journalctl -k | tail -3          # 2026-12-16 主機
usb 1-2: New USB device found, idVendor=1a86, idProduct=7523
ch341 1-2:1.0: ch341-uart converter detected
usb 1-2: ch341-uart converter now attached to ttyUSB0
```

### dialout：誰能打開 serial port

> 來源：L3 準備時 Anthony 問「dialout 是幹嘛用的？」（2026-12-14）

```mermaid
flowchart LR
    P["picocom（以 anthony 執行）"] -->|"open /dev/ttyACM0"| K{"kernel 檢查權限<br/>crw-rw---- root dialout"}
    K -->|"你是 root？否<br/>你在 dialout 群組？否"| X["❌ Permission denied"]
    K -->|"在 dialout 群組"| OK["✅ 可以讀寫 UART"]
    U["udev：裝置出現時<br/>把群組設成 dialout"] -.-> K
```

一句話：**dialout 是「可以使用 serial port」的群組**，權限檢查跟一般檔案一模一樣。

- **Linux 裡裝置也是檔案。** `/dev/ttyACM0` 有擁有者、群組、權限，和一般檔案一樣。`crw-rw----` 的意思：`c` 是字元裝置；擁有者 `root` 可讀寫；群組 `dialout` 可讀寫；其他人什麼都不行。picocom 打開它時，kernel 就照這三組權限檢查。
- **是誰把群組設成 dialout？** 裝置插上時，udev 依規則設定權限。主機的 `/lib/udev/rules.d/50-udev-default.rules` 第 45 行：名字像 `tty[A-Z]*[0-9]`（`ttyACM0`、`ttyUSB0`、`ttyS0`）的裝置，群組都設成 `dialout`。
- **名字的由來。** 以前 serial port 主要接數據機（modem），用它「撥號出去」（dial out）上網，而撥號要花電話費，所以系統管理員用這個群組控制誰能撥號。數據機早就沒人用了，名字留了下來，現在的意思就是「serial port 存取權」。STM32 的 ST-Link 虛擬序列埠、USB 轉 TTL 線，也都歸它管。
- **為什麼加入後要重新登入？** 群組是在**登入時**決定、附在你的程序上的。已經在跑的 shell 不會知道你被加入了新群組，要重新登入，或用 `newgrp dialout` 開一個新 shell。
- **為什麼不乾脆用 sudo？** 用 `sudo picocom` 可以開，但那樣整個終端機程式都以 root 執行，權限給得比需要的大很多。加入 dialout 只開放 serial port 這一類裝置。

**對照：`disk` 群組。** 硬碟裝置也是同樣的設計：`/dev/nvme2n1` 是 `brw-rw---- root disk`（`b` 是區塊裝置）。這就是 `dd` 寫 SD 卡要 `sudo` 的原因。**不要**把自己加進 `disk` 群組：那等於不用密碼就能直接改寫整顆系統碟，和 root 幾乎沒有差別。dialout 的風險小得多，最多只能控制 serial 裝置。

```text
$ ls -l /dev/ttyS0 /dev/nvme2n1        # 2026-12-14 主機
brw-rw---- 1 root disk    259,  0 … /dev/nvme2n1
crw-rw---- 1 root dialout   4, 64 … /dev/ttyS0
```

## 驗證

| 要驗證的說法 | 怎麼驗證 | 狀態 |
|---|---|---|
| 上游 getty 跑在 `console` 和 `tty1` | `grep getty output-upstream/target/etc/inittab` | ✅ 2026-12-14（Claude） |
| 最後一個 `console=` 成為 `/dev/console` | L3 在 Pi 5 上 `cat /proc/consoles`：標有 `C`（preferred console）的是哪一個 | ✅ 2026-12-16（Anthony）：`ttyAMA10 -W- (EC p a)` 有 `C`；`tty1 -WU (E p)` 沒有 |
| ttyAMA10 對應 Pi 5 的 debug 接頭 | L3 接 Debug Probe 看得到 kernel 訊息，且 `ls /dev/ttyAMA*` 有 ttyAMA10 | ✅ 2026-12-16（Anthony，用 CH340 接 debug 接頭）：log 有 `107d001000.serial: ttyAMA10 … is a PL011 AXI`；`ls /dev/ttyAMA*` 只有 ttyAMA10 |
| 主機上的 Debug Probe 是 `/dev/ttyACM0` | 插上 Debug Probe 前後各執行一次 `ls /dev/ttyACM*` | 待 L3（2026-12-16 接上的是 CH340，出現 `ttyUSB0`） |
| CH340 轉接板是 `ttyUSB0`、驅動 `ch341` | `journalctl -k`、`udevadm info -n /dev/ttyUSB0` | ✅ 2026-12-16（Claude）：`1a86:7523`，QinHeng CH340 |
| serial 裝置的群組是 dialout，Anthony 一開始不在裡面 | `ls -l /dev/ttyS0`、`groups` | ✅ 2026-12-14（Claude）：`root dialout`；groups 沒有 dialout |
| 不在 dialout 時打不開 ttyACM0 | 加群組之前接上 Debug Probe 執行 `picocom -b 115200 /dev/ttyACM0` | 待 L3 |

## 相關

**用在哪幾課**

- [M0 L2 純上游建置](../m0/l2-upstream-build/README.md)：讀 `cmdline_5.txt`
- 之後：M0 L3 用 picocom 接 console、加入 dialout 群組；M0 L4 設定 `BR2_TARGET_GENERIC_GETTY_PORT`；M0 L5 寫自己的 `cmdline.txt`；M1、M2 的 `ttyAMA0`

**相關觀念**

- [Pi 5 的開機鏈](pi5-boot-chain.md)：`cmdline.txt` 是在第 ④ 步交給 kernel
- [SD 卡裝置名稱](sd-card-device-names.md)：同樣是「驅動決定名字」
- [Init 系統](init-system.md)：getty 由 init 啟動

**文件**

- [docs/architecture.md](../../docs/architecture.md#5-uart-分配) 圖 5：UART 分配

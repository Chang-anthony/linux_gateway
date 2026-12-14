# Init 系統：kernel 交棒後的第一個程式

> 來源：[M0 L2](../m0/l2-upstream-build/README.md) 自我檢查第 1 題「上游用的 init 系統是什麼？」。2026-12-14。

## 重點

- **init 是 kernel 執行的第一個使用者程式（PID 1）**，負責把系統其他部分帶起來：掛載檔案系統、啟動服務、開 getty。它是 rootfs 裡的 `/sbin/init`。
- init 系統和 CPU 架構無關：`aarch64` 是 CPU 架構，init 系統是 BusyBox init、SysV init、systemd 這類**軟體**。
- 上游 `raspberrypi5_defconfig` **沒有設定** init，所以用 Buildroot 的預設值 **BusyBox init**：`/sbin/init` → `busybox`，設定檔是 `/etc/inittab`，服務腳本在 `/etc/init.d/`。
- 我們在 L4 會改成 **systemd**：服務用 unit 檔描述、依相依性平行啟動、程式掛掉可以自動重啟，對 M3 daemon 和 M4 OTA 比較方便；代價是體積和開機時間比較大。
- 改 init 系統會影響每個 package 安裝的內容，所以**只能整個重建**。

## 為什麼

```mermaid
flowchart TB
    K["kernel 掛上 rootfs"] -->|"執行 /sbin/init"| I{"哪一種 init？"}
    I -->|"上游（L2）"| B["BusyBox init<br/>讀 /etc/inittab"]
    I -->|"我們（L4 起）"| S["systemd<br/>讀 /etc/systemd/、/usr/lib/systemd/"]
    B --> B1["sysinit：mount /proc、hostname…"]
    B1 --> B2["/etc/init.d/rcS<br/>依檔名順序執行 S01… S50…"]
    B2 --> B3["respawn：getty（console、tty1）"]
    S --> S1["依 unit 的相依性<br/>平行啟動"]
    S1 --> S2["systemd-networkd、sshd<br/>serial-getty@ttyAMA10…"]
```

兩種 init 做的事一樣（掛載、啟服務、開 getty），差在**怎麼描述**和**怎麼排順序**。

### 你怎麼判斷 init 是哪一種（三個證據）

上游 defconfig 只有約 30 行，裡面**找不到** `BR2_INIT_*`，這表示用的是預設值。光看 defconfig 只能推論，要確認得看建出來的結果：

```text
$ grep -E '^BR2_INIT_|^# BR2_INIT_SYSTEMD' output-upstream/.config
BR2_INIT_BUSYBOX=y
# BR2_INIT_SYSTEMD is not set

$ ls -l output-upstream/target/sbin/init
lrwxrwxrwx 1 anthony anthony 14 Dec 14 20:50 output-upstream/target/sbin/init -> ../bin/busybox

$ ls output-upstream/target/etc/init.d/
rcK  rcS  S01seedrng  S01syslogd  S02klogd  S02sysctl  S11modules  S40network  S50crond
```

1. 完整設定 `.config` 寫著 `BR2_INIT_BUSYBOX=y`。
2. `/sbin/init` 是指向 `busybox` 的 symlink。
3. `/etc/init.d/` 裡是 SysV 風格的 `S01…`、`S50…` 腳本（`build/` 裡也有 `skeleton-init-sysv`、`initscripts`）。

**「defconfig 沒寫 = 用預設值」是讀 Buildroot 設定的重要技巧**：defconfig 只記錄和預設不同的地方，所以要知道完整的設定，一定要看 `.config`。

### BusyBox init 與 systemd 的取捨

| | BusyBox init（上游） | systemd（我們） |
|---|---|---|
| 設定方式 | 一個 `/etc/inittab` + `/etc/init.d/S??*` shell 腳本 | 每個服務一個 unit 檔 |
| 啟動順序 | 依檔名數字依序執行 | 依相依性，可以平行 |
| 程式掛掉 | inittab 的 `respawn` 只適用於少數項目；一般服務要自己寫腳本處理 | `Restart=on-failure` 一行搞定 |
| 日誌 | syslogd、klogd | journald（`journalctl`） |
| 大小 | 很小，BusyBox 本身就是 init | 大得多，相依的 package 也多 |
| 適合 | 極簡、開機要快的系統 | 服務多、需要管理與監控的系統 |

M3 的完成標準是「daemon 被 kill 後自動重啟」，M4 的 OTA 工具（RAUC、SWUpdate）也和 systemd 整合得比較好，所以 M0 選擇 systemd。

## 驗證

| 要驗證的說法 | 怎麼驗證 | 狀態 |
|---|---|---|
| 上游用 BusyBox init | 上面的三個證據 | ✅ 2026-12-14（Claude） |
| BusyBox init 是 Buildroot 的預設值 | 在 `buildroot/system/Config.in` 找 `choice` 的 `prompt "Init system"` 區塊，看 `default` 是哪一個 | 待 Anthony |
| 開機後 PID 1 是 init | L3 在 Pi 5 上執行 `ps \| head -3`，PID 1 的指令是什麼 | 待 L3 |
| 改成 systemd 後 `/sbin/init` 指向 systemd | L4 建完後 `ls -l output/target/sbin/init` | 待 L4 |

## 相關

**用在哪幾課**

- [M0 L2 純上游建置](../m0/l2-upstream-build/README.md)：自我檢查第 1 題
- 之後：M0 L3 開機時看 init 的訊息；M0 L4 改成 systemd；M3 daemon 的 unit 檔

**相關觀念**

- [rootfs](rootfs.md)：init 在 rootfs 裡，kernel 掛上 rootfs 後執行它
- [tty 與 console](tty-and-console.md)：getty 由 init 啟動
- [嵌入式 Linux 的四大件](embedded-linux-components.md)

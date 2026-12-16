# Init 系統：kernel 交棒後的第一個程式

> 來源：[M0 L2](../m0/l2-upstream-build/README.md) 自我檢查第 1 題「上游用的 init 系統是什麼？」。2026-12-14。

## 重點

- **init 是 kernel 執行的第一個使用者程式（PID 1）**，負責把系統其他部分帶起來：掛載檔案系統、啟動服務、開 getty。它是 rootfs 裡的 `/sbin/init`。
- init 系統和 CPU 架構無關：`aarch64` 是 CPU 架構，init 系統是 BusyBox init、SysV init、systemd 這類**軟體**。
- 上游 `raspberrypi5_defconfig` **沒有設定** init，所以用 Buildroot 的預設值 **BusyBox init**：`/sbin/init` → `busybox`，設定檔是 `/etc/inittab`，服務腳本在 `/etc/init.d/`。
- 我們在 L4 會改成 **systemd**：服務用 unit 檔描述、依相依性平行啟動、程式掛掉可以自動重啟，對自己的服務（例如 M3 `ota-tool`）和 M5 OTA 比較方便；代價是體積和開機時間比較大。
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

### BusyBox init 怎麼運作

BusyBox init 是 [BusyBox](busybox.md) 這個多合一執行檔裡的 **init applet**：一個仿照傳統 SysV init 的精簡版 init。它只做一件事：照著 `/etc/inittab` 執行。

```mermaid
sequenceDiagram
    participant K as kernel
    participant I as init（BusyBox）
    participant RC as /etc/init.d/rcS
    participant S as S01… S50… 腳本
    participant G as getty
    K->>I: 執行 /sbin/init（PID 1）
    I->>I: 讀 /etc/inittab
    Note over I: sysinit 項目依序執行：<br/>mount /proc、remount / 為可寫、<br/>mount -a、設定 hostname…
    I->>RC: sysinit：/etc/init.d/rcS
    RC->>S: 依檔名數字順序執行 Sxx start
    Note over S: S01syslogd、S02klogd、<br/>S40network、S50crond…
    RC-->>I: 全部跑完
    I->>G: respawn：console、tty1 各一個 getty
    Note over G: 顯示 login:<br/>getty 結束就被 init 重新啟動
    Note over I: 關機時：shutdown 項目 → rcK<br/>（反向順序執行 Sxx stop）
```

init 先依序做完 sysinit 的工作，再透過 `rcS` 按檔名順序啟動服務，最後開 getty 等人登入；關機時反向進行。

**`/etc/inittab` 的格式：** 每一行是 `<id>:<runlevels>:<action>:<process>`。

| 欄位 | 意思 | 上游的例子 |
|---|---|---|
| `id` | 要在哪個 tty 上執行；空白表示 `/dev/console` | `console`、`tty1`、空白 |
| `runlevels` | BusyBox **完全忽略**（傳統 SysV init 才有 runlevel） | 空白 |
| `action` | 什麼時候、怎麼執行 | 見下表 |
| `process` | 要執行的程式 | `/sbin/getty -L console 0 vt100` |

| action | 意思 |
|---|---|
| `sysinit` | 開機時最先執行，依序跑完才繼續 |
| `wait` | 執行並等它結束 |
| `once` | 執行一次，不等它 |
| `respawn` | 執行，**結束了就重新啟動**（getty 用這個：登出後會再出現 `login:`） |
| `askfirst` | 像 respawn，但先顯示「Please press Enter to activate this console」 |
| `shutdown` | 關機或重開機前執行 |
| `ctrlaltdel` | 按下 Ctrl-Alt-Del 時執行 |

**`rcS` 和 `rcK`：** `rcS` 用 `for i in /etc/init.d/S??*` 依檔名順序執行每個腳本並傳入 `start`，所以 `S01` 比 `S40` 先啟動；`rcK` 用 `ls -r` 反過來，傳入 `stop`。**檔名的數字就是啟動順序**，這是 SysV 風格 init 管理相依性的唯一方式：想讓網路先起來，就把它取成比較小的數字。

這也點出了 systemd 要解決的問題：數字順序只能「一個接一個」，無法表達「A 需要 B，但 C 和 D 可以同時啟動」；服務掛掉時，除了 inittab 裡少數 `respawn` 的項目，也沒有人會重新啟動它。

### 上游 inittab 逐行（2026-12-14 實際內容）

```text
 1  ::sysinit:/bin/mount -t proc proc /proc
 2  ::sysinit:/bin/mount -o remount,rw /
 3  ::sysinit:/bin/mkdir -p /dev/pts /dev/shm
 4  ::sysinit:/bin/mount -a
 5  ::sysinit:/bin/mkdir -p /run/lock/subsys
 6  ::sysinit:/sbin/swapon -a
 7  null::sysinit:/bin/ln -sf /proc/self/fd /dev/fd
 8  null::sysinit:/bin/ln -sf /proc/self/fd/0 /dev/stdin
 9  null::sysinit:/bin/ln -sf /proc/self/fd/1 /dev/stdout
10  null::sysinit:/bin/ln -sf /proc/self/fd/2 /dev/stderr
11  ::sysinit:/bin/hostname -F /etc/hostname
12  ::sysinit:/etc/init.d/rcS
13  console::respawn:/sbin/getty -L  console 0 vt100 # GENERIC_SERIAL
14  tty1::respawn:/sbin/getty -L  tty1 0 vt100 # HDMI console
15  ::shutdown:/etc/init.d/rcK
16  ::shutdown:/sbin/swapoff -a
17  ::shutdown:/bin/umount -a -r
```

| 行 | action | 做什麼、為什麼 |
|---|---|---|
| 1 | sysinit | 掛上 `/proc`，後面很多指令要讀它 |
| 2 | sysinit | **把 `/` 重新掛成可寫**。`cmdline.txt` 沒寫 `rw`，kernel 預設以**唯讀**掛上 rootfs，init 再改成可寫。之後做唯讀 rootfs 時，就是拿掉這一步 |
| 3–5 | sysinit | 建立 `/dev/pts`、`/dev/shm`、`/run/lock/subsys` 目錄；`mount -a` 掛上 `/etc/fstab` 列出的所有檔案系統 |
| 6 | sysinit | 啟用 swap（上游沒有 swap，這行不做事） |
| 7–10 | sysinit | 建立 `/dev/fd`、`/dev/stdin` 等 symlink；`null::` 表示輸出丟到 `/dev/null`，不印在 console 上 |
| 11 | sysinit | 從 `/etc/hostname` 設定主機名稱 |
| 12 | sysinit | 執行 `rcS`，依序啟動 `S01`～`S50` 的服務 |
| 13 | **respawn** | 在 `console`（ttyAMA10）開 getty；登出後重新啟動 |
| 14 | **respawn** | 在 `tty1`（HDMI）開 getty |
| 15–17 | shutdown | 關機時：`rcK` 反向停止服務、關 swap、把所有檔案系統卸載或改唯讀 |

sysinit 有 12 行，respawn 只有 2 行（兩個 getty）。**`rcS` 啟動的服務（syslogd、crond…）都不是 respawn**：它們掛掉的話，沒有人會重新啟動。

### 靠檔名排順序：新的 daemon 取 S30 還是 S60？

```text
$ ls output-upstream/target/etc/init.d/
rcK  rcS  S01seedrng  S01syslogd  S02klogd  S02sysctl  S11modules  S40network  S50crond
```

一個需要網路的 daemon 要取 **`S60…`**（或任何大於 40 的數字）。`rcS` 依檔名順序執行，`S30` 會在 `S40network` **之前**啟動，那時網路還沒設定。

但即使取 S60，這種做法還是有幾個根本問題：

1. **「執行過」不等於「準備好」。** `S40network` 只是執行 `ifup -a` 就結束了，如果是 DHCP，拿到 IP 可能還要幾秒。S60 啟動時，網路可能還沒真的能用。
2. **只能表達「排在誰後面」，不能表達「需要誰」。** 檔名只是一個全域的數字順序，看不出 S60 是因為需要網路、還是需要 crond 才排在後面。
3. **全部依序執行，不能平行。** 兩個互不相干的服務，也必須一個等另一個。
4. **數字會衝突、會不夠用。** 已經有兩個 `S01`、兩個 `S02`；各 package 自己挑數字，要插到中間時可能沒有空位。
5. **掛掉沒人管。** 只有 inittab 裡 respawn 的項目會被重新啟動。

systemd 用 unit 檔明確寫出相依性來解決這些問題。一個需要網路的服務會寫成：

```ini
[Unit]
Wants=network-online.target      # 需要網路「真的可用」，不只是設定過
After=network-online.target      # 並且排在它之後

[Service]
ExecStart=/usr/bin/my-service
Restart=on-failure               # 掛掉自動重啟
```

### BusyBox init 與 systemd 的取捨

| | BusyBox init（上游） | systemd（我們） |
|---|---|---|
| 設定方式 | 一個 `/etc/inittab` + `/etc/init.d/S??*` shell 腳本 | 每個服務一個 unit 檔 |
| 啟動順序 | 依檔名數字依序執行 | 依相依性，可以平行 |
| 程式掛掉 | inittab 的 `respawn` 只適用於少數項目；一般服務要自己寫腳本處理 | `Restart=on-failure` 一行搞定 |
| 日誌 | syslogd、klogd | journald（`journalctl`） |
| 大小 | 很小，BusyBox 本身就是 init | 大得多，相依的 package 也多 |
| 適合 | 極簡、開機要快的系統 | 服務多、需要管理與監控的系統 |

服務掛掉要能自動重啟，M5 的 OTA 工具（RAUC、SWUpdate）也和 systemd 整合得比較好，所以 M0 選擇 systemd。

## 驗證

| 要驗證的說法 | 怎麼驗證 | 狀態 |
|---|---|---|
| 上游用 BusyBox init | 上面的三個證據 | ✅ 2026-12-14（Claude） |
| BusyBox init 是 Buildroot 的預設值 | 在 `buildroot/system/Config.in` 找 `choice` 的 `prompt "Init system"` 區塊，看 `default` 是哪一個 | ✅ 2026-12-14（Anthony）：第 88 行 `default BR2_INIT_BUSYBOX` |
| rcS 依檔名順序 start、rcK 反向 stop | `cat output-upstream/target/etc/init.d/rcS`、`rcK` | ✅ 2026-12-14（Claude） |
| 開機後 PID 1 是 init | L3 在 Pi 5 上執行 `ps \| head -3`，PID 1 的指令是什麼 | ✅ 2026-12-16（Anthony）：`1 root init` |
| inittab 第 2 行把 `/` 從唯讀改成可寫 | 開機 log 的 EXT4 訊息、`mount \| grep ' / '` | ✅ 2026-12-16（Anthony）：2.37 秒 `mounted … ro`，2.48 秒 `re-mounted … r/w`；`/dev/root on / type ext4 (rw,…)` |
| inittab 第 7–8 行建立 `/dev/fd`、`/dev/stdin` | `ls -l /dev/fd /dev/stdin` | ✅ 2026-12-16（Anthony）：都指向 `/proc/self/fd…` |
| getty 是 respawn：登出後會重開 | 登入後 `exit` | ✅ 2026-12-16（Anthony）：再次出現 `buildroot login:` |
| 關機走 shutdown 那三行 | `poweroff` 的 log | ✅ 2026-12-16（Anthony）：rcK 反向停止 crond→network→klogd→syslogd，再 `re-mounted … ro`、`reboot: Power down` |
| 改成 systemd 後 `/sbin/init` 指向 systemd | L4 建完後 `ls -l output/target/sbin/init` | 待 L4 |

## 相關

**用在哪幾課**

- [M0 L2 純上游建置](../m0/l2-upstream-build/README.md)：自我檢查第 1 題
- 之後：M0 L3 開機時看 init 的訊息；M0 L4 改成 systemd；自己服務的 unit 檔

**相關觀念**

- [BusyBox](busybox.md)：BusyBox init 是 BusyBox 裡的一個 applet
- [rootfs](rootfs.md)：init 在 rootfs 裡，kernel 掛上 rootfs 後執行它
- [tty 與 console](tty-and-console.md)：getty 由 init 啟動
- [嵌入式 Linux 的四大件](embedded-linux-components.md)

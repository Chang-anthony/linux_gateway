# Buildroot 的 output 目錄：host 與 target 不是你想的那樣

> 來源：[M0 L2](../m0/l2-upstream-build/README.md) 自我檢查第 2 題。2026-12-14。

## 重點

- **host 與 target 指的是「在哪台機器上執行」**，和 kernel 無關：`host/` 是在你的 x86 主機上跑的工具，`target/` 是要放上 Pi 5 的使用者空間檔案。
- `build/`：每個 package 的原始碼與編譯過程（最大，約 4 GB）。`images/`：最後要燒錄的產物（kernel `Image`、DTB、`rootfs.ext4`、`sdcard.img`）。
- `staging/` 其實是個 **symlink**，指向 `host/aarch64-buildroot-linux-gnu/sysroot`：交叉編譯時用的標頭檔與函式庫。
- **kernel 不在 `target/` 裡**，它在 `images/Image`；`target/` 只放 rootfs 的內容（init、BusyBox、函式庫、設定檔）。
- `target/` 裡有一個檔案叫 `THIS_IS_NOT_YOUR_ROOT_FILESYSTEM`：它的擁有者與權限都還沒處理好，不能直接拿去用。

## 為什麼

```mermaid
flowchart LR
    subgraph X86["在 x86 主機上執行"]
        HOST["host/<br/>交叉編譯器 aarch64-linux-gcc<br/>genimage、mkfs、fakeroot…<br/>564 MB"]
        BUILD["build/<br/>每個 package 的原始碼<br/>與編譯中間產物<br/>3.9 GB"]
    end
    subgraph ARM["要放上 Pi 5（aarch64）"]
        TARGET["target/<br/>rootfs 的內容<br/>BusyBox、glibc、/etc…<br/>36 MB"]
        IMAGES["images/<br/>Image、*.dtb、rootfs.ext4<br/>boot.vfat、sdcard.img<br/>144 MB"]
    end
    STAGING["staging/ → host/aarch64-buildroot-linux-gnu/sysroot<br/>target 的標頭檔與函式庫<br/>（只給編譯器用，不上板子）"]
    BUILD -->|"編譯後安裝"| TARGET
    BUILD -->|"編譯後安裝"| STAGING
    BUILD -->|"kernel、DTB"| IMAGES
    BUILD -->|"host 工具"| HOST
    TARGET -->|"打包"| IMAGES
    HOST -.->|"使用"| STAGING
```

左邊兩個目錄的東西只在你的主機上用，右邊兩個才會上板子；staging 在兩者之間，是 target 的函式庫，但只給主機上的編譯器使用。

### 五個目錄

| 目錄 | 內容 | 在哪裡執行或使用 | 實際大小（2026-12-14） |
|---|---|---|---|
| `build/` | 每個 package 一個子目錄：解壓的原始碼、`.stamp_*`、編譯產物。kernel 在 `build/linux-custom/` | 主機（建置過程） | 3.9 GB |
| `host/` | **在主機上執行**的程式：交叉編譯器、genimage、mkfs.ext4、fakeroot 等。名稱以 `host-` 開頭的 package 都裝到這裡 | 主機 | 564 MB |
| `staging/` | symlink → `host/aarch64-buildroot-linux-gnu/sysroot`：target 的標頭檔、函式庫（含 debug symbol） | 主機上的交叉編譯器讀取 | （在 host 裡） |
| `target/` | rootfs 的內容：`/bin`、`/etc`、`/lib`、`/sbin/init`…（**不含 kernel**） | 打包後在 Pi 5 上執行 | 36 MB |
| `images/` | 最終產物：`Image`（kernel）、`*.dtb`、`rootfs.ext4`、`boot.vfat`、`sdcard.img` | 燒到 SD 卡 | 144 MB |

### 為什麼 host 不是「Pi 主機」

在交叉編譯的用語裡，**host 永遠是指執行建置的機器**，也就是你的 Ubuntu。Pi 5 是 target。`build/` 裡那些 `host-autoconf`、`host-genimage`、`host-e2fsprogs` 都是編譯成 x86 程式、在你主機上跑的工具，例如 `host-e2fsprogs` 提供的 `mkfs.ext4` 用來產生 `rootfs.ext4`。可以這樣記：**`host-` 開頭的東西，最後都不會出現在 Pi 5 上。**

### 為什麼 target 不是「kernel 架構」

`target/` 是 rootfs 的「草稿」：每個 package 的 install 步驟把要上板子的檔案放進來。kernel 不在這裡，因為 kernel 不是 rootfs 的一部分，它放在 boot 分割區，由 bootloader 載入（見 [rootfs](rootfs.md)「為什麼 kernel 不在 rootfs 裡」）。只有 kernel **模組**（`.ko`）會放進 `target/lib/modules/`，因為模組是 kernel 執行後才從 rootfs 載入的。

### 為什麼 staging 是 symlink

交叉編譯器需要一個 sysroot，而 Bootlin 外部 toolchain 本來就自帶一個 sysroot 放在 `host/` 裡。Buildroot 讓 `staging/` 直接指向它，這樣「編譯器看到的函式庫」和「package 安裝進去的函式庫」永遠是同一份，不會不一致。

### 為什麼 target/ 不能直接用

```text
$ cat output-upstream/target/THIS_IS_NOT_YOUR_ROOT_FILESYSTEM
This directory does *not* contain the root filesystem that you can use
on your embedded system. Since Buildroot does not run as root, it
cannot create device files and set the permissions and ownership of
files correctly in this directory …
```

Buildroot 以你的帳號執行，不是 root，所以 `target/` 裡的檔案擁有者都是 `anthony`，也無法建立 device node。打包成 `rootfs.ext4` 時，Buildroot 在 fakeroot 環境裡把這些修正好（詳見 [fakeroot](fakeroot.md)）。所以要用的一定是 `images/` 裡的映像，不是 `target/` 目錄。

### 小發現：交叉編譯器的名字

外部 Bootlin toolchain 在 `host/bin/` 裡的編譯器叫 **`aarch64-linux-gcc`**（前綴來自 `BR2_TOOLCHAIN_EXTERNAL_PREFIX="$(ARCH)-linux"`），而且它是一個 symlink，指向 Buildroot 的 `toolchain-wrapper`。wrapper 會自動幫你加上 sysroot 等參數，再呼叫真正的編譯器（`*.br_real`）。完整的 tuple `aarch64-buildroot-linux-gnu` 則出現在 sysroot 的目錄名稱裡。

## 驗證

| 要驗證的說法 | 怎麼驗證 | 狀態 |
|---|---|---|
| staging 是 symlink | `ls -l output-upstream/staging` | ✅ 2026-12-14（Claude） |
| target/ 裡沒有 kernel | `find output-upstream/target -name 'Image*' -o -name 'vmlinuz*'` 應該沒有輸出 | ✅ 2026-12-14（Anthony）：沒有輸出 |
| target/ 的擁有者是你，不是 root | `ls -ln output-upstream/target/etc/passwd`：`-n` 顯示數字 UID，看是 1000 還是 0 | ✅ 2026-12-14（Claude）：1000；映像裡則是 0，見 [fakeroot](fakeroot.md) |
| host/ 裡的工具是 x86 程式 | `file output-upstream/host/bin/genimage` | 待 Anthony |
| 編譯器是 wrapper | `ls -l output-upstream/host/bin/aarch64-linux-gcc` | ✅ 2026-12-14（Claude） |

## 相關

**用在哪幾課**

- [M0 L2 純上游建置](../m0/l2-upstream-build/README.md)：自我檢查第 2 題
- 之後：M0 L4、L5 檢查 `target/` 有沒有放進我們的檔案；M2、M3 用 `host/` 的編譯器和 `staging/` 編 driver 與工具

**相關觀念**

- [交叉編譯](cross-compilation.md)：host、target、sysroot 的定義
- [rootfs](rootfs.md)：target/ 打包後就是 rootfs
- [`sdcard.img` 怎麼組出來](sdcard-image-assembly.md)：images/ 裡各檔案的來源

**文件**

- [docs/architecture.md](../../docs/architecture.md#3-buildroot-建置流水線) 圖 3 的 output 目錄表

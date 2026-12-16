# 學習筆記

做這個專案時學到的基礎觀念，**依課程整理**。重點是「**為什麼**是這樣」；操作步驟放在 [docs/](../docs/)。

```
notes/
├── README.md                 本頁：課程索引 + 共同觀念索引
├── _template.md              觀念筆記範本
├── _lesson-template.md       課程筆記範本
├── common/                   兩課以上會用到的共同觀念
└── m0/                       M0 各課
    ├── l0-big-picture/       README.md = 課程筆記；只在這課用到的觀念也放這裡
    └── l1-pin-buildroot/
```

## 依課程

### M0：Buildroot 與 Pi 5 開機（講義：[docs/m0-guide.md](../docs/m0-guide.md)）

| 課 | 課程筆記 | 這課的觀念 | 狀態 |
|---|---|---|---|
| L0 | [嵌入式 Linux 的全貌](m0/l0-big-picture/README.md) | 共同：[四大件](common/embedded-linux-components.md)、[rootfs](common/rootfs.md)、[MCU vs Linux 定址](common/mcu-vs-linux-boot-addressing.md)、[三層位址](common/virtual-vs-physical-address.md)、[MMU](common/mmu.md)、[交叉編譯](common/cross-compilation.md)、[映像式系統](common/image-based-system.md)、[Pi 5 開機鏈](common/pi5-boot-chain.md) | 完成 |
| L1 | [固定 Buildroot 版本](m0/l1-pin-buildroot/README.md) | [git submodule](m0/l1-pin-buildroot/git-submodule-pinning.md)、[Buildroot LTS](m0/l1-pin-buildroot/buildroot-releases.md)、[make 目標與建置步驟](m0/l1-pin-buildroot/buildroot-make-targets.md) | 完成 |
| L2 | [純上游建置](m0/l2-upstream-build/README.md) | 共同：[init 系統](common/init-system.md)、[output 目錄](common/buildroot-output-dirs.md)、[sdcard.img 組裝](common/sdcard-image-assembly.md)、[tty 與 console](common/tty-and-console.md)、[BusyBox](common/busybox.md)、[fakeroot](common/fakeroot.md)、[exit status](common/exit-status.md)、[binfmt_misc 與 qemu-user](common/binfmt-qemu-user.md) | 完成 |
| L3 | [燒錄與第一次開機](m0/l3-flash-first-boot/README.md) | 共同：[SD 卡裝置名稱](common/sd-card-device-names.md)、[tty 與 console](common/tty-and-console.md)、[Pi 5 開機鏈](common/pi5-boot-chain.md)、[exit status](common/exit-status.md) | 開機成功，自我檢查待回答 |
| L4 | br2-external 與 defconfig | | |
| L5 | Board 檔案 | | |
| L6 | 一條 make、燒錄、驗收 | | |
| L7 | 文件與收尾 | | |

## 提問紀錄

上課中隨時提出的問題，以及 Claude 自己的更正。答案寫在觀念筆記裡，這裡只放索引。

| 日期 | 問題 | 答案 | 狀態 |
|---|---|---|---|
| 2026-12-12 | rootfs 可以理解成主機 Ubuntu 的根目錄嗎？ | [rootfs](common/rootfs.md) | ✅ 方向對 |
| 2026-12-12 | rootfs 是不是像 MCU 的 app 分割區，有固定的 physical address？ | [MCU 用位址，Linux 用名字](common/mcu-vs-linux-boot-addressing.md) | ⚠️ 規劃層次對，定址方式不對 |
| 2026-12-12 | Linux 是一棵大樹嗎？physical 那邊我們看不到也改不到嗎？ | [三層位址](common/virtual-vs-physical-address.md)、[rootfs](common/rootfs.md) | ⚠️ 大多看得到，要權限 |
| 2026-12-12 | MMU 是什麼？ | [MMU](common/mmu.md) | 有待驗證項目 |
| 2026-12-14 | VmSize 大、VmRSS 小，是因為用到才載入嗎？ | [MMU](common/mmu.md) mmap 實驗 | ✅ |
| 2026-12-14 | Buildroot 為什麼把 Pi 5 kernel 改成 4K page？（查 commit） | [MMU](common/mmu.md)「驗證」 | commit 沒寫原因，仍待驗證 |
| 2026-12-14 | STM32 寫位址 0 為什麼 HardFault？Linux 為什麼不會影響別的程式？ | [MMU](common/mmu.md)「寫到位址 0 會怎樣」 | ⚠️ 兩邊的原因都已修正 |
| 2026-12-14 | `grep CONFIG_FILE\|CMDLINE_FILE` 的結果是什麼意思？ | [sdcard.img 組裝](common/sdcard-image-assembly.md) | ✅ |
| 2026-12-14 | tty 代表什麼？ | [tty 與 console](common/tty-and-console.md) | ✅ |
| 2026-12-14 | target/ 不是正常的根目錄，要打包才能用？ | [fakeroot](common/fakeroot.md) | ✅ 方向對，補上三步流程 |
| 2026-12-14 | `diff … && echo 相同` 印出相同，代表照 defconfig 產生的結果相同？ | [Exit status](common/exit-status.md)、[sdcard.img 組裝](common/sdcard-image-assembly.md) | ✅ 補上「複製」與「產生」的區別 |
| 2026-12-14 | `mkfs.ext4 … "120M"` 這行是改成 root 再產生映像？ | [fakeroot](common/fakeroot.md)「mkfs.ext4 逐項拆解」 | ⚠️ 擁有者是 chown 那行改的 |
| 2026-12-14 | （發現）busybox 在映像裡是 setuid 4755 | [fakeroot](common/fakeroot.md)「意外發現」 | ✅；BusyBox 放棄權限的機制待驗證 |
| 2026-12-14 | inittab 哪幾行是 sysinit、哪幾行是 respawn？（Claude 代做） | [Init 系統](common/init-system.md)「上游 inittab 逐行」 | ✅ 1–12 sysinit、13–14 respawn、15–17 shutdown |
| 2026-12-14 | 主機上直接執行 busybox 會出現什麼錯誤？（Claude 代做） | [binfmt_misc 與 qemu-user](common/binfmt-qemu-user.md) | ⚠️ Claude 更正：不是 Exec format error，主機有 qemu |
| 2026-12-14 | 新的 daemon 取 S30 還是 S60？（Claude 代做） | [Init 系統](common/init-system.md)「靠檔名排順序」 | ✅ S60；檔名順序的限制 |
| 2026-12-14 | dialout 是幹嘛用的？（L3 準備） | [tty 與 console](common/tty-and-console.md)「dialout」 | 解釋：serial port 的存取群組；對照 disk 群組 |
| 2026-12-16 | **Claude 更正**：系統碟不一定是 `nvme2n1`，重開機後變 `nvme1n1` | [SD 卡裝置名稱](common/sd-card-device-names.md)「nvme 的編號也會變」 | 已更正講義 L3 |
| 2026-12-16 | ARM 開機不是通常從實體 0x00000000 開始嗎？ | [MCU 用位址，Linux 用名字](common/mcu-vs-linux-boot-addressing.md)「ARM 一定從實體位址 0x0 開機嗎？」 | ⚠️ Cortex-M 是；Cortex-A 由 RVBAR 決定；Pi 5 的 0x0 放 BL31；log 的 CPU 0x0 是編號 |
| 2026-12-16 | 寫整顆 `sda` 時，dd 會自己挑第一個分割區燒入映像嗎？ | [`sdcard.img` 怎麼組出來](common/sdcard-image-assembly.md)「為什麼燒到整顆」 | ❌ dd 不看分割表，從 byte 0 依序抄；分割區位置由映像的 MBR 決定 |
| 2026-12-14 | BusyBox init 是什麼 init system？ | [BusyBox](common/busybox.md)、[Init 系統](common/init-system.md)「BusyBox init 怎麼運作」 | ✅ |
| 2026-12-14 | **Claude 更正**：交叉編譯器叫 `aarch64-linux-gcc`，不是 `aarch64-buildroot-linux-gnu-gcc` | [交叉編譯](common/cross-compilation.md)、[output 目錄](common/buildroot-output-dirs.md) | 已更正筆記與講義 |
| 2026-12-12 | **Claude 更正**：Buildroot 的 Pi 5 kernel 是 4K page，不是 16K | [MMU](common/mmu.md)「Page 大小」 | 已更正 `docs/m0-buildroot.md` |

## 共同觀念（[common/](common/)）

| 觀念 | 一句話 | 用在 |
|---|---|---|
| [嵌入式 Linux 的四大件](common/embedded-linux-components.md) | toolchain、bootloader、kernel、rootfs，除錯先判斷是哪一件 | M0 L0、L3 |
| [Root filesystem（rootfs）](common/rootfs.md) | 掛在 `/` 的檔案系統，kernel 以外的整個系統 | M0 L0、L2–L5；M5 |
| [MCU 用位址，Linux 用名字](common/mcu-vs-linux-boot-addressing.md) | MCU 跳到固定位址；Linux 靠分割表、檔案系統、路徑找下一階段 | M0 L0、L2、L5；M1、M3、M5 |
| [Linux 的三層位址](common/virtual-vs-physical-address.md) | 虛擬記憶體、實體記憶體、儲存區塊：誰管、看得到嗎、改得到嗎 | M0 L0、L2；M2 |
| [Init 系統](common/init-system.md) | kernel 交棒後的第一個程式（PID 1）；上游 BusyBox init，我們用 systemd | M0 L2、L3、L4；M3、M5 |
| [BusyBox](common/busybox.md) | 一個約 800 KB 的執行檔，用 symlink 和 argv[0] 扮演幾百個指令，包括 init | M0 L2、L3、L4 |
| [Exit status](common/exit-status.md) | 0 成功、非 0 失敗；`&&`、`\|\|`、`set -e` 都靠它；diff 是 0／1／2 | M0 L2、L3、L5；M3 |
| [fakeroot](common/fakeroot.md) | 不是 root 也能做出擁有者是 root 的映像；修正發生在打包 rootfs.ext4 時 | M0 L2、L5 |
| [Buildroot 的 output 目錄](common/buildroot-output-dirs.md) | host 在主機跑、target 是 rootfs 內容、kernel 在 images | M0 L2、L4、L5；M3 |
| [`sdcard.img` 怎麼組出來](common/sdcard-image-assembly.md) | rpi-firmware 選項 → post-image.sh → genimage.cfg → genimage | M0 L2、L5；M5 |
| [tty 與 console](common/tty-and-console.md) | `ttyAMA10` 的名字拆解；console 是 kernel 輸出，getty 是登入程式 | M0 L2、L3、L4、L5；M1、M2 |
| [MMU](common/mmu.md) | CPU 裡把虛擬位址翻成實體位址、並檢查權限的硬體；MCU 只有 MPU | M0 L0、L3；M2 |
| [交叉編譯](common/cross-compilation.md) | host 與 target、tuple、sysroot | M0 L0、L2；M2、M3 |
| [binfmt_misc 與 qemu-user](common/binfmt-qemu-user.md) | kernel 把 aarch64 程式交給 qemu 模擬；要用 `QEMU_LD_PREFIX` 指到 target/ | M0 L2；M3 |
| [映像式系統 vs 套件管理](common/image-based-system.md) | Buildroot 和 apt 差在系統內容「何時、何處」決定 | M0 L0、L4；M5 |
| [Pi 5 的開機鏈](common/pi5-boot-chain.md) | BootROM → EEPROM bootloader → config.txt → kernel → init | M0 L0、L3、L5；M5 |
| [SD 卡裝置名稱](common/sd-card-device-names.md) | USB 讀卡機是 `/dev/sdX`，Pi 5 上是 `/dev/mmcblk0` | M0 L3、L5、L6 |

## 怎麼寫

- **每上一課，就建一個課程資料夾** `notes/<里程碑>/<lN-主題>/`，裡面的 `README.md` 是課程筆記（從 [_lesson-template.md](_lesson-template.md) 開始）：這課做了什麼、學到什麼、觀念連結、自我檢查問答與訂正。
- **觀念筆記一個觀念一個檔案**，從 [_template.md](_template.md) 開始：
  - 只在一課用到 → 放在那一課的資料夾。
  - 兩課以上用到 → 放 `common/`。原本在課程資料夾的觀念，第二次被用到時搬到 `common/`，並更新所有連結。
  - 已經有同一個觀念的筆記，就擴充它，不要另開新檔。
- **互相連結**：課程筆記列出它用到的觀念；觀念筆記底部的「相關 → 用在哪幾課」連回課程筆記；課程筆記之間用上一課／下一課串起來；講義 `docs/mN-guide.md` 的每一課連到對應的課程筆記。
- **索引**：更新本頁的課程表與共同觀念表。
- **圖文並茂**：每篇筆記（觀念筆記和課程筆記）都要**有圖也有詳細文字**。圖用 Mermaid（或 ASCII）畫出流程、分層、對應關係，讓人一眼看懂結構；文字負責解釋「為什麼」與細節，並且要說明圖中的每個部分。圖後面加一句話點出重點。不放截圖，終端機輸出貼成文字區塊。
- 檔名、資料夾名用英文 kebab-case；內容用繁體中文，指令、路徑、專有名詞保留原文。

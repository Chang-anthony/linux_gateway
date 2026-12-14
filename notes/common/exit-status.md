# Exit status：`&&`、`||`、`set -e` 靠的都是它

> 來源：[M0 L2](../m0/l2-upstream-build/README.md) 驗證 ③：`diff … && echo 相同`。2026-12-14。

## 重點

- 每個程式結束時都會回傳一個 **0～255 的數字**給呼叫它的 shell，叫 exit status（結束狀態），用 `echo $?` 查看上一個指令的值。
- **0 代表成功，非 0 代表失敗或其他狀況**；非 0 的數字各有意義，要看該程式的說明。
- `diff` 的慣例：**0 = 相同、1 = 有差異、2 = 出錯**（例如檔案不存在）。
- `A && B`：A 回傳 0 才執行 B。`A || B`：A 回傳非 0 才執行 B。`set -e`：任何指令回傳非 0，腳本就立刻停止。
- 被訊號殺掉的程式，exit status 是 **128 + 訊號編號**：segfault 是 128 + 11（SIGSEGV）= 139。

## 為什麼

```mermaid
flowchart LR
    D["diff A B"] --> Q{"exit status？"}
    Q -->|"0：相同"| E["&& 後面的 echo 相同<br/>會執行"]
    Q -->|"1：有差異"| P["印出差異<br/>&& 後面不執行"]
    Q -->|"2：出錯"| X["印出錯誤訊息<br/>&& 後面不執行"]
```

shell 不看程式印了什麼，只看它回傳的數字；`&&` 和 `||` 就是依這個數字決定要不要繼續。

### 和 MCU 的對照

這跟 C 語言的 `main()` 回傳值是同一件事：`return 0;` 或 `exit(1);` 的那個數字，就是 shell 看到的 `$?`。在 MCU 上 `main()` 通常永遠不會結束，所以這個概念比較少用到；在 Linux 上，每個指令結束都會回報一次「成功還是失敗」，腳本靠它決定下一步。

### 為什麼 0 是成功

成功只有一種，失敗卻有很多種原因。用 0 表示成功，就能把 1～255 留給不同的失敗原因。`diff` 就是一個例子：1 和 2 是不同的情況，「有差異」不等於「出錯」。

### 在專案裡會用到的地方

| 地方 | 怎麼用 exit status |
|---|---|
| L2 `diff … && echo 相同` | diff 回傳 0 才印「相同」 |
| L2 `post-image.sh` 開頭的 `set -e`、結尾的 `exit $?` | 任何一步失敗就停下，並把 genimage 的結果回傳給 Buildroot |
| Buildroot 本身 | 任何 package 的某一步回傳非 0，整個建置就停止，印出 `make: *** … Error` |
| L5 自己寫 `post-build.sh` | 也要加 `set -e`，否則中間失敗了，建置還是會繼續，產生一個有問題的映像 |
| systemd 管理自己的服務（例如 M3 `ota-tool`） | `Restart=on-failure`：服務以非 0 結束時才重新啟動 |

### 實測

```text
# 2026-12-14 在主機上
$ diff buildroot/board/raspberrypi/config_5.txt output-upstream/images/rpi-firmware/config.txt; echo $?
0                        ← 完全相同
$ diff buildroot/board/raspberrypi/genimage.cfg.in output-upstream/images/genimage.cfg > /dev/null; echo $?
1                        ← 有差異（genimage.cfg 是由範本產生的，不是複製的）
$ diff /nonexistent x; echo $?
2                        ← 出錯
$ python3 -c "import ctypes; ctypes.string_at(0)"; echo $?
139                      ← 128 + 11（SIGSEGV），見 MMU 筆記
```

## 驗證

| 要驗證的說法 | 怎麼驗證 | 狀態 |
|---|---|---|
| diff：0 相同、1 不同、2 出錯 | 上面三個例子；`man diff` 的 EXIT STATUS 段落 | ✅ 2026-12-14（Claude） |
| `&&` 只在前一個回傳 0 時執行 | `false && echo 不會出現`、`true && echo 會出現` | 待 Anthony |
| `set -e` 遇到錯誤就停止 | `bash -c 'set -e; false; echo 不會出現'` | 待 Anthony |

## 相關

**用在哪幾課**

- [M0 L2 純上游建置](../m0/l2-upstream-build/README.md)：驗證 ③
- 之後：M0 L3 `dd` 是否成功；M0 L5 寫 `post-build.sh`；M3 起 systemd 的 `Restart=on-failure`

**相關觀念**

- [MMU](mmu.md)：segfault 的 exit status 139
- [`sdcard.img` 怎麼組出來](sdcard-image-assembly.md)：`post-image.sh` 的 `set -e`

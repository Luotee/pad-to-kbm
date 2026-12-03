# PadToKBM 手把轉鍵鼠

**繁體中文** | [English](README.en.md)

**把手把變成鍵盤和滑鼠：只吃鍵鼠的遊戲，也能拿手把玩。**

<p align="center">
  <img src="docs/images/readme/board.png" width="820"
       alt="按鍵設定畫面：中間是手把，每顆按鈕的格子用紅線連到它，下方是鍵盤、滑鼠和巨集方塊">
</p>
<p align="center"><sub>按鍵設定畫面：把鍵盤、滑鼠或巨集方塊拖到按鈕的格子上就綁好了。按下的按鈕和它送出的鍵會亮起來。</sub></p>

PadToKBM（舊名 DualSense Mapper）是一個 Windows 小程式：一個約 11 MB 的 `PadToKBM.exe`，不用安裝、不附驅動。
支援 **DualSense（PS5）、Switch Pro、Switch 2 Pro、Xbox Nano** 四種手把，每支各自一套按鍵設定。
最初是為了讓我太太在筆電上用手把玩 MapleStory Worlds Artale 而寫的。

目前版本見 [CHANGELOG.md](CHANGELOG.md)。

---

## 它幫你解決什麼

| 麻煩 | PadToKBM 怎麼處理 |
|---|---|
| 遊戲只吃鍵盤滑鼠，不認手把 | 手把按鍵送出鍵盤按鍵、滑鼠按鍵和滾輪；搖桿、十字鍵或 DualSense 的觸控板可以當滑鼠游標 |
| 改設定檔綁鍵很麻煩 | 用拖的：方塊拖到格子就綁好，格子拖到另一格就交換，拖出去就清掉；可以復原／重做 |
| 按鍵不夠用 | **快捷頁**：按住 L2／ZL（或 R2／ZR）時，十字鍵和四顆面鍵換成另一組 8 個鍵 |
| 一鍵連發、固定招式要按很多下 | **巨集**：錄一串按下／放開，可以循環；每一步的延遲都是「最短～最長」的範圍 |
| 怕被當成腳本或外掛 | 所有按鍵時間都帶隨機，沒有固定節拍；只用 Windows 一般的按鍵輸入，不注入、不改遊戲 |
| 鍵卡住放不開 | 手把斷線、關掉程式、程式當掉時，按著的鍵都會放開 |
| 有時想直接用手把玩 | 右上角每支手把各自選「關｜鍵鼠｜Xbox｜手把」：手把就是程式不送東西、遊戲直接用手把；Xbox 是讓遊戲看到一支 Xbox 手把（Switch 2 Pro 只能選 Xbox；Xbox Nano 的 Xbox 和手把是同一個選項，都是讓遊戲把它當 Xbox 手把用） |

---

## 三步開始

**1. 下載**：到 [最新版本](https://github.com/Luotee/pad-to-kbm/releases/latest) 下載 `PadToKBM.exe`，放進一個你可以寫入的資料夾（例如 `下載\PadToKBM\`）。

**2. 配對手把（藍牙）**

| 手把 | 怎麼配對 |
|---|---|
| DualSense | 同時按住 PS 鍵和 Create 鍵到燈條閃爍，再到 Windows「藍牙與裝置」加入 |
| Switch Pro | 按住頂端的配對鍵到燈號跑動，再到 Windows「藍牙與裝置」加入 |
| Switch 2 Pro | **不要**在 Windows 裡配對。開著 PadToKBM，第一次按住手把上的小 SYNC 鍵；之後按任一鍵就會連上 |
| Xbox Nano | 按住配對鍵到 Xbox 鍵快速閃爍，再到 Windows「藍牙與裝置」加入 |

**3. 雙擊 `PadToKBM.exe`**：視窗打開後按手把試試，對應的鍵會送到目前在前景的程式。
第一次執行會在 exe 旁邊寫一份設定檔 `padtokbm.json`；整個資料夾可以直接搬到別台電腦用。

---

## 介面一覽

<table>
  <tr>
    <td width="50%"><img src="docs/images/readme/quickslots.png" alt="Switch 2 Pro 按住 ZL：快捷頁的 F3 格子和鍵盤的 F3 亮起"></td>
    <td width="50%"><img src="docs/images/readme/capture.png" alt="Switch 2 Pro 的「−」格子變藍，在等你按鍵"></td>
  </tr>
  <tr>
    <td><sub><b>快捷頁。</b>按住 ZL 時，十字鍵和面鍵改用這一頁（這裡 ← 送出 F3）。每個扳機都能切換「快捷頁」或「單鍵」。</sub></td>
    <td><sub><b>按一下就綁。</b>點格子，再按鍵盤或滑鼠（中鍵、右鍵、滾輪），或點下方的方塊。再點一次格子取消。</sub></td>
  </tr>
  <tr>
    <td><img src="docs/images/readme/macro-editor.png" alt="巨集編輯：按下／放開的鍵帽，每步下面有最短～最長的延遲"></td>
    <td><img src="docs/images/readme/settings.png" alt="設定視窗的一般分頁：設定檔路徑、開啟按鈕、事件紀錄開關和最近六筆事件"></td>
  </tr>
  <tr>
    <td><sub><b>巨集。</b>點鍵盤的鍵加步驟，拖曳排順序，拖出去刪除。</sub></td>
    <td><sub><b>設定</b>（齒輪）：設定檔與最近的事件（每筆標出是哪顆按鈕或哪個巨集送的）、搖桿校正、觸控板、按鍵時間，按「儲存」才套用。</sub></td>
  </tr>
  <tr>
    <td><img src="docs/images/readme/lightbar.png" alt="燈條下拉選了自訂：鍵鼠時是彩虹，非鍵鼠時是天藍色呼吸"></td>
    <td><img src="docs/images/readme/lightbar-picker.png" alt="自訂顏色小窗：色相和飽和兩條色帶、預覽色塊和色碼"></td>
  </tr>
  <tr>
    <td><sub><b>燈條</b>（DualSense）。選「自訂」後，鍵鼠時和非鍵鼠時各設一種效果：關燈、固定、呼吸或彩虹。切到手把或關，燈跟著換。</sub></td>
    <td><sub><b>自訂顏色。</b>點「＋」，拖色相和飽和兩條色帶，或直接打色碼。</sub></td>
  </tr>
  <tr>
    <td><img src="docs/images/readme/xbox-nano.png" alt="Xbox Nano 分頁：按住 Xbox 鍵，Xbox 格子和鍵盤的 F12 亮起；Share 格子是灰的"></td>
    <td><img src="docs/images/readme/known-pads.png" alt="設定的記住的手把分頁：DualSense 藍牙 23:D2，Xbox Nano 藍牙 F9:A8 連線中"></td>
  </tr>
  <tr>
    <td><sub><b>Xbox Nano。</b>Xbox 鍵也能綁（這裡送 F12）；Share 鍵不會送給電腦，格子是灰的。四支手把的圖都照實物描的。</sub></td>
    <td><sub><b>記住的手把。</b>藏過的手把會留在這裡，藍牙手把附上位址末四碼；連線中的不能刪。</sub></td>
  </tr>
</table>

<p><img src="docs/images/readme/battery.png" width="404" alt="手把分頁：DualSense 和 Xbox Nano 顯示三格綠色電池，Switch 2 Pro 是綠燈；滑鼠移到 DualSense 上，灰色說明牌寫 80%"></p>
<p><sub><b>電量。</b>連上的 DualSense、Switch Pro、Xbox Nano 在分頁上顯示電池（綠／黃／紅），充電時閃電一明一暗，滑鼠移上去看百分比。Xbox Nano 的充電閃電要透過它的配件通道（見下方 Xbox Nano 的說明）。</sub></p>

<sub>截圖用的是示範設定，可用 <code>scripts/readme-shots.mjs</code> 重新產生。</sub>

---

## 常見問題

### 遊戲只認 Xbox 手把，或讀 DualSense／Switch Pro 讀得不好？

右上角切到「Xbox」，遊戲會看到一支虛擬 Xbox 手把。這要兩個驅動：
[ViGEmBus 1.22.0](https://github.com/nefarius/ViGEmBus/releases/tag/v1.22.0) 產生虛擬手把，
[HidHide 1.5.230](https://github.com/nefarius/HidHide/releases/tag/v1.5.230.0) 把實體手把藏起來，免得遊戲同時讀到兩支。
缺哪個，選 Xbox 時會跳提示，按一下就下載官方安裝程式、核對後執行（要系統管理員權限）。

Switch 2 Pro 只需要 ViGEmBus。Xbox Nano 如果裝了微軟的 Xbox 無線驅動程式，遊戲本來就讀得到，兩個都不用裝。
遊戲的震動目前不會轉給手把。

### 畫面要我「再連一次」？

手把要在連上之前先藏好，所以得重連一次：按分頁上的電源鍵斷開，再按 PS／HOME 鍵（Xbox Nano 按 Xbox 鍵）連回來；用 USB 線連著的話，拔掉再插。
之後先開 PadToKBM 再開手把，就不會再問。

Xbox Nano 的電源鍵如果是灰的（裝了微軟的 Xbox 驅動時常見），改成長按 Xbox 鍵約 6 秒關機。

### Switch 2 Pro 連上了，遊戲卻沒反應？

先看右上角是不是選到「關」。Windows 認不得 Switch 2 Pro，所以「手把」不能選，要嘛用「鍵鼠」，要嘛用「Xbox」。
建議用 Windows 11：Windows 10 的藍牙會把它限制在約 17 Hz。

### Xbox Nano 按 Xbox 鍵會跳出 Xbox Game Bar？

那是 Windows 自己的功能。到「設定 → 遊戲 → Game Bar」關掉「允許您的控制器開啟 Game Bar」（Windows 10 叫「使用控制器上的這個按鈕開啟 Xbox Game Bar」）。

### 想讓遊戲或 Steam 控制燈條？

「燈條」選「原廠燈」，PadToKBM 就不碰燈。從別的選項切回來後，要重連手把燈才會恢復。

### 支援 USB、DualSense Edge、其他 Xbox 手把或 macOS 嗎？

目前不支援：只走藍牙，Windows 限定；Xbox 手把只支援 Xbox Nano。macOS 版還在計畫中；那之前 macOS 可以用 [`legacy-python/`](legacy-python/README.md) 的舊版 Python 程式（只支援 DualSense）。

---

## 開發者資訊

<details>
<summary><b>建置、測試、目錄</b></summary>

| 目錄 | 內容 |
|---|---|
| `rust/` | 主程式（Rust + Tauri）；前端在 `rust/web/` |
| `scripts/` | `verify.sh`（發版前驗證）、截圖、字型與 icon 產生器 |
| `legacy-python/` | 2025 年 5 月的 Python 原型，凍結不改 |

```bash
cd rust
cargo test                               # Linux 開發機需要 pkg-config + libudev-dev
WEBVIEW2_STATIC=true cargo xwin build --release \
  --target x86_64-pc-windows-msvc --features gui   # → PadToKBM.exe
cd .. && scripts/verify.sh               # 四層驗證：linux / windows-tests / gui-smoke / web
```

命令列參數（主要給除錯用）：`--config PATH`、`--validate`、`--dry-run`（只印出要送的鍵，不真的按）、`--list-buttons`、`--verbose`、`--cli`（舊的主控台模式）、`--no-pause`。

設定檔裡每支手把的 `buttons` 都要列滿按鍵 id 0～32；各 id 對應的按鈕見 [`rust/config.example.json`](rust/config.example.json) 的 `label`。
貢獻規則與不能破壞的設計原則見 [CLAUDE.md](CLAUDE.md)。

</details>

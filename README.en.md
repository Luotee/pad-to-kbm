# PadToKBM 手把轉鍵鼠

[繁體中文](README.md) | **English**

**Turn a gamepad into a keyboard and mouse: play keyboard-and-mouse-only games with a controller.**

<p align="center">
  <img src="docs/images/readme/board.png" width="820"
       alt="The key-binding board: the controller in the middle, every button's slot joined to it by a red line, a keyboard, a mouse and macro tiles below">
</p>
<p align="center"><sub>The key-binding board: drag a key, mouse button or macro tile onto a button's slot to bind it. The pressed button and the key it sends light up.</sub></p>

PadToKBM (formerly DualSense Mapper) is a small Windows app: one ~11 MB `PadToKBM.exe`, no installer, no bundled driver.
It supports **DualSense (PS5), Switch Pro, Switch 2 Pro and Xbox Nano**, each with its own set of bindings.
It was first written so my wife could play MapleStory Worlds Artale with a controller on a laptop.

The app's interface is in Traditional Chinese; the labels quoted below (「…」) are what you see on screen.
For the current version see [CHANGELOG.md](CHANGELOG.md).

---

## What it solves

| Problem | What PadToKBM does |
|---|---|
| The game only takes keyboard and mouse | Controller buttons send keys, mouse buttons and the wheel; a stick, the D-pad or the DualSense touchpad can move the mouse cursor |
| Editing a config file to bind keys is a pain | Drag: a tile onto a slot binds it, a slot onto another swaps them, a slot dragged out is cleared; undo / redo |
| Not enough buttons | **Quick pages** (快捷頁): while L2 / ZL (or R2 / ZR) is held, the D-pad and the four face buttons become another set of 8 keys |
| Rapid fire or a combo takes many presses | **Macros** (巨集): record presses and releases, optionally looping; every step's delay is a min–max range |
| Afraid of looking like a script or a cheat | Every key timing is randomized, no fixed rhythm; only ordinary Windows key input, no injection, no game changes |
| Stuck keys | Keys held when the controller drops, the app closes or crashes are released |
| Sometimes you want to play with the controller itself | Top right, per controller: 「關｜鍵鼠｜Xbox｜手把」 (off / keyboard-mouse / Xbox / controller). 手把 means the app sends nothing and the game uses the controller; Xbox makes the game see an Xbox controller (the Switch 2 Pro can only pick Xbox; on the Xbox Nano, Xbox and 手把 are one option, and both let the game use it as an Xbox controller) |

---

## Three steps

**1. Download** `PadToKBM.exe` from the [latest release](https://github.com/Luotee/pad-to-kbm/releases/latest) into a folder you can write to (for example `Downloads\PadToKBM\`).

**2. Pair the controller (Bluetooth)**

| Controller | How to pair |
|---|---|
| DualSense | Hold PS and Create until the light bar flashes, then add it in Windows "Bluetooth & devices" |
| Switch Pro | Hold the sync button on top until the lights run, then add it in Windows "Bluetooth & devices" |
| Switch 2 Pro | Do **not** pair it in Windows. With PadToKBM running, hold the small SYNC button the first time; afterwards any button reconnects |
| Xbox Nano | Hold the pair button until the Xbox button flashes fast, then add it in Windows "Bluetooth & devices" |

**3. Double-click `PadToKBM.exe`**: once the window is open, press buttons; the keys go to the program in the foreground.
The first run writes a config file `padtokbm.json` next to the exe; the whole folder can be moved to another PC.

---

## A look around

<table>
  <tr>
    <td width="50%"><img src="docs/images/readme/quickslots.png" alt="Switch 2 Pro with ZL held: the quick page's F3 slot and the keyboard's F3 light up"></td>
    <td width="50%"><img src="docs/images/readme/capture.png" alt="The Switch 2 Pro − slot turns blue while it waits for a key"></td>
  </tr>
  <tr>
    <td><sub><b>Quick pages.</b> While ZL is held, the D-pad and face buttons use this page (here ← sends F3). Each trigger switches between 快捷頁 (page) and 單鍵 (one key).</sub></td>
    <td><sub><b>Click to bind.</b> Click a slot, then press a key or a mouse button (middle, right, wheel), or click a tile below. Click the slot again to cancel.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/images/readme/macro-editor.png" alt="Macro editor: pressed / released keycaps with a min–max delay under each step"></td>
    <td><img src="docs/images/readme/settings.png" alt="Settings window, 一般 (General) tab: config file path, open buttons, event log switch and the last six events"></td>
  </tr>
  <tr>
    <td><sub><b>Macros.</b> Click keys on the keyboard to add steps, drag to reorder, drag out to delete.</sub></td>
    <td><sub><b>Settings</b> (gear): config file and recent events (each names the button or macro that sent it), stick calibration, touchpad, key timing; applied with 儲存 (Save).</sub></td>
  </tr>
  <tr>
    <td><img src="docs/images/readme/lightbar.png" alt="The light bar drop-down set to custom: rainbow in keyboard-mouse mode, a sky-blue breathe otherwise"></td>
    <td><img src="docs/images/readme/lightbar-picker.png" alt="The custom colour window: hue and saturation strips, a preview swatch and the colour code"></td>
  </tr>
  <tr>
    <td><sub><b>Light bar</b> (DualSense). With 自訂 (custom), set one effect for keyboard-mouse mode and one for the rest: off, solid, breathe or rainbow. Switching to 手把 or 關 changes the light with it.</sub></td>
    <td><sub><b>Custom colours.</b> Click ＋ and drag the hue and saturation strips, or type a colour code.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/images/readme/xbox-nano.png" alt="The Xbox Nano tab: with the Xbox button held, the Xbox slot and the keyboard's F12 light up; the Share slot is grey"></td>
    <td><img src="docs/images/readme/known-pads.png" alt="Settings, the remembered-controllers tab: DualSense Bluetooth 23:D2, Xbox Nano Bluetooth F9:A8 connected"></td>
  </tr>
  <tr>
    <td><sub><b>Xbox Nano.</b> The Xbox button can be bound too (here it sends F12); Share never reaches the computer, so its slot is grey. All four controller drawings are traced from the real thing.</sub></td>
    <td><sub><b>Remembered controllers.</b> Controllers you have hidden stay listed here, Bluetooth ones with the last four digits of their address; a connected one cannot be removed.</sub></td>
  </tr>
</table>

<p><img src="docs/images/readme/battery.png" width="404" alt="The pad tabs: DualSense and Xbox Nano show a three-bar green battery, the Switch 2 Pro a green lamp; hovering the DualSense shows a grey plate reading 80%"></p>
<p><sub><b>Battery.</b> A connected DualSense, Switch Pro or Xbox Nano shows its battery in its tab (green / yellow / red), a bolt that fades in and out while it charges, and the percentage on hover. The Xbox Nano's charging bolt comes through its companion channel (see the Xbox Nano notes below).</sub></p>

<sub>Screenshots use a demo config and can be regenerated with <code>scripts/readme-shots.mjs</code>.</sub>

---

## FAQ

### The game only accepts an Xbox controller, or reads the DualSense / Switch Pro badly?

Pick 「Xbox」 at the top right and the game sees a virtual Xbox controller. That takes two drivers:
[ViGEmBus 1.22.0](https://github.com/nefarius/ViGEmBus/releases/tag/v1.22.0) makes the virtual controller and
[HidHide 1.5.230](https://github.com/nefarius/HidHide/releases/tag/v1.5.230.0) hides the real one, so the game does not read both.
If one is missing, picking Xbox shows a prompt; one click downloads the official installer, checks it and runs it (it asks for administrator rights).

The Switch 2 Pro needs only ViGEmBus. With Microsoft's Xbox Wireless driver installed, games already read the Xbox Nano, so it needs neither.
Game rumble is not passed to the controller yet.

### The app asks me to 「再連一次」 (reconnect once)?

A controller has to be hidden before it connects, so it has to reconnect once: press the power button on its tab to disconnect, then press PS / HOME (the Xbox button on the Xbox Nano) to connect again; if it is on a USB cable, unplug it and plug it back in.
From then on, start PadToKBM before turning the controller on and it will not ask again.

If the Xbox Nano's power button is grey (common with Microsoft's Xbox driver installed), hold the Xbox button for about 6 seconds to turn it off instead.

### The Switch 2 Pro is connected but the game does nothing?

First check that the top right is not on 「關」 (off). Windows does not recognise the Switch 2 Pro, so 「手把」 cannot be picked: use 「鍵鼠」 (keyboard-mouse) or 「Xbox」.
Windows 11 is recommended: Windows 10's Bluetooth limits it to about 17 Hz.

### The Xbox Nano's Xbox button opens the Xbox Game Bar?

That is Windows itself. In Settings → Gaming → Game Bar, turn off "Allow your controller to open Game Bar" (Windows 10: "Open Xbox Game Bar using this button on a controller").

### I want the game or Steam to control the light bar?

Set 「燈條」 (light bar) to 「原廠燈」 (stock) and PadToKBM leaves the light alone. After switching back to it from another option, reconnect the controller for the light to return.

### USB, DualSense Edge, other Xbox controllers or macOS?

Not yet: Bluetooth only, Windows only; of the Xbox controllers only the Xbox Nano. A macOS build is planned; until then macOS can use the old Python program in [`legacy-python/`](legacy-python/README.md) (DualSense only).

---

## For developers

<details>
<summary><b>Build, test, layout</b></summary>

| Folder | Contents |
|---|---|
| `rust/` | The app (Rust + Tauri); the frontend is in `rust/web/` |
| `scripts/` | `verify.sh` (pre-release verification), screenshots, font and icon generators |
| `legacy-python/` | The May 2025 Python prototype, frozen |

```bash
cd rust
cargo test                               # a Linux dev host needs pkg-config + libudev-dev
WEBVIEW2_STATIC=true cargo xwin build --release \
  --target x86_64-pc-windows-msvc --features gui   # → PadToKBM.exe
cd .. && scripts/verify.sh               # four layers: linux / windows-tests / gui-smoke / web
```

Command-line flags (mainly for debugging): `--config PATH`, `--validate`, `--dry-run` (print the keys it would send, press nothing), `--list-buttons`, `--verbose`, `--cli` (the old console mode), `--no-pause`.

Every controller's `buttons` table in the config must list button ids 0–32; which button each id is: see `label` in [`rust/config.example.json`](rust/config.example.json).
Contribution rules and the design rules that must not break: [CLAUDE.md](CLAUDE.md).

</details>

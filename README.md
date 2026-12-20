<div align="center">

<img width="1344" height="765" alt="0" src="https://github.com/user-attachments/assets/96f4c170-4f98-4648-8083-354f759ed7b8" />


Yakuza 0 VR (Y0VR)

![version](https://img.shields.io/badge/version-1.0.6--alpha-b8141e) ![xr](https://img.shields.io/badge/OpenXR-any%20headset-b0802c)

</div>

> **Alpha.** Built on the Yakuza: Like a Dragon VR mod's systems and the GOTGVR framework. Send your log with every report.

---

## 📦 Install

1. Copy **`winmm.dll`** and **`y0vr_config.txt`** from the `mod` folder into the game's folder (the one with the game's program file).
   - Steam: `...\steamapps\common\Yakuza 0\media`
   - Microsoft Store / Game Pass: turn on **Mods** for the game in the Xbox app and use the folder it opens.
   - `winmm.dll` loads with the game, before it touches graphics, and leaves `dxgi.dll` free for ReShade.
     If `winmm.dll` can't be used, `mod\other loaders` has the same mod as `dxgi.dll` and `version.dll` — use exactly one.
2. Start your VR software, then the game as usual.
3. **VR is right from the first launch.** Before the game reads its settings, Y0VR asks your VR runtime for the headset's
   resolution and writes it into the game's `graphics.ini` (your old values are kept in `Y0VR\graphics_ini_original.txt`).
4. **First time in gameplay: walk around for a few seconds.** The game's camera code only exists once it has run; Y0VR
   finds it then (the log says `CAMERA FOUND`) and remembers it, so later starts are instant.

The game always runs **windowed** — Y0VR ignores its fullscreen switch and sets Windowed in `graphics.ini`.
**Uninstall:** delete `winmm.dll` (or the other loader you used), `y0vr_config.txt` and the `Y0VR` folder.

---

## ✨ Features

- **Native stereo** (the only 3D method): the game renders every eye itself — left and right in turn, each from its own
  place with that eye's own off-centre view, at exactly the headset's per-eye resolution. The game's lighting projection
  follows the same view, so shadows, lights and the HUD stay right. Nothing is rebuilt, guessed or rendered wider. No world hold, so the game's audio plays normally.
- **Head (2D)** and **Flat virtual screen** — `F8` cycles them.
- **The headset's exact per-eye resolution and field of view** (3420x2668 on a Pimax Dream Air), any headset, from the
  first start, even above the desktop's size: the game's resolution filter is opened. If a setup still refuses it, the
  next start fits the shape inside the desktop.
- **Depth of field off** in gameplay and cutscenes (blur fights the 3D) — VR panel → Screen.
- **Edge fill** — no black void round the view: each eye image carries a rim-repeat margin, so even at a low frame rate,
  when the headset turns a late frame to your head, you see the picture's own edges and corners, not black.
- **Head and position tracking** on every camera (free roam, fights, cutscenes), with real roll.
- **HUD and menus scaled** towards the centre of the view with the game's own UI scale (`game_ui_scale`, 0.80), then
  shown in each eye at your size, depth and height; hide HUD (`F7`). The sun's glow and lens flare stay in the 3D
  (never shrunk with the HUD) or can be switched off (VR panel → Screen).
- **First person** (`End`) on the player's real head bone (Kiryu and Majima), in free roam and in fights; eye height and offsets in the VR panel (Camera).
  The game's own first-person look mode works in VR too.
- **Comfort:** level horizon, stable world, snap turns, camera offsets, steady combat camera.
- **Works with other VR layers** — OpenXR Toolkit and other OpenXR add-ons load as usual (VR panel → Advanced to turn them off).
- **Any build, any store** — nothing depends on fixed addresses: the camera is found by what it holds.
- **In-headset VR panel** in the game's own gold-and-lacquer style; every setting, gamepad / keyboard / mouse.

<p align="center"><img src="docs/vr_panel_view.png" width="49%"> <img src="docs/vr_panel_hotkeys.png" width="49%"></p>

---

## 🎮 Controls

| Keyboard | Gamepad | Action |
|---|---|---|
| `Insert` | hold `L3 + R3` | VR panel |
| `F9` / `Numpad 5` | – | Recenter |
| `End` | – | First person on / off |
| `F8` | – | Next 3D method |
| `F7` | – | Hide / show HUD |
| `F6` | – | Flat screen on / off |
| `Home` | – | This menu is flat on / off |
| `F11` | – | Swap eyes |
| `Delete` | – | Screenshot (left eye) |

Change any key on the VR panel's **Hotkeys** tab. Settings live in `y0vr_config.txt` (delete it for the defaults).

---

## ⚠️ Before playing

- **Motion smoothing off** (Oculus ASW, SteamVR Motion Smoothing, Virtual Desktop SSW).
- **No other camera mods** at the same time (head-tracking, freecam, IGCS).
- **No FOV cropping** in your VR software (Oculus Debug Tool FOV, OpenXR Toolkit FOV).

## ❓ Problems?

- **No picture in the headset:** start your VR software first and make it the active OpenXR runtime.
- **Flat screen only, log says the camera was not found:** play into gameplay (not the title menu) for half a minute;
  still nothing — send `Y0VR\y0vr.log`.
- **Black, cropped or doubled picture:** VR panel → Advanced → OpenXR layers off.
- **Game pauses when the headset takes focus:** VR panel → Advanced → Window → Keep running without focus.
- **Pad does not open the panel:** turn Steam Input off for the game, or press `Insert`.
- **Too slow:** each eye is a full game frame — lower VR panel → View → VR resolution, or the game's shadow quality.
- **A glow or lens flare floating in front of you:** VR panel → Screen → Sun glow → Off.
- **Black edge flashes when turning:** raise **Screen → Edge fill margin** (0.15), or Advanced → Frames queued ahead: 1.
- **Pause menu / title in 3D:** press `Home` while it is up.
- **Wrong HUD place or size:** VR panel → HUD; the game's own HUD size is `game_ui_scale` in `y0vr_config.txt` (next start).
- **Picture smaller than the headset's resolution:** the desktop limits it — set a larger desktop resolution with
  NVIDIA DSR / AMD VSR (e.g. 5120x2880) and start again.
- **Reports:** VR panel → View → **Make a report folder**, zip it and send it. Press **Mark an issue** the moment
  something goes wrong. Search `Y0VR\y0vr.log` for `SETUP` first.

---

## 🛠️ For modders

`NOTES.md` is the exe report: sections, imports, the camera site and its registers, the camera object, the pause switch,
patterns, `graphics.ini` keys and the design of each part. Source and build: `source` (see `source/BUILD.md`).
`source/tools/verify_signatures.py` checks the hints, patterns and keys against any build of the game.

## 🙏 Credits

| Who | What |
|---|---|
| **mark-mon** | The VR framework: XrBridge OpenXR host, vrkit VR panel, proxy loader; GOTGVR framework documents |
| **LADVR** | The systems this mod is built on: camera core, HUD layer, panel, pacing, setup checks |
| **etra0 / yakuza-freecam** | The Yakuza 0 camera site and the pause switch |
| **Yakuza 0 Head-Tracking** | Camera register layout, the register probe |
| **Fronkln / LADFreecam** | The Old Engine camera manager and camera object layout |
| **The Shippori Mincho Project Authors, Vernon Adams, Kinuta Font Factory** | Shippori Mincho, Oswald, Anton, Yuji Syuku (SIL OFL 1.1) |
| **Tsuda Kageyu · Omar Cornut · Khronos Group · NVIDIA** | MinHook · Dear ImGui · OpenXR SDK · NVAPI (VRS definitions) |

<sub>Yakuza 0 is a trademark of SEGA / RGG Studio. Unofficial fan mod; no game files included. You need your own copy of the game.</sub>

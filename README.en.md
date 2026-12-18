# Biohazard 7 — Resident Evil 7 on Android (Mali build)

*[Versão em português](README.md)*

`Version 1.0.1` · `Mali-G57 / Helio G99 tested` · `Adreno untested`

**Version 1.0.1** (versionCode 73) — fixed, more readable launcher icon on top of 1.0.0, the first public release of Biohazard 7.

Play the **PC version of Resident Evil 7: Biohazard (Windows, DirectX 11)**
on Android.

## Contents

- [Game version](#game-version)
- [Who this build is for](#who-this-build-is-for)
- [Performance — no promises](#performance--no-promises)
- [Requirements](#requirements)
- [What works / what does not work](#what-works--what-does-not-work)
- [Installation](#installation)
- [Saves](#saves)
- [Controls and interface](#controls-and-interface)
- [Videos (cutscenes)](#videos-cutscenes)
- [Presets by phone (Mali)](#presets-by-phone-mali)
- [Known issues (honest list)](#known-issues-honest-list)
- [FAQ](#faq)
- [Troubleshooting](#troubleshooting)
- [How to report a bug](#how-to-report-a-bug)
- [Roadmap](#roadmap)
- [Credits and licenses](#credits-and-licenses)

## Game version

> **What this is — and what it is not**
> - The version used is the **PC Windows, DirectX 11 non-RT** one (no ray
>   tracing), with an **x86_64** executable (`re7.exe`). The installation /
>   game-files folder used is **approximately 15 GB** — that PC version, at
>   roughly that size, is the one you need.
> - **It is not a native port.** The PC game runs through **x86_64 → ARM64
>   code translation** (JIT) + **DXVK** translating Direct3D 11 → Vulkan,
>   with a compatibility runtime providing the Windows functions the game needs.
> - **It is not the Xbox, PlayStation, Switch, or iOS version.** Files from
>   those platforms **do not work** here — only the PC version above.
> - **It does not include the game.** No RE7 files ship in the APK or in this
>   repo, and there is **no game download link** here. You need **your own
>   legal PC copy** (the **DirectX 11 non-RT** branch) and you supply its files.
> - Unofficial fan project, not affiliated with Capcom.

## Who this build is for

This build focuses on **Mali GPUs**. It has been genuinely tested on one device:

- **Mali-G57 / Helio G99, 8 GB RAM** — real gameplay proven (5.7–13.4 minute
  sessions, no crashes, on build 6.0.4).

**Version caveat:** the proven gameplay session was on build **6.0.4**. The
**1.0.1** APK linked below does **not yet have an equivalent proven
session** on the tested device.

**Adreno:** it may work (the Turnip driver is included as an option), but it
has **never been tested** in this build. No promises. Other Mali devices,
Immortalis and Xclipse are also untested.

## Performance — no promises

On the tested device with the **Mid-range phone** preset: **30 fps in light areas,
16–22 fps sustained in heavy areas, with dips to ~9.6 fps**. The bottleneck is the CPU (code translation),
not the GPU. Do not expect a stable 30 fps throughout, and expect the device
to **heat up** in long sessions. RAM is tight (11–13% free on an 8 GB device).

## Requirements

- Android **10 or newer** (minSdk 29), **ARM64** processor.
- A Vulkan-capable GPU. Tested: Mali-G57.
- **8 GB RAM recommended** (that's the tested device; less is untested).
- Free space: allow **~15 GB** for the game files (approximate size of the
  PC installation/folder used) **plus** room for caches (the APK ships an
  embedded ~283 MB JIT cache, so it is large).
- Your PC copy of RE7 (~15 GB) on the **DirectX 11 non-RT** branch (`re7.exe`,
  `re_chunk_000.pak`, and the matching game files/patches).

## What works / what does not work

### Works (proven on the Helio G99)

- Real gameplay in 5.7–13.4 minute sessions, no crashes (build 6.0.4; the
  linked 1.0.1 package does not yet have an equivalent proven session).
- Steam Deck-style Quick Menu during gameplay.
- Saves (see [Saves](#saves)).
- Game audio.
- HUD with an FPS counter.
- Launcher with an animated background and music.

### Does not work / limitations

- **One specific effect fails to compile** (PanVK driver `kfail470` panic on
  a shader; the driver disables that path for the rest of the session).
- **Videos without a converted `.mp4` may not show** (see
  [Videos](#videos-cutscenes)).
- The game has **not been played to completion / fully tested** in this
  build; untested sections may have bugs.
- **Adreno untested** (as are other Mali/Immortalis/Xclipse devices).
- Heavy-area FPS: **16–22 sustained, dips to ~9.6** on the tested device.
- **Tight RAM** and **device heating** in long sessions.

## Installation

1. Download the **APK** from the [1.0.1 build artifact (temporary link)](https://github.com/lucasfrasco104-rgb/project-biohazard/actions/runs/50360698024/artifacts/17256406338) and install it.
   It is a temporary build artifact; do not count on it staying up forever.
   Downloading a GitHub Actions artifact may require a GitHub login.
2. Open the app and import **your** game files: **Choose Folder** or
   **Choose Data Pack (ZIP)** — the folder/ZIP containing `re7.exe`,
   `re_chunk_000.pak`, and the rest of your PC DirectX 11 non-RT copy's files.
   - Under the hood the files normally live in
     `Android/data/ch.plum.re7recomp/files/game` (may be on the SD card;
     the in-app Help shows the exact target).
3. Pick the preset for your phone (table below) and tap **Play**. In 1.0.1,
   the profile button on the main screen **can freeze when switching
   presets** (see [Known issues](#known-issues-honest-list)); if
   **Settings → Graphics** is available in your build, prefer adjusting
   there. The first launch
   may take longer while caches are prepared — do not close the app midway
   thinking it froze.

## Saves

Saves live in `Android/media/ch.plum.re7recomp/saves`.

**PC** saves and **Winlator** saves are in the **expected format** for
this build, but they must be **renamed as shown** when placed in that
folder. Note: **loading a save that came from Winlator has not been
confirmed** in testing yet — treat it as an attempt, not a guarantee:

| Original name (PC / Winlator) | Name in this build |
|---|---|
| `data000.bin` | `win64_save_data000.bin` |
| `data00-1.bin` | `win64_save_data00-1.bin` |
| `data001slot.bin` | `win64_save_data001slot.bin` |
| `data002slot.bin` | `win64_save_data002slot.bin` |

**Back up before replacing** any save already there — if something goes
wrong, you can go back without losing progress.

## Controls and interface

What is proven in this build:

- **Steam Deck-style Quick Menu** during gameplay.
- **HUD with an FPS counter** (on or off depending on the preset).
- **Launcher with an animated background and music.**

This README does not document a specific controller/gamepad/touch mapping
beyond that — use the controls the app/game itself presents on screen and in
the Quick Menu, without assuming a mapping from another version/platform.

## Videos (cutscenes)

Game videos play from converted `.mp4` files in
`Android/data/ch.plum.re7recomp/files/user/videos_mp4/`. The app writes a
list of missing ones to
`Android/data/ch.plum.re7recomp/files/user/videos_mp4_faltantes.txt` —
without the matching mp4, that video may not show.

To fill them in: convert the videos from **your own** copy of the game to
`.mp4` and rename each one as listed (expected names in `<hash>.mp4` or
`<size>.mp4` format, exactly as they appear in
`videos_mp4_faltantes.txt`), placing them in the `videos_mp4/` folder.

## Presets by phone (Mali)

**Warning (1.0.1):** the profile button on the main screen, which cycles
**Low-end phone → Mid-range phone → High-end phone → Custom**, **can freeze
when switching presets** — the cycle can get stuck (see
[Known issues](#known-issues-honest-list)). If **Settings → Graphics** is
available in your build, prefer adjusting there; the preset guide is also
on that screen, inside the app.

| Preset | Suggested processors | What it applies |
|---|---|---|
| **Low-end phone** | Helio G85/G88, Dimensity 700/810 | Low graphics, 960 wide, interlaced on, 30 fps cap, VRAM 1800, 2 shader threads, HUD off, thermal-adaptive cap on |
| **Mid-range phone** | **Helio G99 (tested)**, Dimensity 1080/1100 | Config used in the proven G99 session (build 6.0.4): Low graphics, 960×432 (on the tested screen), interlaced on, 30 fps cap, VRAM 1800, 3 shader threads, HUD on |
| **High-end phone** | Dimensity 1300/8100/8200 or stronger | Balanced graphics, 1280 wide, interlaced auto, 48 fps cap, VRAM 3072, 3 shader threads, HUD on — higher quality, **no FPS promise** |

Made for **Mali** GPUs. Only the **Helio G99 was actually tested**; other
Mali chips and **Adreno may work but are untested**. No per-chip FPS is
promised — the chip suggestions are a starting point, not a guarantee.

- **DXVK 3.2.1** (default) + **PanVK FristOneRR v4.0.1 driver** (Auto
  default on Mali) in all three presets, with automatic fallback to
  DXVK 2.6.9 + PanVK faux123 rc17 if loading fails (that fallback path
  has not yet been exercised by a real failure on the tested device).
- Every other option stays available: DXVK 1.9.2 / 2.6.9 / 1.10.3-async /
  3.2.1 and Auto / Turnip / System / FristOneRR / faux123 / custom drivers.

### Experimental toggles

- **Workers on Big Cores (experimental)** — lets game workers also use the
  big cores, below the main thread. Applies from the next game start. It is
  **on by default** (that is how the proven 6.0.4 session ran); if you had
  already chosen something else before, **your saved choice wins over the
  default**. Neither the mechanism nor an FPS gain has **A/B-test proof**
  (the proven session ran with it on, with no off baseline) — test the same
  scene on and off before concluding.
- **CPU Cores** (Auto → 6 → 4 → 8) — how many cores the game may use. Auto
  lets the system decide. The value 4 has not been tested yet.

## Known issues (honest list)

- **Preset-switch button can freeze (1.0.0 and 1.0.1):** cycling presets with the
  profile button on the main screen can get stuck. If
  **Settings → Graphics** is available in your build, adjust there instead
  of repeatedly cycling with the button.
- **16–22 fps sustained in heavy areas, dips to ~9.6** on the tested
  device; CPU-bound.
- **One specific effect fails to compile** (PanVK driver `kfail470` panic on
  a shader; the driver disables that path for the rest of the session. In
  the proven session the game kept running — no guarantee for every area).
- **Tight RAM** and possible audio stutter in heavy areas.
- **Missing videos** without converted `.mp4` files (see above).
- **Device heating** in long sessions, with performance dropping as it warms up.
- The game has **not been played to completion** in this build; bugs in
  untested sections are possible.
- Adreno and other devices: **untested**.

## FAQ

**Is this a native port?**
No. It is the PC Windows version (DirectX 11 non-RT, x86_64) running through
x86_64 → ARM64 translation (JIT) + DXVK (Direct3D 11 → Vulkan).

**Does the Xbox / PlayStation / Switch / iOS version work?**
No. Files from those platforms do not work. Only the PC Windows DirectX 11
non-RT version.

**Is the game included? Is there a game download link?**
No and no. No RE7 files ship in the APK or this repo. You supply the files
from your own legal PC copy.

**Does it run on Adreno?**
It has not been tested. The Turnip driver is included as an option, so it may
work, but with no promise at all.

**How many FPS will I get?**
The only proven numbers are on the Helio G99/Mali-G57: 30 fps in light areas,
16–22 sustained in heavy areas, dips to ~9.6. For any other chip, no FPS is
promised.

**Does it need root?**
No, not for the steps described here: installation is a normal APK install
+ importing your own files through the app, and those steps **do not ask
for root**.

**Why does it heat up and why is RAM tight?**
Because the phone is translating x86_64 code to ARM64 and Direct3D 11 to
Vulkan in real time, on top of running the game. The proven bottleneck is the
CPU, RAM had 11–13% free on the tested 8 GB device, and long sessions heat
the device up and drag performance down.

**Does a Winlator (or PC) save work?**
It is the expected format, renamed as in the table under [Saves](#saves) —
but loading a save that came from Winlator has not been confirmed in
testing yet, so it is not a guarantee. Back up before replacing anything.

**I get a black screen. Now what?**
See [Troubleshooting](#troubleshooting): check your files, go back to the
mid-range preset config (without repeatedly cycling the preset button,
which can freeze in 1.0.1 — use Settings → Graphics if available) and the
default driver/DXVK before changing anything else.

## Troubleshooting

### Black screen

1. Check that the imported files are the complete **PC Windows DirectX 11
   non-RT** version — `re7.exe`, `re_chunk_000.pak`, and the rest. Files from
   another platform or the ray-tracing branch do not work.
2. Go back to the **Mid-range phone** preset config (the one used in the
   proven G99 session) and test again before customizing — without
   repeatedly cycling the preset button on the main screen, which can
   freeze in 1.0.1; if **Settings → Graphics** is available, adjust there.
3. Leave the **driver on Auto** and the presets' **default DXVK**.
4. Do not flip flags/experimental options you do not understand trying to
   "fix" it — return to the defaults first.
5. On first launch, wait: preparing caches takes time and can look frozen.

### Low FPS

- Use the **Low-end phone** preset config, even if your chip looks like it
  can take more — adjust via **Settings → Graphics**, if that screen is
  available in your build, instead of relying only on the preset button on
  the main screen (which can freeze when switching in 1.0.1).
- Close other apps before playing (RAM is tight).
- Let the phone cool down; heat drags performance down.
- Unplug the charger while playing if it is heating the device up.
- Remember: 16–22 fps in heavy areas is the proven behavior on the G99, not
  necessarily a fault with your device.

### Old icon on the home screen

If the old icon/name keeps showing after updating, that is the Android
launcher's cache: remove the home-screen shortcut and add the app again.

### FPS counter

The HUD counter is a measurement, not a promise. Always compare the **same
scene/section** when testing presets or experimental toggles — light sections
and heavy areas give very different numbers, and that is how it is on the
tested device too.

## How to report a bug

Open an issue in this repo:
[github.com/lucasfrasco104-rgb/RE7-Mali-Android/issues](https://github.com/lucasfrasco104-rgb/RE7-Mali-Android/issues)

Include, so it can be reproduced:

- Device, chip (SoC), GPU, RAM, and Android version.
- App version (e.g. 1.0.0).
- Preset used (and any non-default option: DXVK, driver, experimental toggles).
- The part of the game where it happens and what you did up to that point.
- Log/diagnostic exported by the app, if available in your case.

**Do not send game files or a personal save** in the issue.

## Roadmap

No dates and no promises — this is direction, not a commitment:

- Test on Adreno and other Mali devices.
- Fix the effect that fails to compile (`kfail470`) via the driver.
- Improve the videos experience (missing `.mp4` files).
- Stability and FPS, within the honest limit of code translation.
- Publish the cover image in this repo and generate builds (CI) here,
  instead of relying on a temporary build artifact.

## Credits and licenses

- **Upstream:** [XHYN-PH/project-biohazard](https://github.com/XHYN-PH/project-biohazard),
  based on the original Android runtime by [zwaetschge](https://github.com/zwaetschge).
  This repo is a Mali-focused fork.
- **DXVK** (doitsujin and contributors; DXVK Native by Joshua Ashton;
  2.6.9 is Digger1955's dxvk-gplall fork) — zlib/libpng.
- **Mesa / PanVK / Turnip** — MIT. PanVK driver builds by **faux123** (rc17)
  and **FristOneRR** (v4.0.1); Turnip via Mesa/AdrenoToolsDrivers.
- Cranelift (Apache-2.0 with LLVM Exception), iced-x86 (MIT), SDL3 (zlib),
  libadrenotools (BSD-2), stb (MIT/Unlicense).
- This project's code: **MIT** (see `LICENSE`). Full details in
  `THIRD_PARTY_NOTICES.md`.
- Resident Evil is a trademark of Capcom. Unofficial fan project, no
  affiliation. You must legally own the game to use this.

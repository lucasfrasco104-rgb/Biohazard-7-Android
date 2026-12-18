# Biohazard 7 — Resident Evil 7 on Android (Mali build)

![Biohazard 7](assets/capa.webp)

*[Versão em português](README.md)*

**Version 1.0.0** — first public release of Biohazard 7 (versionCode 72).

Play the **PC version of Resident Evil 7: Biohazard (Windows, DirectX 11)**
on Android.

> **What this is — and what it is not**
> - **It is not a native port.** The PC game runs through **x86_64 → ARM64
>   code translation** (JIT) + **DXVK** translating Direct3D 11 → Vulkan,
>   with a compatibility runtime providing the Windows functions the game needs.
> - **It does not include the game.** No RE7 files ship in the APK or in this
>   repo. You need **your own legal PC copy** (the **DirectX 11 non-RT**
>   branch, no ray tracing) and you supply its files.
> - Unofficial fan project, not affiliated with Capcom.

## Who this build is for

This build focuses on **Mali GPUs**. It has been genuinely tested on one device:

- **Mali-G57 / Helio G99, 8 GB RAM** — real gameplay proven (5.7–13.4 minute
  sessions, no crashes, on build 6.0.4).

**Adreno:** it may work (the Turnip driver is included as an option), but it
has **never been tested** in this build. No promises. Other Mali devices,
Immortalis and Xclipse are also untested.

## Performance — no promises

On the tested device with the recommended preset: **30 fps in light areas,
16–22 fps sustained in heavy areas, with dips to ~9.6 fps**. The bottleneck is the CPU (code translation),
not the GPU. Do not expect a stable 30 fps throughout, and expect the device
to **heat up** in long sessions. RAM is tight (11–13% free on an 8 GB device).

## Requirements

- Android **10 or newer** (minSdk 29), **ARM64** processor.
- A Vulkan-capable GPU. Tested: Mali-G57.
- **8 GB RAM recommended** (that's the tested device; less is untested).
- Free space for the game files (approx. 13 GB) + caches (the APK ships an
  embedded ~283 MB JIT cache, so it is large).
- Your PC copy of RE7 on the **DirectX 11 non-RT** branch (`re7.exe`,
  `re_chunk_000.pak`, and the matching game files/patches).

## Installation

1. Download the **APK** from the [1.0.0 build artifact (temporary, expires in 30 days; official release coming)](https://github.com/lucasfrasco104-rgb/project-biohazard/actions/runs/50355457964/artifacts/17253689707) and install it.
2. Open the app and import **your** game files: **Choose Folder** or
   **Choose Data Pack (ZIP)** — the folder/ZIP containing `re7.exe`,
   `re_chunk_000.pak`, and the rest of the game files.
   - Under the hood the files normally live in
     `Android/data/ch.plum.re7recomp/files/game` (may be on the SD card;
     the in-app Help shows the exact target).
3. Pick the preset for your phone (table below; tap the profile button on
   the main screen to switch) and tap **Play**. The first launch
   may take longer while caches are prepared.

### Saves

Saves live in `Android/media/ch.plum.re7recomp/saves`, named
`win64_save_data000.bin`. If you have a compatible PC save, that is the file
to place there.

### Videos (cutscenes)

Game videos play from converted `.mp4` files in
`Android/data/ch.plum.re7recomp/files/user/videos_mp4/`. The app writes a
list of missing ones to
`Android/data/ch.plum.re7recomp/files/user/videos_mp4_faltantes.txt` —
without the matching mp4, that video may not show. The expected names
(`<hash>.mp4` or `<size>.mp4`) are the ones listed in that file.

## Presets by phone (Mali)

Tap the profile button on the main screen to cycle:
**Low-end phone → Mid-range phone → High-end phone → Custom**.
The same guide is in Settings → Graphics inside the app.

| Preset | Suggested processors | What it applies |
|---|---|---|
| **Low-end phone** | Helio G85/G88, Dimensity 700/810 | Low graphics, 960 wide, interlaced on, 30 fps cap, VRAM 1800, 2 shader threads, HUD off, thermal-adaptive cap on |
| **Mid-range phone** | **Helio G99 (tested)**, Dimensity 1080/1100 | Proven G99 config: Low graphics, 960×432 (on the tested screen), interlaced on, 30 fps cap, VRAM 1800, 3 shader threads, HUD on |
| **High-end phone** | Dimensity 1300/8100/8200 or stronger | Balanced graphics, 1280 wide, interlaced auto, 48 fps cap, VRAM 3072, 3 shader threads, HUD on — higher quality, **no FPS promise** |

Made for **Mali** GPUs. Only the **Helio G99 was actually tested**; other
Mali chips and **Adreno may work but are untested**. No per-chip FPS is
promised.

- **DXVK 3.2.1** (default) + **PanVK FristOneRR v4.0.1 driver** (Auto
  default on Mali) in all three presets, with automatic fallback to
  DXVK 2.6.9 + PanVK faux123 rc17 if loading fails (that fallback path
  has not yet been exercised by a real failure on the tested device).
- Every other option stays available: DXVK 1.9.2 / 2.6.9 / 1.10.3-async /
  3.2.1 and Auto / Turnip / System / FristOneRR / faux123 / custom drivers.

### Experimental toggles

- **Workers on Big Cores (experimental)** — lets game workers also use the
  big cores, below the main thread. Applies from the next game start. The
  mechanism works, but an **FPS gain has not been proven** — test the same
  scene on and off.
- **CPU Cores** (Auto → 6 → 4 → 8) — how many cores the game may use. Auto
  lets the system decide. The value 4 has not been tested yet.

The game includes a **Steam Deck-style Quick Menu** during gameplay, and the
launcher has an animated background with music.

## Known issues (honest list)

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


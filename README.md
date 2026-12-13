# Zoooom! (unofficial GD 2.2091 port)

Zoom while paused, rewritten for **Geometry Dash 2.2091 / Geode v6**.

This is an independent reimplementation based on the observable behaviour of Zoooom! v1.4.0.
The original source was not available, so none of its code is included. If you plan to publish
this, check with the original author (Bobby Shmurner) first.

## What's included (Windows)

- Scroll wheel zooms in/out around the mouse cursor while the pause menu is open
- Middle-click + drag pans while zoomed in
- `Home` (rebindable in the mod's settings) toggles the pause menu
- Settings: Zoom Speed, Toggle Menu keybind, Auto Hide Menu, Auto Show Menu, Alt Disables Zoom
- Zoom is always reset when the pause menu closes (resume, restart, practice toggle, quit, level end)

## Not included yet

- macOS (middle-click panning needs an Objective-C hook)
- Android / iOS (the magnifying-glass button and pinch-to-zoom mode)
- The Smooth Scroll compatibility tweak from the original

## Building

This was written without being able to compile it, so expect that the first build might need a
small fix. Send the compiler output back and it can be corrected quickly.

### Option A: GitHub Actions (nothing to install)

1. Create a new GitHub repository and upload everything in this folder (keep `.github/` intact).
2. Open the **Actions** tab and run **Build Zoooom!** (it also runs on every push).
3. When it finishes, download the **Build Output** artifact. It contains `unofficial.zoooom.geode`.
4. Copy that file into `Geometry Dash/geode/mods/` and start the game.

If the workflow fails on the `sdk:` line, change `v6.0.0` to `latest` or `nightly` in
`.github/workflows/build.yml`.

### Option B: Local build

1. Install the Geode CLI (v4.0.0 or newer) and the Geode SDK v6.0.0, plus Visual Studio Build
   Tools with the C++ workload. See https://docs.geode-sdk.org/getting-started/
2. Run `geode build` in this folder.
3. Copy the resulting `.geode` into `Geometry Dash/geode/mods/`.

## Things most likely to need adjusting

These are the spots that depend on Geode v6 / 2.2091 details I could not verify:

1. `CCMouseDispatcher::dispatchScrollMSG(float y, float x)`: signature taken from the 1.4.0 build.
2. `PauseLayer::customSetup`: the 2.209 pause menu was redesigned; this hook existed in 2.2081.
3. `listenForKeybindSettingPresses`: callback signature taken from the Geode docs.
4. Zoom direction: if scrolling up zooms out, set `kScrollDirection` to `1.f` in `src/main.cpp`.

## Notes

- Remove the old `bobby_shmurner.zoom` mod from `geode/mods/` if it is still there; it targets
  an older Geode and will not load.
- This mod uses a different ID (`unofficial.zoooom`), so it won't clash with the original once
  its author publishes a 2.2091 build. Settings from the old mod won't carry over.

# Installing GRID Legends on Apple Vision Pro

GridLegendsVisionPro plays your own Mac App Store copy of GRID Legends in a floating window on Apple Vision Pro with a game controller. The game's own Apple-silicon code runs on the headset, with no streaming or emulation. It's built on [VXpro](https://github.com/Ag3497120/VXpro), which does the same for Cyberpunk 2077.

## Requirements

- An Apple-silicon Mac with Xcode 26 or later (with the visionOS SDK), Python 3, and XcodeGen, zstd and vgmstream (`brew install xcodegen zstd vgmstream`)
- Apple Vision Pro on visionOS 26.0 or later, in Developer Mode, paired with Xcode, with about 40 GB free
- A **paid** Apple Developer Program team, signed in to Xcode. The app needs the Increased Memory Limit and Extended Virtual Addressing entitlements, which a free personal team can't add
- Your own copy of GRID Legends from the Mac App Store, installed on the Mac (see Game files)
- A game controller (tested with an Xbox Wireless Controller)

## Game files

You need to supply your own game files, legally obtained from a copy you own. This repository contains none.

- GRID Legends from the Mac App Store, installed on the Mac. The tools read it from `/Applications/GRIDLegends.app`; if yours is somewhere else, pass `--game <path>` to `prepare`.
- The tools only read the App Store app. Your game files, the App Store receipt the game checks at start-up, the icon and the splash stay on your Mac and headset, and nothing of the game goes into git.

## Build

Start from a checkout of this repository, with submodules (VXpro is in `third_party/VXpro`). Pair the headset with Xcode first (Window > Devices and Simulators): `prepare` looks for it.

1. Prepare the build with your 10-character Apple Developer team ID:

   ```sh
   python3 tools/vxmac_grid.py prepare --team YOUR_TEAM_ID
   ```

   It uses the first paired Apple Vision Pro it finds (pass `--device <id>` to pick another) and the bundle ID `com.<your team id>.gridhost` (pass `--bundle-id <id>` to choose your own). Both are saved in `build/grid/config.json`.
2. Build the app for playing:

   ```sh
   python3 tools/vxmac_grid.py build --quiet
   ```

   `--quiet` is the optimised build with no logging. A plain `build` adds logs, snapshots and frame checks for finding problems, and stutters every second or two.

## Install on Apple Vision Pro

1. Install the app (it shows as "GRID Legends" on the headset):

   ```sh
   python3 tools/vxmac_grid.py install
   ```

2. Copy the game's data (about 34 GB) into the app. Keep the headset awake and charging until it finishes; if it stops, run it again and it resumes.

   ```sh
   python3 tools/vxmac_grid.py copy
   ```

3. Open GRID Legends from the headset's home view, or start it from the Mac:

   ```sh
   python3 tools/vxmac_grid.py launch
   ```

**Never uninstall the app on the headset**: that deletes the copied game data and your saves. To update, keep the same team and bundle ID and run `build --quiet` and `install` again.

## Controls and known issues

- A game controller through the GameController framework: sticks, triggers and buttons, with rumble on the controller's haptics (`launch --env GL_RUMBLE=0` turns rumble off).
- The game plays in a window you can move and resize, at 1280x720 and 60 fps on Feral's Low preset. It's a flat picture: stereo 3D was tried and set aside.
- Higher graphics presets can run out of the app's ~8 GB of memory while a race loads, so stay on Low. `python3 tools/vxmac_grid.py pref --show <text>` shows Feral's settings on the headset.
- A car's fender can blink briefly. The Mac game does the same on Low.
- The visionOS Simulator only gets as far as the game's window opening, so test on the headset.

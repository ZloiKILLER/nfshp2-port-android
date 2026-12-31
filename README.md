# Need for Speed: Hot Pursuit 2 — Android port

A static recompilation of the PlayStation 2 game for Android: the game's own code, translated to C++, on a native Vulkan renderer,
with touch controls, a launcher, profiles and settings. Ported by ZloiKILLER. The Windows version is
[nfshp2-port-win](https://github.com/ZloiKILLER/nfshp2-port-win).

This repository has the releases and the license. The source code of the Android port is not published.

**The game is not included.** You need your own copy as a disc image (`.iso`) of one of these releases:

- USA, SLUS-20362
- Europe v1.00 and v2.00, SLES-50731
- Asia, SLPM-65181
- Korea, SLPM-67527
- one of the two Russian translations

## What you need

- Android 11 or newer, a 64-bit ARM phone or tablet
- Vulkan 1.1 with descriptor indexing (`VK_EXT_descriptor_indexing`)
- about 3 GB of free space

Tested on a Galaxy S23 Ultra (Snapdragon 8 Gen 2) and a Galaxy S20+ (Exynos 990). Other phones may work or not: please tell in
[Issues](https://github.com/ZloiKILLER/nfshp2-port-android/issues).

## Playing

1. Copy your disc image to the phone.
2. Download the `.apk` from [Releases](https://github.com/ZloiKILLER/nfshp2-port-android/releases) and open it. Android asks to allow
   installing from this source.
3. Start the app, open **Game data** and choose **Choose disc image**. The launcher checks the disc and puts the game's files on the phone.
   A folder works too: a copied disc, or the `data` folder of the Windows port.
4. Press **Play**.

**To update**, press **See what's new** when the launcher says that a new version is out, then **Download and install**. The launcher takes it
from the releases here, and Android asks before it installs it; the first time it also asks to allow the app to install its updates. The
launcher looks for a new version once a day. To look at once, or to switch that off, open **Advanced > Updates**.

Version 0.20 has no updater yet: install the new `.apk` over it by hand, once. Every version can be updated by hand too. The game, settings
and saves stay.

**Deleting the app deletes the game and the saves with it.** Before that, export your profiles: **Saves** in the launcher.

## What is in it

- **Touch controls** with an editor for the place, size and opacity of the buttons (Options > Controls), menus made for a finger,
  Photo Mode and replays by touch. Gamepads, keyboard and mouse work too.
- **60 FPS or the screen's own rate**, wide screens, HDR10 on screens that have it.
- **Races over Wi-Fi** for up to 8 players, phones and computers together, with computer racers if you like: Multiplayer > WiFi/LAN.
  Everybody needs the same version of the port; the Windows version has it under Multiplayer > LAN.
- **Saves from a PS2 or an emulator**: the launcher reads and writes PS2 memory cards (`.ps2`, `.mcd`, PCSX2 folder cards) and `.psu`,
  `.max` and `.cbs` files, and takes profiles of the Windows port.
- **Mods**: the launcher installs the `.hp2mod` packages of the
  [NFSHP2 Modding Tool](https://github.com/ZloiKILLER/nfshp2-moddingtool), shows what is installed and removes a mod so that the game's files
  are as they were before it. Several mods can be installed together and removed in any order, and a newer version of a mod can go in over
  the older one. Your own textures and movies go into the replace folder. Both are in **Mods**.
- **The launcher in 19 languages**: as the phone, or the one you choose in **Advanced > Languages**.

## If something goes wrong

Turn on **Debug mode** in **Advanced**, play until it happens again, then **Export logs** and send them in
[Issues](https://github.com/ZloiKILLER/nfshp2-port-android/issues) with the phone's model and a screenshot.

## Credits

- [@Romalu86](https://github.com/Romalu86) - for collaboration in development, sharing DS code.
- [@vitorinii](https://github.com/vitorinii) - for reference and collaboration on netcode.
- [@ElTioRata](https://github.com/ElTioRata) & [RockeyLol](https://discord.com/users/416609502188666881) - for helping and providing
  upscaled 2D assets in game
- [@Saryx22](https://github.com/Saryx22) - for the HDR lighting: the sun, lamps, sparks and glints lighter than white, and the fix for dark
  patches in textures of mods.
- **Silent** - the PCSX2 patches "Trigger control mappings" (the gamepad's layouts with the triggers), Speed Boost for All Cars and
  Disable Catchup.
- **spartaque12** - Reset during a chase.
- **379Felipe**, with thanks there to **Xanvier** and **nlgzrgn** - the mod "Playable traffic cars" (Options > Extras > Playable Traffic Cars).
- **[Aero_](https://github.com/AeroWidescreen)** - the gamepads' button icons, from [NFS-XtendedInput](https://github.com/xan1242/NFS-XtendedInput).
- **Jorge Jimenez** and others - SMAA. **AMD** - RCAS of FidelityFX Super Resolution 1.
- **[ps2sdk](https://github.com/ps2dev/ps2sdk)** and **psx-spx** by Martin Korth - the PlayStation's sound chip.
- **[mymc+](https://git.sr.ht/~thestr4ng3r/mymcplus)**, **Haruhiko Okumura's** LZARI and **Mark Adler's** puff.c - the formats of PS2 saves.
- **[SDL3](https://github.com/libsdl-org/SDL)** and **[Roboto Flex](https://github.com/googlefonts/roboto-flex)**.

## License

The port is licensed under the [PolyForm Strict License 1.0.0](LICENSE.md): download it and play it for your own, noncommercial use.
Changing it, publishing it, hosting it or building on it needs the author's permission, and any commercial use (including ads and
donations) a separate agreement. The details, and what the license does not cover, are at the top of [LICENSE.md](LICENSE.md).

Need for Speed and Hot Pursuit are trademarks of Electronic Arts. This project is not affiliated with Electronic Arts.

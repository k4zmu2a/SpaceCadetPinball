<!-- markdownlint-disable-file MD033 -->

# SpaceCadetPinball

## Summary

Reverse engineering of `3D Pinball for Windows - Space Cadet`, a game bundled with Windows.

# Maelstrom alpha support for SpaceCadetPinball

This source snapshot adds support for **3D Pinball for Windows 4.40.050 Alpha (Maelstrom)**. It is based on [k4zmu2a/SpaceCadetPinball at `cb9b7b8`](https://github.com/k4zmu2a/SpaceCadetPinball/tree/cb9b7b886244a27773f66b0b19fdc2998392565e) and retains the upstream [MIT license](LICENSE). The fixes below address differences in the port identified by comparison with the original alpha `PINBALL.exe`.

## What changed

| Area | Fix in the port |
| --- | --- |
| Loading and display | Recognizes the alpha's `TEST.DAT`, displays the Maelstrom artwork and window title, handles the alpha's right-aligned score fields and player score displays, and places messages in the panels even though the table has no text-box records. |
| Audio resources | Loads the original loose WAV files and supports `PINBALL.MID`. The alpha's `...` sound record is treated as a silent placeholder. |
| Plunger | Plays `SOUND111.WAV` immediately and at each 200 ms pullback step. Plays `SOUND22.WAV` on manual release and direct launch. Feeding a ball into the lane no longer plays the pullback sound; gate sounds can still play as the gates move. |
| Lamps and animations | Restores launch-lane lamps, gate indicators, rebound flashes, flipper-controlled lamp rotation, rollover timing, spinner animation scheduling, and sink arrows. Sink routing now uses the selected destination rather than always ejecting from the entry hole. |
| Skill shot and targets | Restores the skill-shot scoring sequence, bumper boosts, drop-target and stand-up target awards, multiplier decay, ramp awards, replay credits, bonus collection, and jackpot collection. |
| Hyperspace and ball handling | Implements the extra ball, ball blocker, and physical ball lock. The current port starts three-ball multiball on the fifth Hyperspace shot or on the third successful lock. Drain handling keeps the remaining balls in play and plays the drain sound for each lost ball. |

For Maelstrom, place your own unmodified `TEST.DAT`, all `SOUND*.WAV` files, and `PINBALL.MIDI` next to `bin/SpaceCadetPinball.exe`

Maelstrom from "Frosting.ver.4.40.106 Beta 2.English" aka Microsoft Plus Beta for Windows 95 are the Best version 

![ALPHAPINBALL]([/alpha.png](https://github.com/GreyMerlin85/SpaceCadetPinball-MAELSTROM/blob/master/alpha.PNG))

## How to play

Place compiled executable into a folder containing original game resources (not included).\
Supports data files from Windows and Full Tilt versions of the game.

For the Windows 4.40.050 alpha (Maelstrom), put `TEST.DAT`, `SOUND*.WAV`,
and `PINBALL.MID` together next to the executable. This mode supports the
original table, sounds, music, the skill shot, bumper boosts, drop-target and
stand-up target banks, sink routing, and the extra ball and ball blocker from Hyperspace.
The fourth Hyperspace shot enables the ball lock, and the fifth starts
three-ball multiball. Multiball also starts on the third successful lock.
See the [Maelstrom release notes](MAELSTROM_RELEASE_NOTES.md) for fixes, verification,
and known differences from the original alpha.

## Known source ports

| Platform           | Author          | URL                                                                                                        |
| ------------------ | --------------- | ---------------------------------------------------------------------------------------------------------- |
| PS Vita            | Axiom           | <https://github.com/suicvne/SpaceCadetPinball_Vita>                                                        |
| Emscripten         | alula           | <https://github.com/alula/SpaceCadetPinball> <br> Play online: <https://alula.github.io/SpaceCadetPinball> |
| Nintendo Switch    | averne          | <https://github.com/averne/SpaceCadetPinball-NX>                                                           |
| webOS TV           | mariotaku       | <https://github.com/webosbrew/SpaceCadetPinball>                                                           |
| Android (WIP)      | Iscle           | https://github.com/Iscle/SpaceCadetPinball                                                                 |
| Nintendo Wii       | MaikelChan      | https://github.com/MaikelChan/SpaceCadetPinball                                                            |
| Nintendo 3DS       | MaikelChan      | https://github.com/MaikelChan/SpaceCadetPinball/tree/3ds                                                   |
| Nintendo DS        | Headshotnoby    | https://github.com/headshot2017/3dpinball-nds                                                              |
| Nintendo Wii U     | IntriguingTiles | https://github.com/IntriguingTiles/SpaceCadetPinball-WiiU                                                  |
| PlayStation 2      | Headshotnoby    | https://github.com/headshot2017/3dpinball-ps2                                                              |
| Sega Dreamcast     | Headshotnoby    | https://github.com/headshot2017/3dpinball-dc                                                               |
| MorphOS            | BeWorld         | https://www.morphos-storage.net/?id=1688897                                                                |
| AmigaOS 4          | rjd324          | http://aminet.net/package/game/actio/spacecadetpinball-aos4                                                |
| Android (WIP)      | fexed           | https://github.com/fexed/Pinball-on-Android                                                                |

Platforms covered by this project: desktop Windows, Linux and macOS.

<br>
<br>
<br>
<br>
<br>
<br>

## Source

* `pinball.exe` from `Windows XP` (SHA-1 `2A5B525E0F631BB6107639E2A69DF15986FB0D05`) and its public PDB
* `CADET.EXE` 32bit version from `Full Tilt! Pinball` (SHA-1 `3F7B5699074B83FD713657CD94671F2156DBEDC4`)

## Tools used

`Ghidra`, `Ida`, `Visual Studio`

## What was done

* All structures were populated, globals and locals named.
* All subs were decompiled, C pseudo code was converted to compilable C++. Loose (namespace?) subs were assigned to classes.

## Compiling

Project uses `C++11` and depends on `SDL2` libs.

### On Windows

Download and unpack devel packages for `SDL2` and `SDL2_mixer`.\
Set paths to them in `CMakeLists.txt`, see suggested placement in `/Libs`.\
Compile with Visual Studio; tested with 2019.

### On Linux

Install devel packages for `SDL2` and `SDL2_mixer`.\
Compile with CMake; tested with GCC 10, Clang 11.\
To cross-compile for Windows, install a 64-bit version of mingw and its `SDL2` and `SDL2_mixer` distributions, then use the `mingwcc.cmake` toolchain.

[![Packaging status](https://repology.org/badge/tiny-repos/spacecadetpinball.svg)](https://repology.org/project/spacecadetpinball/versions) 

Some distributions provide a package in their repository. You can use those for easier dependency management and updates.

This project is available as Flatpak on [Flathub](https://flathub.org/apps/details/com.github.k4zmu2a.spacecadetpinball).

### On macOS

Install XCode (or at least Xcode Command Line Tools with `xcode-select --install`) and CMake.

**HomeBrew**

You can easily install the build artifact by using `brew`.

```sh
brew tap draftbrew/tap
brew install --no-quarantine space-cadet-pinball
```

Be aware that the flag `--no-quarantime` will disable macOS's Gatekeeper during installation.

**Manual compilation:**

* **Homebrew**: Install the `SDL2`, `SDL2_mixer` homebrew packages.
* **MacPorts**: Install the `libSDL2`, `libSDL2_mixer` macports packages.

Compile with CMake. Ensure that `CMAKE_OSX_ARCHITECTURES` variable is set for either `x86_64` Apple Intel or `arm64` for Apple Silicon.

Tested with: macOS Big Sur (Intel) with Xcode 13 & macOS Montery Beta (Apple Silicon) with Xcode 13.

**Automated compilation:**

Run the `build-mac-app.sh` script from the root of the repository. The app will be available in a DMG file named `SpaceCadetPinball-<version>-mac.dmg`.

Tested with: macOS Ventura (Apple Silicon) with Xcode Command Line Tools 14 & macOS Big Sur on GitHub Runner (Intel) with XCode 13.

## Plans

* ~~Decompile original game~~
* ~~Resizable window, scaled graphics~~
* ~~Loader for high-res sprites from CADET.DAT~~
* ~~Cross-platform port using SDL2, SDL2_mixer, ImGui~~
* Full Tilt Cadet features
* Localization support
* Maybe: Support for the other two tables - Dragon and Pirate
* Maybe: Game data editor

## On 64-bit bug that killed the game

I did not find it, decompiled game worked in x64 mode on the first try.\
It was either lost in decompilation or introduced in x64 port/not present in x86 build.\
Based on public description of the bug (no ball collision), I guess that the bug was in `TEdgeManager::TestGridBox`

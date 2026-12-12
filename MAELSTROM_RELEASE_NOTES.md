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

## Verification and remaining differences

- Built and ran the Windows x64 Release build in demo mode.
- Exercised the skill shot, target awards, lamp states, sink routing, lock and multiball, drains, and player switching with targeted debugger tests.
- Played all **28 WAVs** individually through SDL_mixer. Also verified event-driven playback for the plunger, gates, flippers, sink entry and ejection, and drain. This does not establish that every sound trigger, timing, or mix matches the original executable.
- Verified the Final Battle reward with its lamp enabled. The complete sequence for qualifying for and reaching Final Battle in normal play has not been reproduced.
- Both local copies of `TEST.DAT` retained the original SHA-256: `D138B1368260879D1468F08904C151916F6E4FCF7A71DCA975EF10E6EB30EFB3`.

## Build and run

The archive contains the full port source tree, build files, and upstream notices. It does not include compiled executables, SDL runtime DLLs, or the original alpha game files.

Follow the platform instructions in [README.md](README.md). For example, with the compiler, CMake, Ninja, SDL2, and SDL2_mixer development packages installed in MSYS2 UCRT64:

```sh
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_PREFIX_PATH="$MINGW_PREFIX" -DCMAKE_POLICY_VERSION_MINIMUM=3.5
cmake --build build --parallel
```

For Maelstrom, place your own unmodified `TEST.DAT`, all `SOUND*.WAV` files, and `PINBALL.MID` next to `bin/SpaceCadetPinball.exe`. Run with the matching SDL runtime libraries available. If another supported table is selected first, run from a separate directory containing only the Maelstrom assets alongside the executable and its runtime libraries.

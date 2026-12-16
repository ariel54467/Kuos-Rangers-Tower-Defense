# Kuo’s Rangers · Windows build

A C++ tower-defense game built with Allegro 5. Choose a roster, defend a route and compete for a place on the local scoreboard.

**Repository contents.** This checkout contains the compiled Windows game, runtime assets and generated CMake files. The original C++ source tree, `CMakeLists.txt` and `windows.cmd` are missing from the project root. Rebuilding requires the original source project.

[Run on Windows](#run-on-windows) · [How to play](#how-to-play) · [Inspect the stage data](#stage-data)

## Run on Windows

1. Download and extract the complete repository on a 64-bit Windows system.
2. Keep `allegro_monolith-5.2.dll` and the `Resource` directory next to the executable. Open PowerShell in the extracted directory so relative paths resolve there.
3. If you trust the build, launch it with `.\2024_I2P2_TowerDefense_with_answer.exe`.

If the game opens without its assets, check the working directory and confirm that the `Resource` folder was extracted. The generated build files refer to the original development environment.

## Stage data

| Stage | Grid | Enemy waves |
| --- | --- | --- |
| 1 | [map1.txt](Resource/map1.txt) | [enemy1.txt](Resource/enemy1.txt) |
| 2 | [map2.txt](Resource/map2.txt) | [enemy2.txt](Resource/enemy2.txt) |

Both maps currently use the same 10 × 30 grid. The wave files differ. During a game, press **Tab** to inspect the pathfinding values along the route.

## Features

- Start, settings, troop selection, gameplay, win, lose, and scoreboard scenes
- Five selectable troop types
- Multiple enemies and defensive turrets
- Reverse-BFS enemy pathfinding
- Freeze and missile abilities
- Economy and ability upgrades
- Adjustable BGM and sound-effect volume
- Persistent local scoreboard with player name, score, and date
- Two map and enemy-wave resource sets

## How To Play

1. Select **Play** from the main menu.
2. Choose at least one troop for your roster. You can select up to four.
3. Select **Start** to begin the stage.
4. Use the buttons along the bottom of the game screen to buy defenses and abilities.
5. Use the mouse to interact with buttons and place supported defenses.
6. Stop enemies from reaching the end of the route. Losing all lives ends the game.
7. After winning, enter a player name before returning so the score can be saved.

### Keyboard Shortcuts

| Key | Action |
| --- | --- |
| `Q` | Select/buy the machine-gun turret |
| `W` | Select/buy the laser turret |
| `E` | Select/buy the missile turret |
| `R` | Select/buy the fourth turret |
| `0`-`9` | Set the game-speed multiplier |
| `Tab` | Toggle pathfinding debug values |

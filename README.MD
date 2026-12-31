# Survival 2.0

Survival 2.0 is a top-down wave survival game built with C++20 and SFML 2.6. Fight through increasingly difficult enemy waves, move through the prison map, and survive as long as possible.

## Features

- Intro menu, pause screen, and game-over statistics
- Progressive enemy waves with queued spawning
- WASD movement and mouse aiming
- Arrow-based attacks and enemy health
- Collision detection and tile-based prison map
- Animated player sprites, enemy audio, music, and sound effects
- Window resizing with letterboxing

## Controls

| Action | Control |
| --- | --- |
| Move | `W`, `A`, `S`, `D` |
| Aim | Mouse |
| Attack | Left mouse button |
| Pause / resume | `Esc` |
| Menu navigation | Mouse |

## Requirements

- Windows
- Visual Studio with the C++ desktop development workload
- MSVC with C++20 support
- SFML 2.6.0

The Visual Studio project is currently configured to look for SFML at:

```text
C:\Projects\Lib\SFML-2.6.0
```

If SFML is installed elsewhere, update the following project settings for the Win32 x64 Debug and Release configurations:

- **C/C++ > General > Additional Include Directories**
- **Linker > General > Additional Library Directories**
- **Linker > Input > Additional Dependencies**

## Build and Run

1. Install SFML 2.6.0 for MSVC.
2. Open `Survival 2.0.slnx` in Visual Studio.
3. Select **x64** as the platform.
4. Build and run the `Survival 2.0` project in Debug or Release mode.

Run the executable from the repository's `Survival 2.0` directory (or use Visual Studio, which should set that directory as the working directory). The game loads assets and level data using paths relative to that directory.

## Project Structure

```text
Survival 2.0/
├── Assets/             Images, fonts, music, and sound effects
├── levels/             Tile and collision map CSV files
├── Survival 2.0.cpp    Main game loop
├── Player.*            Player movement and combat
├── Enemy.*             Enemy behavior
├── WaveManager.*       Wave progression and spawning
├── TileMap.*           Tile-map rendering
├── Menu.*              Intro and game-over menus
├── Pause.*             Pause menu
└── Music.* / Sound.*    Audio systems
```

## Gameplay

Wave 1 starts with one enemy. Each subsequent wave adds one enemy to the queue, while the player speed and enemy speed increase. The health reset occurs when the player first reaches Wave 6. The game ends when the player's health reaches zero, and the game-over screen reports survival time, waves survived, and enemies killed.

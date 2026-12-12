# Mazepit

A vertically scrolling maze game for the Atari 2600, in 4K. Climb out of the pit.

![Mazepit title screen](images/mazepit-title.png)

## The game

- You start at the bottom of a pit and climb through its mazes.
- Each maze has a key. Take it and the gate at the top opens to the next maze. The last maze of every pit has two keys.
- You can backtrack down through the maze you are in.
- The mazes are random every game and get longer as you go, from 5 rows up to 12.
- Every four mazes you climb out of the pit, stand in the open for a moment, and drop into the next, harder pit.
- A creature hunts you. Each pit makes it faster and more frequent, and from the third pit it climbs after you.
- Leaps take you sideways through a wall, left or right only. You get one per maze and can hold three.
- You have three lives and earn one back each time you climb out of a pit, up to three.
- Score: a point for each new row climbed, 5 for a key, 10 for a gate.
- At game over the screen shows OVER and the maze you reached.

![Climbing the last maze of a pit](images/mazepit-gameplay.png)
![Out of the pit](images/mazepit-pit-exit.png)

## Manual

The full instructions are in [manual/mazepit-manual.pdf](manual/mazepit-manual.pdf) (or read them [as a web page](manual/mazepit-manual.md)).

## Controls

| Control | Does |
|---|---|
| Joystick | Move |
| Fire | Start the game; leap during play (with left or right) |
| Reset | New game with new mazes |
| Select | New game on the same mazes |

## Running it

Download `bin/mazepit.bin` and open it in [Stella](https://stella-emu.github.io/). It is a plain 4K NTSC cartridge with no extra hardware, so it should also run from a flash cartridge. It has been tested in Stella and on a real console from a Harmony cartridge.

## Version

Build 60, 2026-12-12. Still in development.

## Feedback wanted

- **How far did you get?** Game over shows the maze you reached.
- **Did it feel fair?** Tell me about any death that felt unavoidable: which maze, where you were, and what the creature did.

## About

Designed by Robert Gremillion.

Made with AI assistance (Claude, by Anthropic). It wrote and optimized the 6502 code, designed the maze generator, and built the tools for testing, debugging, timing and fairness checks.

The source code is not part of this repository.

## License

Free to play, share and hack, not to sell: [CC BY-NC-SA 4.0](LICENSE.md). For cartridges or any other commercial use, contact Robert Gremillion first.

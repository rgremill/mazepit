# MAZEPIT

**Game Program instructions**
For the Atari 2600 Video Computer System. One player. 4K cartridge.
<!-- cover: ../images/mazepit-title.png -->

---

## The only way out is up

You are at the bottom of a pit, and the pit is full of mazes. Each one is shut by a gate, and each gate has a key lying somewhere in the halls below it. The last maze of every pit hides two. Find the key, get through the gate, and climb.

You are not alone down here. Something comes down through the halls looking for you, and the higher you get, the quicker it gets. Climb four mazes and you are out of the pit, with open sky over your head. Then the ground gives way and you are at the bottom of the next one.

How far can you climb?

---

## Getting started

1. Plug a joystick into the LEFT CONTROLLER jack.
2. Insert the cartridge and switch the console on.
3. The first maze appears with **MAZEPIT** spelled out in the walls beneath you. The score at the top blinks with the word **FIRE**.
4. Press the **red button** to start. The joystick does nothing until you do.

## Console controls

| Control | What it does |
| --- | --- |
| GAME RESET | Starts a new game with a new set of mazes. |
| GAME SELECT | Starts a new game on the same mazes you just played. Pressed first thing after switching on, it gives the same practice mazes every time. |
| DIFFICULTY switches | Not used. |
| TV TYPE | Not used. |

## Joystick controls

| Control | What it does |
| --- | --- |
| Stick up, down, left, right | Walk one space that way. Hold it to keep walking. Walls stop you. |
| Red button | Starts the game. After a game ends, starts a new one with new mazes. |
| Red button with left or right | A **leap** through the wall beside you (see Leaps). |

You walk a space at a time. Push a new direction while you are still moving and you take it at the next space. Pull straight back and you turn round at once.

---

## The screen

![The screen during a game, with its parts numbered](mazepit-screen.png)

1. **Score.**
2. **Leaps.** One dot for each leap you are holding, up to three.
3. **Lives.** One figure for each life you have left.
4. **The key.** Walk onto it to take it.
5. **You.** White, orange while you hold the first of two keys, and yellow while you carry the key that opens the gate.
6. **The creature.** Touch it and you lose a life.
7. **The floor of your maze.** Once you climb into a maze, the one below is shut. You cannot go back under this line.

The walls change colour with every new maze.

---

## Mazes, keys and gates

- **The mazes are made fresh each game.** Every maze has at least one way through, and never more than two.
- **They get taller.** The first maze is 5 rows high. Each one after it is a row taller, up to 12.
- **The gate.** The top wall of every maze is solid until you take the key. Then one or two openings appear in it.
- **Two keys in the last maze of each pit.** Mazes 4, 8, 12 and so on need two keys. Take the first and the second appears on the other side of the maze. The gate opens only when you take the second.
- **The key.** In the first few mazes it lies low, near where you come in. Later it can be anywhere, and when the gate has a single opening the key is on the far side of the maze from it.
- **Going back.** The screen scrolls with you, up and down. You can go back down through the maze you are in as often as you like, but not below its floor.

## The pits

Every four mazes make one pit.

- The fourth maze needs two keys.
- Climb through its gate and you are out. You stand in the open for a moment, and nothing can touch you.
- You get **one life back**, if you have fewer than three.
- Then you drop to the bottom of the next pit, and **MAZEPIT** is under your feet again.
- Each pit is harder than the last.

| Pit | Mazes | What changes |
| --- | --- | --- |
| 1 | 1 to 4 | The creature is slower than you. |
| 2 | 5 to 8 | It is quicker and comes more often. Most gates have a single opening. |
| 3 | 9 to 12 | It keeps up with you, and it **climbs after you**. |
| 4 and on | 13 and up | It is faster than you along a hall, and a new one is never far behind. |

![The last maze of a pit: open sky above the gate](../images/mazepit-gameplay.png)
![Out of the pit](../images/mazepit-pit-exit.png)

---

## The creature

- **One at a time.** It appears near the top of the screen, stands still for a moment and makes a low falling sound. That is your warning.
- **It works its way down.** It drops through any opening below it. Where there is none, it walks along the hall until it finds one.
- **It looks for you when it lands.** Each time it lands in a hall with no opening under it, it turns toward your side of the screen and keeps going that way until a wall turns it round. It does not look again until the next time it lands.
- **From the third pit it climbs.** If you are above it and the floor over its head is open, it comes up after you. Each creature climbs twice at most.
- **Do not dawdle.** In any pit, if you go about eight seconds without reaching a new row, the creatures start climbing after you.
- **The key hurries it.** While you carry the key that opens the gate, every creature moves faster.
- **Getting caught.** You are caught only when the two figures actually overlap. You lose a life and go back to the bottom of the maze you are in. The key goes back where it was and the gate shuts. In a two-key maze you keep the first key: you paid for it. Only the second goes back.
- **A breather.** After you lose a life, no creature arrives for about two seconds.

## Leaps

A leap carries you sideways through one wall into the next hall.

- Hold the **red button** and push **left or right** against a wall.
- Leaps go left or right only, never up or down.
- You start with one leap and earn one more for every maze you clear. You can hold three.
- Each press of the button is one leap. Let go and press again for another.
- A leap does not carry you over the creature. If it is in the hall you land in, you are caught.

---

## Scoring

| For | Points |
| --- | --- |
| Each new row climbed | 1 |
| Taking a key (each of two, in a two-key maze) | 5 |
| Passing a gate | 10 |

Rows count only the first time you reach them. Going back down costs nothing, and climbing the same rows again after losing a life scores nothing.

## Lives and the end of the game

You start with three lives and win one back each time you climb out of a pit, never more than three.

When the last life is gone the screen shows **OVER** and the number of the maze you reached. Your score stays on the screen. After a second, press the red button or GAME RESET to play again.

---

## Sounds

| Sound | Meaning |
| --- | --- |
| Soft footsteps | You, walking |
| Two rising notes | You took the key |
| Low swoop that falls and fades | A creature has arrived |
| Low ticking | A creature on the move |
| Whoosh | A leap |
| Falling buzz | A life lost |

---

## Tips from the pit

- **Listen for the swoop.** A creature stands still for a moment when it arrives. Use that moment to see where it is and where it will come down.
- **Bait it.** It turns toward your side of the screen only when it lands. Stand on one side to send it that way, then slip off to the other.
- **Read the gate first.** Once you have the key, look for the openings in the top wall before you run for them.
- **Fetch the key along your way out.** With a single opening in the gate, the key is on the far side of the maze. Plan one trip, not two.
- **In a two-key maze, look again.** The second key turns up on the other side of the maze from the first. Stop and find it before you run.
- **Keep climbing.** Standing in a corner is not safe for long. After about eight seconds the creatures come up after you.
- **Save a leap for the long halls.** A long hall with a creature in it is the most dangerous place in the pit. A leap gets you out of one.
- **Use the top of the pit.** Nothing can reach you while you stand in the open, and you drop into the next pit with a couple of seconds before anything arrives.

---

## Playing in the Stella emulator

Stella's standard keys, unless you have changed them:

| Console or joystick | Key |
| --- | --- |
| GAME SELECT | F1 |
| GAME RESET | F2 |
| Joystick | Arrow keys |
| Red button | Space |

---

## About

Build 60, 2026-12-12. Designed by Robert Gremillion.

Made with AI assistance (Claude, by Anthropic). It wrote and optimized the 6502 code, designed the maze generator, and built the tools for testing, debugging, timing and fairness checks.

Free to play, share and hack, not to sell. Licensed [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). For cartridges or other commercial use, contact Robert Gremillion.

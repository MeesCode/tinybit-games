# TinyBit games

Just the games: TinyBit cartridges (`.tb.png`) shared by the TinyBit front ends
on multiple platforms. There is no code in this repository.

Each cartridge is a PNG that contains the game's script, spritesheet and cover.
Open one in the [TinyBit](https://github.com/MeesCode/TinyBit-lib) editor to
see or change it.

| Cartridge | |
| --- | --- |
| `Asteroids.tb.png` | Asteroids |
| `Flappy_Bird.tb.png` | Flappy Bird |
| `Minesweeper.tb.png` | Minesweeper |
| `Qix.tb.png` | Qix |
| `Rocket_Ship.tb.png` | Rocket Ship |
| `Snake.tb.png` | Snake |
| `Tetris.tb.png` | Tetris |

This repository is a git submodule of:

* [TinyBit](https://github.com/MeesCode/TinyBit) (SDL2, desktop): `games/`
* [tinybit-wasm](https://github.com/MeesCode/tinybit-wasm) (browser): `editor/src/cartridges/`
* [tinybit-miyoo](https://github.com/MeesCode/tinybit-miyoo) (Miyoo Mini+, Onion OS): `games/`

To add a game, drop the `.tb.png` here, commit and push, then update the
submodule in each front end (`git submodule update --remote <path>`).

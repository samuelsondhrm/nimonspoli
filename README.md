# Nimonspoli

A Monopoly-style board game with Indonesian cities, built in C++ with SFML for 2 to 4 players.

<p align="center"><img src="docs/preview.gif" alt="A few turns on the board: a player builds a house, rolls the dice, pays rent and tax, and buys two cities" width="860"></p>

## What it does

Players roll the dice, move around the board, buy cities, and collect rent. The game ends when only one player is not bankrupt, or when the turn limit is used up (`MAX_TURN` in `config/misc.txt`, 15 by default). At the limit, the player with the most cash wins, and equal balances share the win. The game window and all messages are in Indonesian.

## Features

- New game setup: number of players, avatar, turn order, and board size (20 to 60 tiles).
- Computer players that roll, buy, bid, and build on their own.
- Streets, railroads, and utilities that you can buy, auction, mortgage, and redeem.
- Houses and hotels that raise the rent, and a festival tile that boosts it for a while.
- Chance and Community Chest cards, income and luxury tax, and jail.
- Skill cards: Move, Discount, Shield, Teleport, Lasso, and Demolition.
- Save and load games, a transaction log, and an option to set the dice by hand.

## How to build

You need a C++17 compiler, CMake 3.16+, and SFML 2.5+.

On Ubuntu, Debian, or WSL:

```sh
sudo apt install g++ cmake libsfml-dev
```

Then build the project:

```sh
cmake -S . -B build
cmake --build build
```

## How to run

Run it from the project root, because the game loads `assets/`, `config/`, and `data/` from there:

```sh
./build/nimonspoli
```

## Project structure

```text
include/ and src/
├── core/       Tiles, properties, cards, and players
├── data/       Config reader, save and load, transaction log
├── logic/      Game rules, bank, board, and auctions
└── ui/         SFML window, board, dialogs, and sidebar
assets/         Images and fonts
config/         Board data for each board size
data/           Saved games
docs/           Project report
```

Course project for IF2010 Object-Oriented Programming, ITB.

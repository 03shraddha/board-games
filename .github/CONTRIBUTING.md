# Contributing

Board Games is a set of plain HTML files. There is no build step, no package and no test suite.

## Running a game

(You can also open any `.html` file below directly in a browser.)

Each game is one self-contained file. Open it in a browser to play it. The live copy is on [GitHub Pages](https://03shraddha.github.io/board-games/).

## How the pieces fit

| File | Role |
|------|------|
| `index.html` | Home page with one card per game, each linking to a game file |
| `secret-hitler.html` | Secret Hitler, 5 to 10 players |
| `avalon.html` | The Resistance: Avalon, 5 to 10 players |
| `one-night-werewolf.html` | One Night Ultimate Werewolf, 3 to 10 players |
| `spyfall.html` | Spyfall, 3 to 8 players |
| `assets/readme/hero.png` | Screenshot of the live home page, shown at the top of the README |

Each game file holds its own markup, styles and script. No file imports another. A game loads its fonts from Google Fonts and keeps its state in the browser's local storage, so a reload resumes the game. See [docs/games.md](../docs/games.md) for the storage key of each game.

## Order of work

1. Edit the game file.
2. Open it in a browser and play one round.
3. If a player count or a one-line description changes, change it in `index.html` and in the README table too.

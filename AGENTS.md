# AGENTS.md

Board Games: four hidden-role games as static HTML files, played on one laptop. Live page: https://03shraddha.github.io/board-games/

- No build step, no dependencies, no tests. Open a file in a browser to check a change.
- Each game file is self-contained. Do not share code between files.
- Keep player counts the same in `index.html` and in the README table.
- A game saves its state in local storage. Change its key when the saved shape changes.
- Do not move or rename a game file: the README and the live page link to it by name.

Details: [.github/CONTRIBUTING.md](.github/CONTRIBUTING.md) and [docs/games.md](docs/games.md).

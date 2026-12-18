# Games

One page per game file. Read from the code in each file. Back to the [README](../README.md).

| File | Page title | Local storage key |
|------|------------|-------------------|
| `secret-hitler.html` | Secret Hitler | `secret-hitler-v3` |
| `avalon.html` | The Resistance: Avalon | `avalon-board-v1` |
| `one-night-werewolf.html` | One Night Ultimate Werewolf | `one-night-werewolf-v1` |
| `spyfall.html` | Spyfall | `spyfall-v1` |

Each game saves its state under its key and loads it on open. Avalon has an undo button that restores the previous saved step. Changing the shape of a game's saved state means changing its key, so an old save does not break the new page.

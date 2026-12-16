The gameData generator writes LEDSpicer's gameData file: players, coins, controls and buttons of every arcade
game in MAME. The file does not depend on the MAME version.

## Generating

On **gameData**:

| Field | Use |
|---|---|
| MAME version | The version whose game list is used |
| Output file | Where gameData.xml goes; its report goes next to it as `gameData-report.tsv` |

The generator also needs catver.ini from [progettosnaps](https://www.progettosnaps.net/catver/), for the same
MAME release: it tells arcade games from the rest. nplayers.ini from
[nplayers.arcadebelgium.be](https://nplayers.arcadebelgium.be) is optional: it gives each game its play mode.
Both go in a folder of that version's `categorypath` (`folders` inside the MAME directory by default); fetch them
on [[MAME versions|MAME-versions]], which also shows whether they are found.

Generate runs as a normal run (see [[Runs]]). The output path is remembered.

A catver.ini for another MAME release gives a warning: sets it does not know are left out. If a self-check
finds a line LEDSpicer would reject, no file is written and the run log says why.

## Play and start modes

Two values tell LEDSpicer how a game is played, so it knows which controls are live before MAME runs.

**Play mode** (`pm`):

| Mode | How it plays | Example |
|---|---|---|
| `sim` | Players play at the same time, each on their own controls | King of Dragons, Mario Bros. |
| `alt` | Players take turns, each on their own controls | Wonder Boy in Monster Land (upright and cocktail) |
| `shared` | Players take turns on player 1's controls on an upright cabinet; on a cocktail table it plays as `alt` | Pac-Man |

**Start mode** (`sm`):

| Mode | What the start buttons do | Example |
|---|---|---|
| `player` | One start button per player: START2 starts or joins player 2 | Most games |
| `count` | START1 starts a 1-player game, START2 a 2-player game | Pac-Man |
| `none` | No start button: the coin starts the game | Gun Fight |

A game with no play mode keeps the old behaviour: every player's controls are live. The start mode follows
the play mode unless set: `count` for `alt` and `shared`, `player` otherwise.

Where they come from:

| Value | Source |
|---|---|
| `sim`, `alt` | nplayers.ini; a clone without an entry takes its parent's. Mixed entries such as "4P alt / 2P sim" give none. |
| `shared`, `sm` | Overrides only, one game at a time after a test. Nothing in MAME or the data files tells `shared` from `alt`. |

To test a game for `shared`: in MAME, start a 2-player game on an upright cabinet, let player 1 lose a life,
and on player 2's turn try player 2's controls, then player 1's. If only player 1's controls move player 2,
the game is `shared`.

## The report

The page lists the report's reasons with their counts; click one to see its sets. Most are sets left out on
purpose (BIOS, devices, mechanical, non-arcade, no controls); a few are kept but worth a look.

## Using the file

Put gameData.xml where your LEDSpicer configuration reads it.

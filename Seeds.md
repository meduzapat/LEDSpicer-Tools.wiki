Some games only work after a setup on their first boot: a calibration, a settings menu, a flash update from
the CD, a clock to set. On a fresh NVRAM the [[Profiler]] meets that screen instead of the game and the set
ends as `found:needs_setup` (or `no_reaction`).

A **seed** is that game's NVRAM saved right after the setup, done once by hand. Every run of the set starts
from a copy of it. A seed also serves the clones on the same hardware that have none of their own (see [[Seeding]]).

## Making a seed by hand

The **Prepare** page does all of this for you, without touching MAME's own folders: see [[Seeding]].
By hand:

1. Empty MAME's NVRAM folder for the set (move it away if you want to keep it).
2. Start the game in that MAME version, normally, with a window.
3. Do the setup the game asks for. **Insert no coins** and start no game: the profiler must find 0 credits.
4. Wait until the attract mode runs, then exit MAME.
5. Copy the set's NVRAM folder into the working directory:

       cp -r ~/mame0289/nvram/<set> ~/ledspicer-work/seeds/nvram/<set>

6. If the setup also changed DIP switches or jumpers in MAME's menu, copy the set's CFG too:

       cp ~/mame0289/cfg/<set>.cfg ~/ledspicer-work/seeds/cfg/<set>.cfg

7. Profile the set again with **Run sets that already have a result**.

Seeds are shared by every MAME version. A seed made on one version usually works on the others; when it does
not, make it again on the version that fails.

## Known cases

| Games | Setup |
|---|---|
| CPS3 | The CD is copied to the flash on the first boot |
| Seibu SPI (rdft and family) | The sound flash updates for about 6 minutes |
| Taito G-NET | Flash from the card, then set the JP1 jumper off in the DIP menu (CFG seed) |
| Some driving games | Calibration |

## Tips

- A seed holds what you set: change nothing the setup does not ask for (see [[Seeding]] for players and coinage).
- A game that still ends `needs_setup` with a seed may simply not work in that MAME version.

The MAME Coin-Op Profiler finds, for each game, where MAME keeps the credits and how the game spends them.
The [MAME Coin-Op plugin](https://github.com/meduzapat/LEDSpicer-MAME-CoinOp) reads what it found
(credits.dat) to tell LEDSpicer about coins, credits and starts while you play.

## What it does

For every set it runs MAME without a window, inserts coins, presses the start inputs and watches the memory.
It records:

- where the credit counter is and how it is written (binary, BCD, digits),
- the coinage per coin slot, and whether the players share the credits or each has their own,
- how each player starts and what it costs, and how the game behaves (its profile, see [[Profiler results]]),
- the free play and other DIP switches that change what the plugin should report.

Each set gets fresh temporary NVRAM and CFG directories: your own MAME settings, saves and plugins are never
touched. Only the rompath is read from the version's `mame.ini`.

## Running it

On **Profiler**, tick one or more [[MAME versions]] (they run one after another), pick a [set list](Set-lists)
or type sets, and press Start. With neither, every set with coins is profiled: about 9,000 sets per version,
which takes a night.

| Option | Use |
|---|---|
| Only sets found in the rompath | Skip sets you do not have |
| Run sets that already have a result | Profile again (after an update of the tools) |
| Run sets whose result is an error | Retry errors, e.g. after adding ROMs or CHDs |
| Verify successes not verified yet | A second, independent run confirms each success; only verified results are published |
| Write credits.dat only, run nothing | The data file step (Publish does it for you) |
| Jobs | Sets run in parallel. Some sets take 3 GB of memory: keep it around 8 on a 32 GB machine |
| Timeout, s / Emulated seconds | Limits per set, wall clock and emulated time |
| Lowest driver status | `imperfect` by default; `preliminary` also runs games MAME marks as not working |
| Extra MAME arguments | Passed to MAME as they are |

A run can be stopped at any time ([[Runs]]); starting the same run again continues where it stopped.

## A normal cycle

1. Profile the sets.
2. Run again with **Verify successes not verified yet**.
3. Check [[Profiler results]], [[Publish]].

When you profile several MAME versions, verify one before running the next: the next version starts from the
verified locations of the others and mostly confirms them instead of searching, which is much faster.

## What is not profiled

Sets that are not worth it are skipped with a reason: fruit, gambling, medal, mechanical and other non-arcade
machines, sets with no coin input, BIOS and device entries, games MAME marks as preliminary (unless asked),
and a list of broken or uncommon games. They show as `skipped:<reason>` in the run summary.

Games that need a setup on their first boot (calibration, a flash update, settings) need a [seed](Seeds).

## From the command line

The interface only builds this command; it runs the same way from a terminal, from the MAME version's
directory:

    cd ~/mame0289
    PATH=$PWD:$PATH php ~/LEDSpicer-Tools/mame-credits/discover.php --data ~/ledspicer-work --sets @list.txt

`discover.php --help` lists every option.

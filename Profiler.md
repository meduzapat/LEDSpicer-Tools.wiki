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

When a game's Start opens a menu that a button answers (players, category, level), the profiler records Start as the start input, not
the button: it checks from a reset that the same buttons spend nothing without Start.

A game whose coin itself joins the player (no credit for the first coin, then one per coin) is recorded with the coin profile and no
start input.

Every set is profiled as the widest paid machine it can be: the players and coin slot switches at their most players and slots, the
cabinet layout as the factory set it, and 1 coin 1 credit where a DIP switch offers it. A cabinet set up with fewer players is trimmed
when you publish (see [[Machines]]). When that widest machine fails, the profiler tries the set again at its factory settings; such a
result shows as `success:shape_fallback`. Verify runs on the same machine as the profile, at 1 coin 1 credit too.

Each set gets fresh temporary NVRAM and CFG directories: your own MAME settings, saves and plugins are never
touched. Only the rompath is read from the version's `mame.ini`.

Where it looks, most plausible first: the main CPU's RAM, RAM devices, other CPUs, shared memory, then
battery backed memory (CMOS/NVRAM) that no CPU maps directly. The sound boards of Williams/Midway games are
never searched: they echo the coin sound and look like credits.

Some games keep their credits where Lua cannot read them as a number. As a last resort the profiler reads the
credit count the game prints on screen (its text in memory, `text/N`). The plugin then reports credits only
while that text is on screen: `credits 0` when it stays blank after the start or a reset, nothing when it hides later.

Some games are profiled with preferred DIP settings (Midway: Coinage Source = Dipswitch). The result records
them in `requires`; [[Machines]] writes them into MAME's cfg, and the plugin warns when your machine differs.

## Running it

On **Profiler**, pick a [set list](Set-lists) or type sets, and press Start. It runs on the MAME in Settings. Hover any option to see what it does. With neither, every set with coins is profiled: about 9,000 sets,
which takes a night.

### Presets

The buttons at the top fill the options for the common runs; check the form, then press Start.

| Preset | Ticks | When |
|---|---|---|
| Profile new sets | Only sets found in the rompath | First run on a MAME version (pick Hints from), or after adding ROMs |
| Profile all again | Run sets that already have a result | After an update of the tools |
| Verify results | Verify successes not verified yet | After a run, before you publish |
| Retry failed sets | Run sets whose result is an error | After timeouts or crashes |
| Profile a list again | Run sets that already have a result, then picks the list | Rerun lists, freshly seeded sets |
| Find game state | Find the game state | After verify, before you publish (see below) |

After an update of the tools that changes how counters are searched, use **Profile all again** with
**Hints from** empty: a confirmed hint skips the search, so an old wrong pick would come back.

### Options

| Option | Use |
|---|---|
| Only sets found in the rompath | Skip sets you do not have |
| Run sets that already have a result | Profile again (after an update of the tools) |
| Run sets whose result is an error | Retry errors, e.g. after adding ROMs or CHDs |
| Verify successes not verified yet | A second, independent run confirms each success; only verified results are published. Ticked with any option above (or Hints from), it reads **Then verify the new successes**: once the run ends by itself, verify runs on the same sets with the same jobs, timeouts and status |
| Find the game state | Finds the byte that tells attract from play (see below). Not together with verify |
| Jobs | Sets run in parallel; the default comes from Settings. Some sets take 3 GB of memory: keep it around 8 on a 32 GB machine |
| Timeout, s / Emulated seconds | Limits per set, wall clock and emulated time |
| Lowest driver status | `imperfect` by default; `preliminary` also runs games MAME marks as not working |
| Hints from | Another MAME version's results: their locations are tried after the set's own, so a first run on a new version is much faster. Shown when other results exist |
| Extra MAME arguments | Passed to MAME as they are |

A run can be stopped at any time ([[Runs]]); starting the same run again continues where it stopped.

### Game state

**Find game state** looks for the byte that tells a game being played from its attract mode, so the plugin can report `idle` and
`playing`. It takes verified successes only and plays two whole games of each, so it is slow: up to an hour a set. Sets that already have
a game state result are skipped unless **Run sets that already have a result** is ticked. Publish afterwards: what it found goes into
credits.dat as `game=`. [[Profiler results]] shows the outcome per set.

## A normal cycle

1. Profile the sets, with **Then verify the new successes** ticked: one run does both steps (a night for every set).
   Or run **Verify successes not verified yet** on its own afterwards.
2. Optional: **Find game state**.
3. Check [[Profiler results]], [[Publish]].

After that, the Dashboard's **Bring up to date** repeats the cycle for the sets whose seed changed (see [[Web interface]]).

On a new MAME version, the first run with **Hints from** the old version's results mostly confirms known
locations instead of searching (see [[MAME versions]]).

## What is not profiled

Sets that are not worth it are skipped with a reason: fruit, gambling, medal, mechanical and other non-arcade
machines, sets with no coin input, BIOS and device entries, games MAME marks as preliminary (unless asked),
and a list of broken or uncommon games. They show as `skipped:<reason>` in the run summary.

Games that need a setup on their first boot (calibration, a flash update, settings) need a seed, made on the **Prepare** page: see [[Seeding]].

## From the command line

The interface only builds this command; it runs the same way from a terminal, from the MAME
directory:

    cd ~/mame0289
    PATH=$PWD:$PATH php ~/LEDSpicer-Tools/mame-credits/discover.php --data ~/ledspicer-work --sets @list.txt

`discover.php --help` lists every option.

`--plugin-test` tests the coinop plugin on the published credits.dat instead of profiling: see [[Plugin test]].

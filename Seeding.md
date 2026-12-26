Sets the profiler cannot fully prepare itself are set up here by hand (first boot, most players, 1 coin / 1 credit), with no
coins: their NVRAM, and the DIP switches and machine configuration in their CFG, are saved for Discovery. What is saved is the
set's **seed**. Every profiler run starts the set from a copy of it, so MAME's own `nvram/` and `cfg/` are never used or polluted
(see [[Seeds]] for how the profiler uses them, and [[Machines]] for what your cabinet runs).

## Shared seeds

A parent and its clones on the same hardware (same driver source and DIP switches) share one seed. mk, for example, splits into three
groups: T-Unit, Y-Unit rev 1-2 and Y-Unit rev 3+. A set without a seed of its own uses its group's, the parent's first, and shows
**Inherits the seed of** that set. **Edit** opens MAME from that seed; saving gives the set its own, which then wins.

**Seed group** on a set lists the sets sharing the seed and marks the seeded ones.

## NVRAM or DIP switches

Some machines have NVRAM (battery or EEPROM memory holding their service-menu settings), others keep every setting in DIP switches
(Pac-Man, 005, Wonder Boy in Monster Land, The King of Dragons). The first time a set opens here, MAME boots it for two seconds
without a window to find out; the answer is remembered per MAME version. The buttons follow: they say **NVRAM**, or **CFG** for a
machine without NVRAM, where you set the DIP switches and machine configuration in MAME's menu (Tab). If MAME fails on the set, the
page shows MAME's error.

## The Prepare page

Two tabs: **Queue** works through many sets one after another, **Single set** opens any set by name (for
example to change its DIP switches and profile it again).

### Queue

Pick a queue and press **Start**: **Needs a first-boot setup** (`found:needs_setup`), **Fewer players than the game offers**
(`success:fewer_players`), or a [set list](Set-lists). Tick
**Include sets with an outcome** to bring back sets already saved or reviewed, e.g. to change their settings.
The page shows the first set without an outcome.

A queue from a list skips sets that inherit a seed, and passes over sets without NVRAM by itself, marking them not needed: the profiler
sets their DIP switches at boot. A set whose result needs a first-boot setup or more players stays. The queue line says how many were
passed over (hover for the names). **Include sets with an outcome** turns both off.

**Abort queue** ends the queue: outcomes already given stay
saved; if MAME is open it is stopped and that recording is dropped.

### Single set

Type a set and press **Show**; typing suggests matching sets as `set: title`. Same buttons as the queue, except **Skip** is called **Discard**: it drops
the recording and leaves what is saved as it was.

Opened with **Prepare** on a set's page, MAME opens at once (with what is saved, if anything) and the outcome goes back there.

## Recording

| Button | Effect |
|---|---|
| Create NVRAM (or CFG) | Opens MAME from empty NVRAM, as a first boot (CFG: with factory DIP switches) |
| Edit NVRAM (or CFG) | Opens MAME from a copy of what is saved, or of the seed the set inherits, to change its settings (only when there is one) |
| Delete NVRAM (or CFG) | Deletes what is saved, NVRAM and CFG: the profiler boots the set empty, with factory DIP switches |
| Delete CFG, next to Delete NVRAM | Deletes the CFG alone: the NVRAM stays, DIP switches go back to their defaults (only when both are saved) |

MAME starts in a window on the computer running the interface, recording into a scratch folder
(`seeds/scratch/<set>/`). Set the game up, press **Shift+F3** (hard reset, like a power cycle): it should not
ask for setup again when the game starts. Insert no coins, and quit MAME with **Esc**. The page then shows what
MAME wrote and MAME's own messages (a missing ROM shows here).

| Outcome | Effect |
|---|---|
| Save NVRAM (or CFG) | The recording is saved for Discovery, replacing an older one. The CFG keeps only the DIP switch and machine configuration settings that differ from the factory ones (G-NET: JP1 off after the flash), never remapped keys, coin counters or video choices. Every set the seed serves that MAME has no nvram or cfg for gets its Deployment files started from it, to adjust on [[Machines]] |
| Test | Plays the recording in a throwaway copy, deleted when MAME quits, to check the setup holds; the recording stays as it is. Works for NVRAM and CFG |
| Rerun | Drops the recording and starts again the same way (empty, or from what is saved) |
| Skip (Discard) | Drops the recording. In a queue nothing is recorded and the set shows up again next time |
| Not needed | The set leaves the queue |
| Ignore | Adds `<set> <cause>` to your `config/ignore.txt` (broken, seeding_fails, not_working): the profiler skips the set |

One set at a time. While its MAME is open, and until it gets an outcome, the page shows only that set. Leaving the page is fine: MAME keeps running, and the Dashboard links back to the set. Profile now and
profiler runs are not blocked.

Not needed and Ignore take an optional note. Outcomes go to `seeds/review.tsv` (set, version, outcome, note,
date); a set with an outcome leaves every queue.

## Seeding guide

Notes on how to seed a game show above its buttons. They come from `config/seeding.txt` (the repository's, then
yours in `<work>/config/`), one per line: `<key> <kind> <text>`. The key is a set (with its clones), `=<set>`
(that set only) or a driver source such as `midway/midyunit.cpp`.

| Kind | Meaning |
|---|---|
| must | Do it or the set fails (shown in red) |
| hint | Helps |
| find | What was seen |
| note | Anything else |

**Add to guide** under the set appends a note to your file.

The page also says what the profiler cannot do itself:

- **Set the most players the game offers in its own menu**, when it proved fewer players than MAME lists.
- **Set 1 coin / 1 credit in the game's own menu, if it has one**, when no coinage DIP switch has that setting (otherwise the
  profiler sets it by itself).

Examples: mk, mk2 need Coinage Source = Dipswitch; term2 needs both guns calibrated; the Midway Wolf unit
(NBA Hangtime, WWF WrestleMania...) credits no coins on its first boot, so boot it once to attract mode and quit.

## Saved for Discovery

Every saved set with its NVRAM size, whether a CFG is kept and when it was saved; sort it by Set, CFG or Saved:

- **Edit** opens the set in the Single set tab.
- **Profile now** runs the profiler on that set, with "Run sets that already have a result".
- **Delete** removes what is saved for the set.

Seeds serve every MAME version.

## Seeds newer than their results

**N sets have a seed newer than their result, or no result yet** counts the sets in your rompath whose seed, their own or inherited,
changed after they were last profiled, or that were never profiled with it. **Profile them** runs the profiler on exactly those. The Dashboard shows the same count.

## Starting over

**Clean Prepare files** (type DELETE) moves every seed, recording and outcome to `seeds_old` in the working directory. One backup is
kept: the next clean replaces it, and the page shows its date.

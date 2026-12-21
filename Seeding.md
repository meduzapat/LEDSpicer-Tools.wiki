Some games need a first-boot setup by hand (calibration, settings, jumpers) before they react to coins. The
profiler marks them `found:needs_setup`. A seed is that setup saved once: the set's NVRAM, and its CFG when
DIP switches or jumpers changed. Every profiler run starts the set from a copy of its seed, so MAME's own
`nvram/` and `cfg/` are never used or polluted (see [[Seeds]] for how the profiler uses them).

## The Seeds page

Two tabs: **Queue** works through many sets one after another, **Single set** opens any set by name (for
example to change its DIP switches and profile it again).

### Queue

Pick a queue (the `found:needs_setup` results, or a [[Set lists|set list]]) and press **Start**. Tick
**Include sets with an outcome** to bring back sets already seeded or reviewed, e.g. to add a CFG they lack.
The page shows the first set without an outcome. **Abort queue** ends the queue: outcomes already given stay
saved; if MAME is open it is stopped and that recording is dropped.

### Single set

Type a set and press **Show**. Same buttons as the queue, except **Skip** is called **Discard**: it drops
the recording and leaves the seed as it was.

## Recording a seed

| Button | Effect |
|---|---|
| Create seed | Opens MAME from empty NVRAM, as a first boot |
| Edit seed | Opens MAME from a copy of the saved seed, to change its settings (only when a seed exists) |
| Delete seed | Deletes the seed's NVRAM and CFG: the profiler boots the set empty |
| Delete CFG | Deletes the CFG alone: the NVRAM stays, DIP switches go back to their defaults (only when the seed has one) |

MAME starts in a window on the computer running the interface, recording into a scratch folder
(`seeds/scratch/<set>/`). Set the game up, press **Shift+F3** (hard reset, like a power cycle): it should not
ask for setup again when the game starts. Insert no coins, and quit MAME with **Esc**. The page then shows what
MAME wrote and MAME's own messages (a missing ROM shows here).

| Outcome | Effect |
|---|---|
| Save seed | The recording becomes the set's seed, replacing an older one. Tick **Keep CFG** when DIP switches or jumpers changed (G-NET: JP1 off after the flash). MAME writes a CFG on every exit, also for remapped keys: keep it only when needed. |
| Test | Plays the recording in a throwaway copy, deleted when MAME quits, to check the setup holds; the recording stays as it is |
| Rerun | Drops the recording and starts again the same way (empty, or from the seed) |
| Skip (Discard) | Drops the recording. In a queue nothing is recorded and the set shows up again next time |
| Seed not needed | The set leaves the queue |
| Ignore | Adds `<set> <cause>` to your `config/ignore.txt` (broken, seeding_fails, not_working): the profiler skips the set |

One set seeds at a time. While its MAME is open, and until it gets an outcome, the Seeds page shows only that
set. Leaving the page is fine: MAME keeps running, and the Dashboard links back to the set. Profile now and
profiler runs are not blocked.

Seed not needed and Ignore take an optional note. Outcomes go to `seeds/review.tsv` (set, version, outcome, note,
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

Examples: mk, mk2 need Coinage Source = Dipswitch; term2 needs both guns calibrated; the Midway Wolf unit
(NBA Hangtime, WWF WrestleMania...) credits no coins on its first boot, so boot it once to attract mode and quit.

## The seed list

Every seed with its NVRAM size, whether a CFG is kept and when it was saved:

- **Edit** opens the set in the Single set tab.
- **Profile now** runs the profiler on that set, with "Run sets that already have a result".
- **Delete seed** removes the seed.

Seeds serve every MAME version.

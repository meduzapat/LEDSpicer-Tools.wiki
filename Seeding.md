Some games need a first-boot setup by hand (calibration, settings, jumpers) before they react to coins. The
profiler marks them `found:needs_setup`. A seed is that setup saved once: the set's NVRAM, and its CFG when
DIP switches or jumpers changed. Every profiler run starts the set from a copy of its seed, so MAME's own
`nvram/` and `cfg/` are never used or polluted (see [[Seeds]] for how the profiler uses them).

## Seeding a queue

On **Seeds**, pick a MAME version and a queue: that version's `found:needs_setup` results, or a [[Set lists|set list]].
The page shows the first set without an outcome.

**Open in MAME** starts the game in a window on the computer running the interface, recording into an empty
scratch folder (`seeds/scratch/<set>/`). Set the game up, press **Shift+F3** (hard reset, like a power cycle):
it should not ask for setup again when the game starts. Insert no coins, and quit MAME with **Esc**. The page
then shows what MAME wrote and MAME's own messages (a missing ROM shows here).

| Outcome | Effect |
|---|---|
| Good | The NVRAM becomes the set's seed, replacing an older one. Tick **Keep CFG** when DIP switches or jumpers changed (G-NET: JP1 off after the flash). |
| Test | Plays the recording in a throwaway copy, deleted when MAME quits, to check the setup holds; the recording stays as it is |
| Rerun | Empties the scratch folder and opens the game again |
| Seed not needed | The set leaves the queue |
| Skip | Nothing is recorded: the set shows up again next time |
| Ignore | Adds `<set> <cause>` to your `config/ignore.txt` (broken, seeding_fails, not_working): the profiler skips the set |

One set seeds at a time. While its MAME is open, and until it gets an outcome (or Skip), the Seeds page shows
only that set: the queue, Open, Re-seed and Delete wait. Leaving the page is fine: MAME keeps running, and the
Dashboard links back to the set. Profile now and profiler runs are not blocked.

Seed not needed and Ignore take an optional note. Outcomes go to `seeds/review.tsv` (set, version, outcome, note,
date); a set with an outcome leaves every queue.

## The seed list

Every seed with its NVRAM size, whether a CFG is kept and when it was saved:

- **Re-seed** opens the set again; Good replaces the seed.
- **Profile now** runs the profiler on that set on every MAME version, with "Run sets that already have a result".
- **Delete** removes the seed.

Seeds serve every MAME version.

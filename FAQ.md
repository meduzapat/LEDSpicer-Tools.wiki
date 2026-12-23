## Set, ROM or title?

A **set** is MAME's short name for one game entry (`sf2ce`); the **ROMs** are its chip dumps (the files in `sf2ce.zip`); the **title** is the name people know (Street Fighter II': Champion Edition). The tools say set everywhere, since that is the name MAME and the tools use; searches show the title next to it.

## Does the profiler change my MAME setup?

No. Each set runs on its own temporary NVRAM and CFG directories with no plugins; only the rompath is read
from the version's `mame.ini`. Your saves, settings and high scores are never touched.

## How long does a run take?

A set takes from a few seconds to a few minutes of real time. A full version (about 9,000 sets) takes a night
with 8 jobs. The next version is much faster once the first is done, because it starts from the known
locations.

## The run used all my memory

Some sets (Hard Drivin', gauntdl and other 3D games) take about 3 GB each. Lower **Jobs**; 8 is safe on 32 GB.

## Why is a game missing from credits.dat?

Only verified successes are published. Look the set up in [[Profiler results]]: it may be unverified, a
`found:` result, an error, or skipped (gambling, mechanical, not working, no coins...).

## The same game gives a different result on another run

Some games react differently from boot to boot (attract mode timing, a coin a game ignores right after a
reset). Most results are stable; the ones that change are reported for research. Verify before you publish.

## A game needs a setup on first boot

Set it up on the **Prepare** page: see [[Seeding]].

## How can it find the credits of every game?

It does not need to know the game: it inserts coins and looks for memory that counts them, then presses Start
and checks that the credits go down. Bytes that only look like credits (sound, timers, coin totals) are
dropped by those checks, and by a second, independent verify run.

## A result is wrong

Report the set, its MAME version and what the game really does (coinage, how a player starts). Behaviour the
profiler cannot measure is added to its reviewed overrides.

## Can I profile one game by hand?

Type its set name on **Profiler** with **Run sets that already have a result**. Games skipped on purpose
(gambling, medal, broken...) are skipped there too.

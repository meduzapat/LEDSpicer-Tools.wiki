Publish writes both data files from the MAME in **Settings**, together, so they always match: [[gameData]] for
LEDSpicer and the credits.dat the [MAME Coin-Op plugin](https://github.com/meduzapat/LEDSpicer-MAME-CoinOp) reads.
Any later change (new results, other machine profiles or cabinet settings, a new MAME) needs a new publish.

## What it does

Publish runs as one run (see [[Runs]]): it generates gameData to its file, then runs the profiler's data file
step, which takes the **verified** successes only, and copies credits.dat to its path. By default that is
`<working directory>/output/credits-<version>.dat`; both paths are remembered.

gameData takes each set's profile as [[Machines]] resolves it, the cabinet's caps from Settings included.

Sets found but not verified yet are left out: run the [[Profiler]] with "Verify successes not verified yet"
first.

## Before you publish

The page shows when credits.dat was last written and when it was published, and how many lines differ between
the two, and the last gameData report (see [[gameData]]). A large number of lines gone after a run is worth a look in [[Profiler results]] before
publishing.

## Published files are behind

The Dashboard, Plugin test and Deploy warn **Published files are behind** when the plugin's credits.dat is older than the results or
gameData, or gameData is older than your machine profiles, Settings, the gameData configuration, catver.ini, nplayers.ini or the MAME
binary. **Publish now** publishes both files to the paths saved here. The warning goes away after the next publish, even when nothing
published changed.

A **Find game state** run does not raise this warning: publish after it to get what it found into credits.dat.

## Installing

Link the published file into the plugin folder once (see [[MAME versions]]):

    ln -s ~/ledspicer-work/output/credits-0289.dat ~/mame0289/plugins/coinop/credits.dat

Later publishes update it in place. The plugin reads the file when a game starts.

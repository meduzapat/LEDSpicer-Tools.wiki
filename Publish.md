Publish writes both data files from the MAME in **Settings**, together, so they always match: [[gameData]] for
LEDSpicer and the credits.dat the [MAME Coin-Op plugin](https://github.com/meduzapat/LEDSpicer-MAME-CoinOp) reads.
Any later change (new results, a new MAME) needs a new publish.

## What it does

Publish runs as one run (see [[Runs]]): it generates gameData to its file, then runs the profiler's data file
step, which takes the **verified** successes only, and copies credits.dat to its path. By default that is
`<working directory>/output/credits-<version>.dat`; both paths are remembered.

Sets found but not verified yet are left out: run the [[Profiler]] with "Verify successes not verified yet"
first.

## Before you publish

The page shows when credits.dat was last written and when it was published, and how many lines differ between
the two, and the last gameData report (see [[gameData]]). A large number of lines gone after a run is worth a look in [[Profiler results]] before
publishing.

## Installing

Link the published file into the plugin folder once (see [[MAME versions]]):

    ln -s ~/ledspicer-work/output/credits-0289.dat ~/mame0289/plugins/coinop/credits.dat

Later publishes update it in place. The plugin reads the file when a game starts.

Publish writes the credits.dat the [MAME Coin-Op plugin](https://github.com/meduzapat/LEDSpicer-MAME-CoinOp)
reads, one per MAME version.

## What it does

For the chosen version, Publish runs the profiler's data file step, which takes the **verified** successes
only, then copies the file to the version's path. By default that is
`<working directory>/output/credits-<version>.dat`; change it in the field, and it is remembered.

Sets found but not verified yet are left out: run the [[Profiler]] with "Verify successes not verified yet"
first.

## Before you publish

Each version shows when its data file was last written and when it was published, and how many lines differ
between the two. A large number of lines gone after a run is worth a look in [[Profiler results]] before
publishing.

## Installing

Link the published file into the version's plugin folder once (see [[MAME versions]]):

    ln -s ~/ledspicer-work/output/credits-0289.dat ~/mame0289/plugins/coinop/credits.dat

Later publishes update it in place. The plugin reads the file when a game starts.

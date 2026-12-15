Standalone tools for [LEDSpicer](https://github.com/meduzapat/LEDSpicer). Each tool runs from the web
interface or from the command line.

- [[Quick start]]: install, start the interface, first run.
- [[FAQ]]: common questions and setup problems.

## Web interface

Runs every tool from a browser on the same computer: MAME versions, runs, results, lists, publishing.

- [[Web interface]]: starting it, the working directory, settings.
- [[MAME versions]]: one directory per MAME version, the plugin per version.
- [[Runs]]: follow, stop, rerun and pack a run.
- [[Set lists]]: families, statuses and custom lists.
- [[Seeding]]: first-boot setups by hand, the seed list.
- [[Plugin test]]: play a set with the coinop plugin and check what it reports.

## MAME Coin-Op Profiler

Finds how each game handles coins, credits and starts by running MAME headless, and writes the
credits.dat the [MAME Coin-Op plugin](https://github.com/meduzapat/LEDSpicer-MAME-CoinOp) reads.

- [[Profiler]]: running it, options, several MAME versions.
- [[Profiler results]]: what each result means, comparing versions.
- [[Seeds]]: how the profiler uses seeds, making one by hand, known cases.
- [[Publish]]: writing and installing credits.dat.

## gameData generator

Generates LEDSpicer's gameData file (players, coins, controls) from MAME's game list.

- [[gameData]]: generating it, catver.ini, the report.

## For developers

File formats, detection internals and configuration files: see the
[repository](https://github.com/meduzapat/LEDSpicer-Tools).
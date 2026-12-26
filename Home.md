Standalone tools for [LEDSpicer](https://github.com/meduzapat/LEDSpicer). Each tool runs from the web
interface or from the command line.

- [[Quick start]]: install, start the interface, first run.
- [[Cabinet setup]]: the whole way, from a clean MAME to a deployed cabinet.
- [[FAQ]]: common questions and setup problems.

## Web interface

Runs every tool from a browser on the same computer: profiling, results, lists, setups, plugin tests, publishing, deploying.

- [[Web interface]]: starting it, the Dashboard, the working directory, settings, setup packs.
- [[MAME versions]]: the MAME directory, the plugin, moving to a new MAME.
- [[Runs]]: follow, stop, rerun and pack a run.
- [[Set lists]]: families, statuses and custom lists.
- [[Seeding]]: the Prepare page, setups by hand for the profiler.
- [[Machines]]: how your cabinet runs each set.
- [[Plugin test]]: play a set with the coinop plugin and check what it reports.
- [[Deploy]]: copy what the cabinet needs into one directory.

## MAME Coin-Op Profiler

Finds how each game handles coins, credits and starts by running MAME headless, and writes the
credits.dat the [MAME Coin-Op plugin](https://github.com/meduzapat/LEDSpicer-MAME-CoinOp) reads.

- [[Profiler]]: running it, options, hints from another MAME version.
- [[Profiler results]]: what each result means.
- [[Seeds]]: how the profiler uses seeds, making one by hand, known cases.
- [[Publish]]: writing and installing credits.dat.

## gameData generator

Generates LEDSpicer's gameData file (players, coins, controls) from MAME's game list.

- [[gameData]]: generating it, catver.ini, the report.

## For developers

File formats, detection internals and configuration files: see the
[repository](https://github.com/meduzapat/LEDSpicer-Tools).
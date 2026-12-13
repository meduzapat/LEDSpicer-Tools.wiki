The gameData generator writes LEDSpicer's gameData file: players, coins, controls and buttons of every arcade
game in MAME. The file does not depend on the MAME version.

## Generating

On **gameData**:

| Field | Use |
|---|---|
| Source | A MAME version's own game list, or a saved `mame -listxml` file for MAME builds that cannot list |
| catver.ini | From [progettosnaps](https://www.progettosnaps.net/catver/), for the same MAME release; it tells arcade games from the rest |
| Output file | Where gameData.xml goes; its report goes next to it as `gameData-report.tsv` |

Generate runs as a normal run (see [[Runs]]). catver.ini and the output path are remembered.

A catver.ini for another MAME release gives a warning: sets it does not know are left out. If a self-check
finds a line LEDSpicer would reject, no file is written and the run log says why.

## The report

The page lists the report's reasons with their counts; click one to see its sets. Most are sets left out on
purpose (BIOS, devices, mechanical, non-arcade, no controls); a few are kept but worth a look.

## Using the file

Put gameData.xml where your LEDSpicer configuration reads it.

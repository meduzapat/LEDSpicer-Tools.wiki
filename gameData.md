The gameData generator writes LEDSpicer's gameData file: players, coins, controls and buttons of every arcade
game in MAME. The file does not depend on the MAME version.

## Generating

On **gameData**:

| Field | Use |
|---|---|
| MAME version | The version whose game list is used |
| Output file | Where gameData.xml goes; its report goes next to it as `gameData-report.tsv` |

The generator also needs catver.ini from [progettosnaps](https://www.progettosnaps.net/catver/), for the same
MAME release: it tells arcade games from the rest. Put it in a folder of that version's `categorypath`
(`folders` inside the MAME directory by default); the **MAME versions** check shows whether it is found.

Generate runs as a normal run (see [[Runs]]). The output path is remembered.

A catver.ini for another MAME release gives a warning: sets it does not know are left out. If a self-check
finds a line LEDSpicer would reject, no file is written and the run log says why.

## The report

The page lists the report's reasons with their counts; click one to see its sets. Most are sets left out on
purpose (BIOS, devices, mechanical, non-arcade, no controls); a few are kept but worth a look.

## Using the file

Put gameData.xml where your LEDSpicer configuration reads it.

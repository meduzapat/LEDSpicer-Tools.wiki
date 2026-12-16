Each MAME version the tools use is one directory, added on the **MAME versions** page.

## Layout

The directory holds the `mame` binary and its `mame.ini`. A MAME build directory works as is: its `plugins`,
`hash` and other resource folders are already there.

- ROM, BIOS and CHD paths in `mame.ini` (`rompath`) can be absolute, for example on a NAS; relative ones are
  inside the directory.
- A missing `mame.ini` is created with `mame -createconfig`; edit its `rompath` afterwards.
- MAME's own support files go where MAME looks for them, like ROMs: catver.ini and nplayers.ini go into
  `folders/` in the MAME directory, MAME's default `categorypath`, set in `ui.ini`. Next to `mame.ini` they are
  not found. Fetch them below.
- Every tool runs MAME from this directory, so it uses this `mame.ini` and nothing else.

## Adding a version

Browse to the directory and press Add. The interface reads the version from the binary (0.264 becomes
`mame_0264`) and creates missing ROM, plugin and `folders/` (catver.ini) folders inside the directory. Two directories with the same
version cannot both be added.

## The check

Each version shows a check:

| Line | Meaning |
|---|---|
| MAME | The binary runs; its version |
| Each rompath entry | Exists, and how many files it holds |
| plugins | The plugins folder exists |
| coinop plugin | The MAME Coin-Op plugin is installed |
| credits.dat | The plugin's data file; "target missing" until it is published |
| catver.ini | Found, and the MAME release it was made for; when missing, the exact path to copy it to. [[gameData]] needs it |
| nplayers.ini | Found, and its MAME release; optional, it gives [[gameData]] each game's play mode |

## Support files

Below the check, pick catver.ini or nplayers.ini, give a URL or a file on this computer, and press **Fetch**.
The file goes into the version's category folder. A download that is not that file (an error page, another
file) is refused and the current one stays.

## The plugin, per version

The plugin reads `credits.dat` from its own folder, so each version needs its own `coinop` folder, with the
plugin's files linked from one checkout and `credits.dat` linked to that version's published file:

    mkdir ~/mame0289/plugins/coinop && cd ~/mame0289/plugins/coinop
    ln -s ~/LEDSpicer-MAME-CoinOp/{init.lua,plugin.json,coinop} .
    ln -s ~/ledspicer-work/output/credits-0289.dat credits.dat

A `git pull` in the plugin checkout then updates every version. Linking the whole checkout instead would make
every version share one credits.dat.

## Several versions

Add each version's directory. The [[Profiler]] can run several versions one after another, and results are
kept per version. Removing a version keeps its results in the working directory.

## Support files

catver.ini (required for gameData) and nplayers.ini (optional, gives each game its play mode) live in MAME's category folder. Pick the file, give a URL or a local file, and press Fetch. A download that isn't that file is refused and the current one stays.
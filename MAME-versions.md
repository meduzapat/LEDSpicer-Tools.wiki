The tools work with one MAME at a time: its directory is set in **Settings**. Results, logs and dats are kept
per MAME version in the working directory, so changing to a new MAME loses nothing.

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

## Setting it

In **Settings**, Browse to the directory and press Save. The interface reads the version from the binary (0.264
becomes `mame_0264`) and creates missing ROM, plugin and `folders/` folders inside the directory.

## The check

Below the settings:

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
The file goes into MAME's category folder. A download that is not that file (an error page, another file) is
refused and the current one stays.

## The plugin

The plugin reads `credits.dat` from its own folder: link the plugin's files from one checkout and `credits.dat`
to the published file:

    mkdir ~/mame0289/plugins/coinop && cd ~/mame0289/plugins/coinop
    ln -s ~/LEDSpicer-MAME-CoinOp/{init.lua,plugin.json,coinop} .
    ln -s ~/ledspicer-work/output/credits-0289.dat credits.dat

A `git pull` in the plugin checkout updates it.

The plugin's menu (**Plugin options > LEDSpicer CoinOp**) shows its port, whether data was found for the running game (found, unknown,
missing, settings differ) and whether LEDSpicer is connected. A missing credits.dat, or a DIP switch that differs from the settings the
data was measured with (for example Mortal Kombat's Coinage Source), also shows a message on screen. Run MAME with `-verbose` to log sets
that have no data.

## Moving to a new MAME

1. Set the new directory in **Settings**, fetch its support files and link the plugin as above.
2. On **Profiler**, use **Profile new sets** and pick the old version's results in **Hints from**: the profiler
   tries the locations the old version found first, which makes the first run much faster.
3. Verify, check [[Profiler results]] and [[Publish]].

The old MAME does not need to stay installed: only its results are read, and they are optional.

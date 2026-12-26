From nothing to a first profiled game in a few minutes.

## 1. Install

On Ubuntu or Debian:

    sudo apt install git php-cli php-xml
    git clone https://github.com/meduzapat/LEDSpicer-Tools.git ~/LEDSpicer-Tools

No Composer and no web server are needed.

## 2. Start the interface

    php ~/LEDSpicer-Tools/ui/serve.php --work ~/ledspicer-work

Open http://127.0.0.1:16164/ in a browser on the same computer. `~/ledspicer-work` is created and holds
everything the tools write (see [[Web interface]]).

## 3. Add your MAME

In **Settings**, Browse to the directory that holds the `mame` binary and press Save.
See [[MAME versions]] for the layout and the plugin.

## 4. Profile a few games

On **Profiler**, type a few sets (for example `1942, sf2, galaga`) and press Start.
The run page shows the progress; you can close the browser. The first page you open after setting a MAME builds its
game list, which takes under a minute once.

## 5. Check, verify, publish

- **Results** shows what was found per set ([[Profiler results]]).
- Run the **Profiler** again with "Verify successes not verified yet": only verified results go into the data file.
- **Publish** writes gameData and credits.dat for the [MAME Coin-Op plugin](https://github.com/meduzapat/LEDSpicer-MAME-CoinOp)
  together (see [[Publish]]).

## Next

To set up a whole cabinet, follow [[Cabinet setup]].

## Updating

    git -C ~/LEDSpicer-Tools pull

Then restart the interface.

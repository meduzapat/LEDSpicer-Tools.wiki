Plays a set in a MAME window with the coinop plugin and checks what the plugin reports.

1. Anything missing shows right away: no plugin folder, or no credits.dat (Publish writes it). A dat that differs from the results is only a warning.
2. Search the set by its MAME set name or its title (`avsp` or `Alien vs`): typing suggests matches, only from the plugin's credits.dat. Or use **Test plugin** on a set's result page.
3. Press **Launch**. MAME plays a fresh copy of the set's Deployment files (MAME's own nvram and cfg, see [[Machines]]), so the test runs what the cabinet runs without changing it.
4. Insert coins and start players. The left side shows the plugin's header, the credits (or coins) and starts per player, and its last lines. Checklist rows tick when their fact arrives.
5. Mark the other rows pass, fail or n/a, and add anything worth keeping under Notes, issues or special cases: what went wrong, or an odd but correct behaviour such as an extra coin slot.
6. Quit MAME (or press **Stop MAME**), then **Save**. Skip drops the test without recording it. Opened from a set's page, the test
   goes back there.

The page warns when published files are behind (see [[Publish]]) and when seeded sets have no Deployment files, which boot blank: its
link opens the button that starts them, on [[Machines]].

## Queue

Tests by hand, one set after another. Pick **Not tested yet**, **Failed**, **Tested automatically** or a [set list](Set-lists) (only its
sets in credits.dat count), then **Start queue**. Save or Skip opens the next set; **End queue** stops without saving the current one.

## Credits or coins

| Game | The plugin reports | Checklist |
|---|---|---|
| With a credit counter | An accepted coin as a credit rise, never as a coin. A coin button pressed while the game ignores coins (booting, tilt) changes nothing | No coin slot rows: the start rows need credits, so they prove the coins arrived |
| Without a counter (extend games such as Gauntlet, sets without data) | Each coin press | One **Coin slot** row per slot, ticked by its coin |

The table under Plugin shows **Credits** or **Coins** to match. On a counter game the coin slot rows show briefly until the plugin
reports the first credits. Results saved before this change may list coin slots; retest them when convenient.

## Results

Results go to `results/<MAME folder>/plugin-tests.tsv` in the working directory. Each set has one row, and a new test replaces the old one. A row holds the set, who tested it (`hand` from this page, `auto` from the automatic test), the date, pass or fail, the outcome of each row, and the notes. The results list marks automatic tests "(auto)"; **Details** shows each row and **Retest** launches the set again. The table sorts by Set, Result or Date.

## Automatic test

The profiler can run the same checks without you. Under **Automatic run**, pick every set in credits.dat or a list, the jobs (MAME
processes at once), and press **Start run**; follow it on the Run page ([[Runs]]). Results land in the same table, marked auto.

Sets you tested by hand and sets that passed are kept, so a stopped run continues where it stopped; failed sets are tested again. Tick
**Test again sets tested by hand or passed** to test every set again.

From the command line, it runs from the MAME directory; `--force` tests every set again:

    cd ~/mame0264
    PATH=$PWD:$PATH php ~/LEDSpicer-Tools/mame-credits/discover.php --data ~/ledspicer-work --plugin-test --present

For each set it boots, coins every slot and starts every player. It also checks the timer and pool profiles. A failed set keeps its screens and log in `results/<MAME folder>/plugin-tests/<set>/`.

Every run plays a copy of the set's Deployment files, MAME's own NVRAM and CFG from the [[Machines]] page, so your files are never
changed. A failure that notes "not deployed" means the set was prepared for Discovery (see [[Seeding]]) but has no Deployment files
yet: start them on Machines first (**Start from Discovery**).

### What the automatic test checks

| Row | Passes when |
|---|---|
| Header | The players match the game's players setting (a Players DIP switch), or else its start buttons or MAME's player count |
| Boot | Credits read 0 before the first coin. Values that flash during the power-up self test and settle back to 0 pass, with a note. A game whose credits are read from its on-screen text shows none until a coin: the plugin reports `credits 0` once the text has stayed blank for 1 second after the start or a reset |
| Coin per slot | The slot adds credits. The amount does not matter: your cabinet's pricing (2 coins 1 credit, ...) is yours. Games without a credit counter must report the coin |
| Start per player | Credits are spent and the plugin reports the player started. The start is pressed up to 8 times, 2.5 s apart, because some games open a menu first (Cyberball: pick a level) |
| Coin per slot, Start per player | Fails with `Slot doesn't exist` or `Player doesn't exist` when the plugin gave a coin slot or a start to a player without a credit counter of their own: a data problem, report it |
| Timer, Pool | As on the hand test: the game starts by itself after its timer; a coin during play starts again |

Notes on a failed row tell what was seen, for example `start1: credits 1`.

Plays a set in a MAME window with the coinop plugin and checks what the plugin reports.

1. Anything missing shows right away: no plugin folder, or no credits.dat (Publish writes it). A dat that differs from the results is only a warning.
2. Search the set by its MAME set name or its title (`avsp` or `Alien vs`): only sets in the plugin's credits.dat are offered. Or use **Test plugin** on a set's result page.
3. Press **Launch**. MAME plays from a fresh copy of the set's seed, so your own NVRAM is never touched.
4. Insert coins and start players. The left side shows the plugin's header, the credits, coins and starts per player, and its last lines. Checklist rows tick when their fact arrives.
5. Mark the other rows pass, fail or n/a, and add anything worth keeping under Notes, issues or special cases: what went wrong, or an odd but correct behaviour such as an extra coin slot.
6. Quit MAME (or press **Stop MAME**), then **Save**. Skip drops the test without recording it.

Results go to `results/<MAME folder>/plugin-tests.tsv` in the working directory. Each set has one row, and a new test replaces the old one. A row holds the set, who tested it (`hand` from this page, `auto` from the automatic test), the date, pass or fail, the outcome of each row, and the notes. The results list marks automatic tests "(auto)"; **Details** shows each row and **Retest** launches the set again.

## Automatic test

The profiler can run the same checks without you, on every set in the plugin's credits.dat. It runs from the MAME directory:

    cd ~/mame0264
    PATH=$PWD:$PATH php ~/LEDSpicer-Tools/mame-credits/discover.php --data ~/ledspicer-work --plugin-test --present

For each set it boots, coins every slot and starts every player. It also checks the timer and pool profiles. Sets you tested by hand are kept unless you add `--force`. A failed set keeps its screens and log in `results/<MAME folder>/plugin-tests/<set>/`. A failure that notes "no seed" usually means the game is waiting on a first-boot setup screen: see [[Seeding]].

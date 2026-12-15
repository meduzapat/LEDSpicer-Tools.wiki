Plays a set in a MAME window with the coinop plugin and checks what the plugin reports.

1. Pick the MAME version. Anything missing shows right away: no plugin folder, or no credits.dat (Publish writes it). A dat that differs from the results is only a warning.
2. Search the set by its MAME set name or its title (`avsp` or `Alien vs`): only sets in the plugin's credits.dat are offered. Or use **Test plugin** on a set's result page.
3. Press **Launch**. MAME plays from a fresh copy of the set's seed, so your own NVRAM is never touched.
4. Insert coins and start players. The left side shows the plugin's header, the credits, coins and starts per player, and its last lines. Checklist rows tick when their fact arrives.
5. Mark the other rows pass, fail or n/a, and add anything worth keeping under Notes, issues or special cases: what went wrong, or an odd but correct behaviour such as an extra coin slot.
6. Quit MAME (or press **Stop MAME**), then **Save**. Skip drops the test without recording it.

Results go to `tests/<version>.tsv` in the working directory: set, pass or fail, failed rows, issues and date.
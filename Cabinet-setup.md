The recommended order for setting up a cabinet with the tools. [[Quick start]] covers the installation and a first try with a few games.

1. **Back up** MAME's own `nvram` and `cfg` folders if you want to keep them.
2. **Install** MAME, your ROMs and the tools.
3. **First run**: in Settings, set the MAME directory and the cabinet (most players, most coin slots, coinage). On [[Machines]], **Clean
   Deployment files** to start from a clean MAME; it keeps the old files as a backup.
4. **Choose the games**: make a favorites [list](Set-lists), or use everything.
5. **Prepare** ([[Seeding]]): run the list as a queue. It passes over sets without NVRAM; seed the rest by hand.
6. **Profile** ([[Profiler]]), with **Then verify the new successes** ticked. **Find game state** is optional and slow.
7. **Machines** ([[Machines]]): restore your own files from the backup, or change the games that need something else than the cabinet.
8. **Publish** ([[Publish]]): writes gameData and credits.dat.
9. **Test** ([[Plugin test]]): start an automatic run, then look at the failed sets.
10. **Deploy** ([[Deploy]]): copies what the cabinet needs into one directory.

Later, the Dashboard's **To do** lists what needs a hand, and **Bring up to date** redoes the automatic steps for the sets whose seed
changed (see [[Web interface]]).

For a second cabinet, export a **Setup pack** in Settings and import it there.

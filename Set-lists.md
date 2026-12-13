A set list is a named list of MAME sets to run: a family, a status to retry, or any choice. Lists are shared
by every MAME version.

## Creating a list

On **Set lists**:

- **Sets**: paste set names, one per line or separated by commas.
- **Family**: every set whose name, parent, driver source file or BIOS matches, in one version's game list.
  For example `sf2` (Street Fighter II and its clones), `capcom/cps1.cpp` (every CPS-1 game), `neogeo`.

The **Results** and **Compare** pages save what their filters show as a list, for example every
`found:needs_setup` set of 0.289, or every set that works on 0.264 and not on 0.289.

## Using a list

Pick it on the **Profiler** page. Sets typed there are added to it. The run keeps its own copy, so Rerun
repeats the same sets even if the list changes later.

## Editing

Open a list to change its sets, delete it, or profile it. Lists are plain files in the working directory,
`lists/<name>.txt`; the command line takes them too: `discover.php --sets @lists/<name>.txt`.

A set list is a named list of MAME sets to run: a family, a status to retry, or any choice. Lists are shared
by every MAME version.

## Creating a list

On **Set lists**:

- **Sets**: paste set names, one per line or separated by spaces or commas; `#` starts a comment.
- **Import a list file**: a plain text file in the same format. The list takes the file's name (characters a list name can't hold
  become `-`) unless you type one.
- **Family**: every set whose name, parent, driver source file or BIOS matches, in MAME's game list.
  For example `sf2` (Street Fighter II and its clones), `capcom/cps1.cpp` (every CPS-1 game), `neogeo`.

The **Results** page puts what its filters show into a list, for example every `found:needs_setup` set: **Replace**, **Add to** or
**Remove from** (see [[Profiler results]]).

The list named `deploy` is the Deploy list: the sets [[Deploy]] copies.

## Using a list

Pick it on the **Profiler** page. Sets typed there are added to it. The run keeps its own copy, so Rerun
repeats the same sets even if the list changes later.

## Editing

Open a list to change its sets, delete it, or profile it. Lists are plain files in the working directory,
`lists/<name>.txt`; the command line takes them too: `discover.php --sets @lists/<name>.txt`.

## Names this MAME version lacks

A list keeps names this MAME version does not know (renamed, removed or misspelled), since lists serve every version. The list page
shows each one with up to five close names of this version (hover one for its title), **Remove** and **Other** (type any set). Pick
what you want and press **Apply**; a name left unpicked stays. A name MAME kept but gave to another set (Double Dragon in 0.289)
can't be spotted this way.

## Prune clones

**Prune clones** on a list's page shows its families (a parent and its clones) with more than one member in the list, each member with
its preview, title, year, manufacturer, driver status and result. Previews come from the snap and titles resources in Settings.

- Untick the variants you don't want and press **Save this page**.
- **Open in MAME** plays the set on a throwaway copy of its Deployment files, without losing your ticks. Quit MAME before opening the
  next one.
- **Keep my picks** takes another list: in every family that list has a set in, only its sets stay; other families are untouched. The
  page says how many sets would leave before you apply it.

# Machines

The Machines page is each set's **Deployment profile**: how your cabinet runs it. MAME's own nvram and cfg are the set's
Deployment files. What the profiler plays is separate: see [[Seeding]]. Publish writes the shape into gameData (which LEDSpicer's emitter reads) and trims credits.dat (which the coinop plugin reads) to the same players.

A profile covers only the settings that change what lights up:

| Setting | What it changes |
|---|---|
| Players | Which players get controls and starts |
| Controllers (Simultaneous, Alternating, Shared) | Whether players who take turns have their own controls or share one set |
| Coin slots | Which coin LEDs exist |

The play mode comes from nplayers.ini, the overrides and your Controllers choice. The cabinet DIP switches (upright or cocktail, one or
two panels) are kept with the profile but do not decide it, because they mean different things per game.

The price (coinage or free play) is set here too, but it is not shape: the plugin reads it live.

## The cabinet, the factory and your changes

**Settings**, Cabinet, holds what is true for the whole cabinet:

| Setting | Effect |
|---|---|
| Most players, Most coin slots | Each set takes the most players, then the most coin slots, within these caps. Both empty: its factory setting |
| Coinage | `coins/credits`, for example `1/1`, or `free`. Free play applies only to sets that offer it; a set whose switches lack the price keeps its factory coinage |

They apply to Deployment only (Machines, gameData): the profiler always tries a set's maximum.

On top of that you only store what differs, set by set. The file is `<work>/config/machines.txt`, in the same line format as the overrides:

```
captaven ps=4
ghouls layout=cocktail panels=2
=puckmanb layout=cocktail
```

A plain set name covers its clones too. `=set` covers that set alone.

## The page

Every set with a shape or price to choose is listed, one row per family (the parent, or the first member listed): its profile now, the
factory shape, and what MAME's own settings (its cfg) say. **N clones** opens the clones: **inherits** takes the family's choices, **own**
has its own line. Filters:

- **Differs from factory**: your changes.
- **Differs from MAME's cfg**: games MAME runs with other settings than their profile. **Write to MAME's cfg for all** puts every set's
  shape and price into MAME's cfg (after changing the cabinet in Settings); **Use MAME's settings for all** goes the other way.
- **Has settings the shape map lacks**: DIP settings the tools can't translate yet (report them).

The search suggests matching sets as you type (`set: title`). Long lists are split into pages (Settings, Rows per page); click Set to sort.

Click a game to edit it (the **overview** link next to its name opens the set's page):

- Pick **Layout**, **Control panels**, **Players**, **Coin slots** and **Price**, then **Save**: it writes `machines.txt` and sets the DIP
  switches in MAME's cfg. A box shows only when the set's switches can change it, its choices stay within the cabinet's caps, and one
  choice can narrow the next. **This set only** keeps the change off its clones. **Reset to factory** removes the game's own lines.
- **Price**: **Cabinet** follows Settings; or pick free play or a price the set offers. For a set without a pricing DIP switch, set or
  check the price in the game's own menu with Launch.
- **Players** appears when no DIP switch sets the players: choose the number, then set the same in the game's own menu (if it has one)
  with Launch.
- **Controllers** appears for games where players take turns. One player has no Controllers choice.
- **Start from Discovery** copies the files saved on [Prepare](Seeding) (NVRAM, CFG) into MAME's own folders, then sets the saved DIP
  switches. When MAME already has files for the set, tick **Replace what MAME has** to start over.
- **Launch** runs MAME with the Deployment files and keeps what you change: <kbd>Tab</kbd> for the DIP switches (or Machine
  Configuration), the game's own menu for the rest, <kbd>Esc</kbd> to quit. It is not a test.
- **Test** runs MAME on a throwaway copy of the files.
- **Use MAME's settings** takes DIP changes made in MAME's menu back into the profile.

The Tools UI writes only the shape, pricing and required DIP switches into MAME's cfg; the rest of the file stays.

## DIP switches the plugin data needs

Some results were found with a DIP switch away from its factory setting, for example Coinage Source = Dipswitch on Mortal Kombat
(`requires` in [[Profiler results]]). Machines writes those settings into MAME's cfg with the set's others, and they win over your choice
for the same switch. A set whose cfg lacks them shows under **Differs from MAME's cfg** until written.

## Deployment files

Plugin test, Deploy and Launch use MAME's own nvram and cfg, never the Discovery seeds.

- **Start them from Discovery** shows when seeded sets have no Deployment files yet, with their count: it copies each one's seed into
  MAME's nvram and cfg and sets its DIP switches. Sets MAME already has files for stay as they are. Do it before Plugin test or Deploy,
  or those sets boot blank.
- **Clean Deployment files** (type DELETE) moves MAME's nvram and per-set cfg to a backup, `nvram_old` and `cfg_old` next to them. MAME's
  `default.cfg` (its global settings) and your Machines choices stay. One backup is kept: the next clean replaces it, and the page shows
  its date.
- **Restore from backup** copies files back over what MAME has: for one set (on the set), every set in the backup, or a list's sets.

## Set up once

1. Set the cabinet in **Settings**.
2. On Machines, change the games that need something else.
3. Pick **Differs from MAME's cfg** and press **Write to MAME's cfg for all**.
4. Publish.

If MAME already runs each game the way you want, press **Use MAME's settings for all** in step 3 instead.

After any later change in MAME, the Dashboard and Publish say how many games differ. Repeat steps 3 and 4.

## When to profile again

The profiler's results keep the players it found. Going to **fewer** players needs only a new publish: the extra players are left out of gameData and credits.dat. Going to **more** players than the results hold, or changing coin slots, needs a new profile. Publish lists those games.

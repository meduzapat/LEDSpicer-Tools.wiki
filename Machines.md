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

Coinage and free play are not shape: the plugin reads them live.

## Factory and your changes

Every game starts at its **factory** shape, from its DIP switches' defaults. You only store what differs. The file is `<work>/config/machines.txt`, in the same line format as the overrides:

```
captaven ps=4
ghouls layout=cocktail panels=2
=puckmanb layout=cocktail
```

A plain set name covers its clones too. `=set` covers that set alone.

## The page

Every set with shape DIP switches or more than one player is listed: what is published now, the factory shape, and what MAME's own settings (its cfg) say. Filters:

- **Differs from factory**: your changes.
- **Differs from MAME's cfg**: games MAME runs with other settings than their profile. **Use MAME's settings for all** copies them into the profiles.
- **Has settings the shape map lacks**: DIP settings the tools can't translate yet (report them).

The search suggests matching sets as you type (`set: title`). Long lists are split into pages (Settings, Rows per page); click Set to sort.

Click a game to edit it (the **overview** link next to its name opens the set's page):

- Pick the DIP settings and **Save**: it writes `machines.txt` and sets the DIP switches in MAME's cfg. **This set only** keeps the change off its clones. **Reset to factory** removes the game's own lines.
- **Players** appears when no DIP switch sets the players: choose the number, then set the same in the game's own menu (if it has one)
  with Launch.
- **Controllers** appears for games where players take turns. One player has no Controllers choice.
- **Start from Discovery** copies the files saved on [Prepare](Seeding) (NVRAM, CFG) into MAME's own folders, then sets the saved DIP
  switches. Tick **Replace what MAME has** to start over.
- **Launch** runs MAME with the Deployment files and keeps what you change: <kbd>Tab</kbd> for the DIP switches (or Machine
  Configuration), the game's own menu for the rest, <kbd>Esc</kbd> to quit. It is not a test.
- **Test** runs MAME on a throwaway copy of the files.
- **Use MAME's settings** takes DIP changes made in MAME's menu back into the profile.

The Tools UI writes only the shape DIP switches into MAME's cfg; the rest of the file stays.

## Set up once

1. Set the DIP switches in MAME the way your cabinet runs each game.
2. On Machines, pick **Differs from MAME's cfg** and press **Use MAME's settings for all**.
3. Publish.

After any later change in MAME, the Dashboard and Publish say how many games differ. Repeat steps 2 and 3.

## When to profile again

The profiler's results keep the players it found. Going to **fewer** players needs only a new publish: the extra players are left out of gameData and credits.dat. Going to **more** players than the results hold, or changing coin slots, needs a new profile. Publish lists those games.

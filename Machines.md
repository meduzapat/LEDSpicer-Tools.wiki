# Machines

The Machines page keeps each game's **machine profile**: how your cabinet runs it. Publish writes it into gameData (which LEDSpicer's emitter reads) and trims credits.dat (which the coinop plugin reads) to the same players.

A profile covers only the settings that change what lights up:

| Setting | What it changes |
|---|---|
| Layout (upright or cocktail) | Players taking turns: a cocktail gives each player their own controls |
| Control panels (one or two) | Players taking turns: on player 1's controls (one panel) or their own (two) |
| Players | Which players get controls and starts |
| Coin slots | Which coin LEDs exist |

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

The list shows every game with shape DIP switches: what is published now, the factory shape, and what MAME's own settings (its cfg) say. Filters:

- **Differs from factory**: your changes.
- **Differs from MAME's cfg**: games MAME runs with other settings than their profile. **Use MAME's settings for all** copies them into the profiles.
- **Has settings the shape map lacks**: DIP settings the tools can't translate yet (report them).

Click a game to edit it:

- Pick the DIP settings and **Save**. **This set only** keeps the change off its clones. **Reset to factory** removes the game's own lines.
- **Open in MAME** runs the game. Press <kbd>Tab</kbd>, set the DIP switches (or Machine Configuration), then quit with <kbd>Esc</kbd>. MAME saves them to its cfg, and **Use MAME's settings** copies them into the profile.

The Tools UI reads MAME's cfg and never writes it.

## Set up once

1. Set the DIP switches in MAME the way your cabinet runs each game.
2. On Machines, pick **Differs from MAME's cfg** and press **Use MAME's settings for all**.
3. Publish.

After any later change in MAME, the Dashboard and Publish say how many games differ. Repeat steps 2 and 3.

## When to profile again

The profiler's results keep the players it found. Going to **fewer** players needs only a new publish: the extra players are left out of gameData and credits.dat. Going to **more** players than the results hold, or changing coin slots, needs a new profile. Publish lists those games.

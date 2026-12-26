The **Results** page lists, for the MAME in Settings, what the [[Profiler]] found for each set. Filter by status or search a set, a
family or a title (typing suggests matching sets as `set: title`), and click a column title to sort by it (again for descending). Long
results are split into pages (Settings, Rows per page).

## Choosing the sets

**Source** picks the sets to show:

| Source | Sets |
|---|---|
| Results | The profiler's results, the default |
| ROM set | Every runnable machine whose ROMs, or its parent's, are in the rompath, without BIOS, device and mechanical machines or ignored sets |
| List | Any saved [set list](Set-lists) |

Sets without a result show an empty status. ROM set counts a clone as present when its parent's zip is there: right for merged sets, too
many for split ones.

Once a game state search has run (see Game state below), a second filter picks sets by its outcome, or those without one.

**Filters**: category (starts with, from catver.ini), year from and to, manufacturer (contains), minimum driver status, and in or not in
a list. A set this MAME version does not know passes only the list filter.

**The list row** acts on the sets shown: type or pick a list name, then **Replace** (the list becomes these sets), **Add to** (creates
the list if needed) or **Remove from**. **Add to Deploy** adds them to the [[Deploy]] list.

**Forget N results** drops the results, game state included, of every profiled set the filters show; tick its box first (see Forgetting a
result below).

**Columns** chooses which columns show; the less used ones (cpu, address, encoding, dips...) are off at first. **Expand** widens the
table to the whole window; otherwise it scrolls sideways. The browser remembers both.

## A set's page

Every set name in the interface (Results, Publish, Prepare, Plugin test, the **overview** link on Machines) opens the set's page. It
shows the set's result, its last plugin test, what is saved for Discovery and its machine profile side by side, with **Profile now**,
**Forget result**, **Add to Deploy**, **Test plugin**, **Prepare** and **Machine profile**. **Test plugin** and **Prepare** open MAME at
once and come back to the set's page when done. Below that are every result field and, for errors, MAME's log.
**Back to …** returns to the page you came from, with its filter and page.

## Forgetting a result

A new run tries the set's old counter first, so a wrong one can come back. **Forget result** on the set's page, or **Forget N results**
on Results, drops the set's result and game state for the MAME in Settings: the next run searches it afresh. A wrong result of its
parent, or in the **Hints from** version, can still bring the old counter back. Not available while a run is in progress.

## Status

| Status:reason | Meaning | What to do |
|---|---|---|
| `success` | Counter found and a start spent credits | Verify it |
| `success:override` | Found, completed from the reviewed overrides | Verify it |
| `success:partial` | The time limit ended the run; the players proven before it are kept | Usually fine; a rerun may find more players |
| `success:fewer_players` | Fewer players proven than the game has; its players setting may live in NVRAM | [Prepare](Seeding) it with the most players, profile again |
| `success:shape_fallback` | Profiled at the factory settings; the widest machine (most players and coin slots) failed | Verify it |
| `success:fewer_than_dip` | Fewer players proven than its players DIP switch sets | Worth a look |
| `found:coinage_mismatch` | The profiler set 1 coin 1 credit, but the counter it found reads another coinage: a misread | Report it |
| `found:no_spend` | Counter found, but no input spent a credit: coins buy time or health, the coin starts the game, or the start was missed | Usually not a bug |
| `found:no_start` | Counter found, but the presses only changed bytes that follow the inputs | Profile again later; report it if it stays |
| `found:no_reaction` | Nothing changed with the coins | Usually a game that needs a [seed](Seeding) |
| `found:needs_setup` | Still deaf after a power cycle: a first-boot setup is needed, or the game does not work | Make a [seed](Seeding) |
| `found:implausible` | A coin slot added more credits than a coin can | Not usable |
| `found:freeplay_only`, `found:no_coin_field` | Nothing to profile | — |
| `error:timeout` | A time limit ended the run before anything was proven | Retry errors, or more emulated seconds |
| `error:missing_files` | ROMs or CHDs missing | Add them, retry errors |
| `error:fatal`, `error:exit_N`, `error:script` | MAME failed or crashed | See the set's log |

**verified** says whether a second run confirmed the result. Only verified successes go into credits.dat.

## Main fields

| Field | Meaning |
|---|---|
| method | Where the location came from: `search`, or a hint (`previous_version`, `parent`, `family`) that was confirmed again |
| cpu, space, address, size, encoding | Where the credits are and how they are written; one value per player, separated by `\|`, when the players have their own credits |
| coins_per_credit | Coinage per coin slot, `coins/credits` |
| credit_scope | `shared` (one credit pool) or `per_player` (each player's coin slot feeds their own credits) |
| start_field, start_cost | The input that starts each player and the credits it takes, separated by `\|` |
| freeplay, freeplay_default, dips | The switches the plugin reads at launch |
| power_cycle | The set only answered after a restart with its saved NVRAM |
| encoding `text/N` | The on-screen credit text: 2 cells N bytes apart (negative: right to left). Read only while shown |
| requires | DIP settings the result was profiled with (`port/mask=setting;...`). [[Machines]] writes them into MAME's cfg; the plugin warns when they differ |
| date | When the result was found; empty for results older than this column |
| game, game_at | The game state search's outcome, and where the byte is with its idle and playing values |

## Game state

The [[Profiler]]'s **Find game state** looks for the byte that tells attract from play. The set's page shows its outcome under Result.

| Outcome | Meaning |
|---|---|
| `success` | Found; it goes into credits.dat at the next Publish |
| `found:no_candidates` | No byte held still in attract and changed for play |
| `found:no_end` | The game did not end by itself within 12 minutes |
| `found:unconfirmed` | The second game did not repeat the first |
| `found:unsteady` | The two games ended more than 30 seconds apart |

## Profiles

How the game spends credits; the plugin decides from it when a player has started.

| Profile | Game |
|---|---|
| press | A start button spends the credit (most games) |
| press_timer | As press, and a timer also starts the game when nobody presses |
| coin | The coin itself buys the play; Start continues |
| extend | Coins buy health or time; Start joins (Gauntlet) |
| pool | Coins wait per player until a start turns them into lives (TMNT, The Simpsons) |

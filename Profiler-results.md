The **Results** page lists, for the MAME in Settings, what the [[Profiler]] found for each set. Filter by status or
search a set or family; a set's page shows every field and, for errors, MAME's log. **Save these sets as a
list** turns the filtered sets into a [set list](Set-lists), for example to retry them.

## Status

| Status:reason | Meaning | What to do |
|---|---|---|
| `success` | Counter found and a start spent credits | Verify it |
| `success:override` | Found, completed from the reviewed overrides | Verify it |
| `success:partial` | The time limit ended the run; the players proven before it are kept | Usually fine; a rerun may find more players |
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
| requires | DIP settings the result was profiled with (`port/mask=setting;...`); the plugin warns when they differ |

## Profiles

How the game spends credits; the plugin decides from it when a player has started.

| Profile | Game |
|---|---|
| press | A start button spends the credit (most games) |
| press_timer | As press, and a timer also starts the game when nobody presses |
| coin | The coin itself buys the play; Start continues |
| extend | Coins buy health or time; Start joins (Gauntlet) |
| pool | Coins wait per player until a start turns them into lives (TMNT, The Simpsons) |

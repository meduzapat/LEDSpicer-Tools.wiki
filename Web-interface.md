The web interface runs the tools from a browser on the computer that has MAME. It needs no web server:
PHP serves it.

## Starting it

    php ~/LEDSpicer-Tools/ui/serve.php --work ~/ledspicer-work

Open http://127.0.0.1:16164/ on the same computer. Ctrl+C stops the interface. Runs it started keep going
without it, and closing the browser never stops them.

The terminal stays quiet: it shows only the start line and errors, one line each (`[500] GET /page: message`).
Times on every page are in the computer's time zone (`TZ` if set, else the system's).

## The working directory

`--work` names the directory for everything the tools and the interface write; it is created when missing.
Keep the same one when you move to a new MAME: the old version's results can then serve as hints.

| Path | Content |
|---|---|
| `settings.ini` | Listen address and port, login, runs kept, profiler jobs, the MAME directory and output paths |
| `results/mame_<version>/` | Profiler results, [[Plugin test]] results, logs and credits.dat per MAME version |
| `cache/` | MAME's machine list, built when MAME changes (see below) |
| `seeds/` | First-boot setups, shared by a family's sets on the same hardware: `nvram/<set>/`, `cfg/<set>.cfg`, the review and the open sessions (see [[Seeding]]) |
| `seeds_old/`, `pack_old.tar.xz` | The backups Clean Prepare files and a Setup pack import leave |
| `config/` | Your own `ignore.txt`, `overrides.txt`, `tuning.txt` and `seeding.txt` lines, read after the tools' own, and the machine profiles (`machines.txt`) |
| `lists/` | [[Set lists]] |
| `runs/` | The run in progress and the latest ended ones (see [[Runs]]) |
| `output/` | gameData.xml and the published credits-<version>.dat files |

## Pages

| Page | Use |
|---|---|
| Dashboard | What needs a hand (see below), what is running, what ended since the last visit, the results and the run history ([[Runs]]) |
| Profiler | Start the [[Profiler]] |
| Results | [[Profiler results]] per set, filters, lists from what they show |
| Set lists | [[Set lists]]: import, review and prune |
| Prepare | [[Seeding]]: setups by hand for the profiler, and what is saved for Discovery |
| Plugin test | [[Plugin test]]: a set in MAME with the coinop plugin, checked against what it reports |
| Machines | [[Machines]]: how your cabinet runs each set |
| Publish | [[Publish]] gameData and credits.dat together |
| Deploy | [[Deploy]]: copy what the cabinet needs into one directory |
| Settings | The MAME directory and its support files ([[MAME versions]]), address, port, login, runs kept, rows per page, profiler jobs, the cabinet, Deploy, the setup pack |

A button you press shows a spinner until the next page arrives, and its form's other buttons wait, so nothing is sent twice.

## The Dashboard's To do

One table lists what needs a hand: each kind with its count, a link to its sets and, where one action clears it, a button. Kinds with
nothing to do are left out; an empty list says **Nothing needs you**.

| Kind | Button |
|---|---|
| Needs a first-boot setup | On [Prepare](Seeding) |
| Fewer players than the game offers | On [Prepare](Seeding) |
| Seed newer than the result, or no result | **Profile them** |
| Seeded, without Deployment files | **Start from Discovery** (see [[Machines]]) |
| Verified, game state not searched | **Find game state** (see [[Profiler]]) |
| MAME's cfg differs from Machines | On [[Machines]] |
| Plugin test failed | On [[Plugin test]] |
| Published files behind | **Publish now** (see [[Publish]]) |

**Bring up to date** does the automatic part in one run: it profiles the sets whose seed is newer than their result, verifies them,
searches their game state, publishes gameData and credits.dat to the saved paths, then runs the automatic plugin test on those sets. With
no such sets it only publishes. It stops at the first step that fails.

## After a MAME update

The tools read MAME's machine list once per MAME binary and keep it in the working directory's cache. The first page you open after MAME
changes shows **MAME cache** with a progress bar (MAME writing its list, then machines read); it takes under a minute, and the page you
asked for opens by itself. Settings and runs never wait for it. If the build fails, the page shows the error and a **Retry** button.

## Settings

- **Listen address and port**: 127.0.0.1:16164 by default; applied on the next start.
- **Runs kept**: ended runs kept in the history, 10 by default; older ones are deleted.
- **Rows per page**: how many rows every long table shows per page, 500 by default.
- **Profiler jobs**: MAME processes per profiler run, filled into the Profiler form and used by Profile now.
  Empty uses one per CPU core; lower it if big sets run out of memory (8 is safe on 32 GB).
- **Cabinet**: the most players, the most coin slots and the coinage of your cabinet, for Machines and gameData (see [[Machines]]).
- **Username / Password**: see Security
- **Deploy directory**: where [[Deploy]] writes (absolute path).
- **Resources**: one row per source directory with its type (snap, titles, marquees, movies...); several rows of one type are tried in
  order. For each set Deploy copies `<set>.*` and the `<set>/` directory from the first source holding any. A source missing when Deploy
  runs is skipped. Snap and titles images also show as previews on the Prune page.

Every field and button explains itself on hover. A required field left empty gets a red border when you press the button, with the
browser's own message; the border clears as you type.

## Setup pack

A setup pack is this cabinet's setup in one .tar.xz, to apply to other cabinets or keep as a backup: the cabinet settings, your
`config/` lines (Machines, ignore, overrides, tuning, seeding guide, shapes), the lists and the seeds. Paths, login, Deploy resources,
results and MAME's own files are not in it.

In **Settings**, under Setup pack:

- **Export** downloads it.
- **Import** replaces this setup with the pack's. The current one is saved first as `pack_old.tar.xz` in the working directory: import
  that file to go back. After an import, press **Bring up to date** on the Dashboard.

From the command line:

    php ~/LEDSpicer-Tools/ui/pack.php --work ~/ledspicer-work --export setup.tar.xz
    php ~/LEDSpicer-Tools/ui/pack.php --work ~/ledspicer-work --import setup.tar.xz

## Security

The interface can start programs on this computer. It only answers requests addressed to an IP address,
`localhost` or the configured address, and only accepts forms sent from its own pages, so other web sites
open in your browser can't use it.

By default it listens on 127.0.0.1, so only this computer can reach it. With another listen address,
Settings shows **Username** and **Password**: with both set, other computers must log in; this computer
never asks. Leave the password empty to keep the saved one; clear the username to turn the login off.
The login is not encrypted: on an untrusted network keep the address at 127.0.0.1 or use a firewall.
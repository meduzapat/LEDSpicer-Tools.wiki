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
Keep the same one for every MAME version: the profiler uses each version's verified results to speed up the next.

| Path | Content |
|---|---|
| `settings.ini` | Listen address and port, runs kept, profiler jobs, MAME versions and output paths |
| `results/mame_<version>/` | Profiler results, logs and credits.dat per MAME version |
| `cache/` | MAME's game list per version, built on the first run (slow once) |
| `seeds/` | First-boot setups: `nvram/<set>/`, `cfg/<set>.cfg`, the review and the open sessions (see [[Seeding]]) |
| `config/` | Your own `ignore.txt`, `overrides.txt` and `tuning.txt` lines, read after the tools' own |
| `lists/` | [[Set lists]] |
| `tests/` | [[Plugin test]] results, `<version>.tsv`, and the test in progress |
| `runs/` | The run in progress and the latest ended ones (see [[Runs]]) |
| `output/` | gameData.xml and the published credits-<version>.dat files |

## Pages

| Page | Use |
|---|---|
| Dashboard | What is running, what ended since the last visit, results per version |
| Profiler | Start the [[Profiler]] |
| Runs | [[Runs]] in progress and history |
| Results | [[Profiler results]] per version and set |
| Compare | Two versions' results side by side |
| Set lists | [[Set lists]] |
| Seeds | [[Seeding]]: first-boot setups by hand, and the seed list |
| Plugin test | [[Plugin test]]: a set in MAME with the coinop plugin, checked against what it reports |
| gameData | [[gameData]] |
| Publish | [[Publish]] credits.dat per version |
| MAME versions | [[MAME versions]] |
| Settings | Address, port, runs kept, profiler jobs |

## Settings

- **Listen address and port**: 127.0.0.1:16164 by default; applied on the next start.
- **Runs kept**: ended runs kept in the history, 10 by default; older ones are deleted.
- **Profiler jobs**: MAME processes per profiler run, filled into the Profiler form and used by Profile now.
  Empty uses one per CPU core; lower it if big sets run out of memory (8 is safe on 32 GB).
- **Username / Password**: see Security

Every field and button explains itself on hover.

## Security

The interface can start programs on this computer. It only answers requests addressed to an IP address,
`localhost` or the configured address, and only accepts forms sent from its own pages, so other web sites
open in your browser can't use it.

By default it listens on 127.0.0.1, so only this computer can reach it. With another listen address,
Settings shows **Username** and **Password**: with both set, other computers must log in; this computer
never asks. Leave the password empty to keep the saved one; clear the username to turn the login off.
The login is not encrypted: on an untrusted network keep the address at 127.0.0.1 or use a firewall.
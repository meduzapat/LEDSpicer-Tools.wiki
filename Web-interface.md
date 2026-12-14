The web interface runs the tools from a browser on the computer that has MAME. It needs no web server:
PHP serves it.

## Starting it

    php ~/LEDSpicer-Tools/ui/serve.php --work ~/ledspicer-work

Open http://127.0.0.1:16164/ on the same computer. The terminal shows the server's log; Ctrl+C stops the
interface. Runs it started keep going without it, and closing the browser never stops them.

## The working directory

`--work` names the directory for everything the tools and the interface write; it is created when missing.
Keep the same one for every MAME version: the profiler uses each version's verified results to speed up the next.

| Path | Content |
|---|---|
| `settings.ini` | Listen address and port, runs kept, MAME versions and output paths |
| `results/mame_<version>/` | Profiler results, logs and credits.dat per MAME version |
| `cache/` | MAME's game list per version, built on the first run (slow once) |
| `seeds/` | First-boot setups: `nvram/<set>/`, `cfg/<set>.cfg`, the review and the open sessions (see [[Seeding]]) |
| `config/` | Your own `ignore.txt`, `overrides.txt` and `tuning.txt` lines, read after the tools' own |
| `lists/` | [[Set lists]] |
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
| gameData | [[gameData]] |
| Publish | [[Publish]] credits.dat per version |
| MAME versions | [[MAME versions]] |
| Settings | Address, port, runs kept |

## Settings

- **Listen address and port**: 127.0.0.1:16164 by default; applied on the next start.
- **Runs kept**: ended runs kept in the history, 10 by default; older ones are deleted.

The interface can start programs on this computer and has no login: keep the address 127.0.0.1 unless
the network is trusted.

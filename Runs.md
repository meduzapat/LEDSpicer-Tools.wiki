Profiler, gameData and Publish work runs in the background as a run. One run at a time.

## Following a run

The run page shows the progress per MAME version (sets done, counts by result, the last set) and the log,
updated every 2 seconds. Closing the browser or stopping the interface does not stop the run; open the page
again to see where it is.

## Buttons

| Button | Effect |
|---|---|
| Stop | Stops the run. The profiler finishes the sets in progress; running the same thing again continues where it stopped. |
| Rerun | Starts the same run again, with the same sets. |
| Pack | Downloads the run as a .tar.xz: its log and, per version, the results, credits.dat and the logs of its sets. Use it to share a run for analysis. |
| Delete | Removes an ended run from the history. |

## States

| State | Meaning |
|---|---|
| running | In progress |
| finished | Ended by itself; the exit code is 0 when all went well |
| stopped | Ended by Stop |
| killed | Ended without either, for example by a reboot |

## History

When a run has ended, the Dashboard shows its summary on the next visit and moves it to the history on the
**Runs** page. The newest 10 ended runs are kept (Settings: runs kept); older ones are deleted.

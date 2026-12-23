Profiler, Publish and Deploy work runs in the background as a run. One run at a time.

## Following a run

The run page shows the progress (sets done, elapsed time, time per set, time left and the
expected end, counts by result, the last set) and the last 20 lines of the log, updated every 2 seconds.
A run with several steps (a profile followed by verify) shows each step with its own progress; a step starts
only when the one before ended by itself. **Full log** opens the whole log in a new tab. Time per set is wall time with all jobs together. Closing the browser or stopping the interface does not stop the run; open the page
again to see where it is.

**Back to …** at the top returns to the page that started the run (Profiler, Prepare, Publish or a set's page).

## Buttons

| Button | Effect |
|---|---|
| Stop | Stops the run. The profiler finishes the sets in progress; running the same thing again continues where it stopped. |
| Rerun | Starts the same run again, with the same sets. |
| Pack | Downloads the run as a .tar.xz: its log, the results, credits.dat and the logs of its sets. Use it to share a run for analysis. |
| Delete | Removes an ended run from the history. |

## States

| State | Meaning |
|---|---|
| running | In progress |
| finished | Ended by itself; the exit code is 0 when all went well |
| stopped | Ended by Stop |
| killed | Ended without either, for example by a reboot |

## History

When a run has ended, the Dashboard shows its summary on the next visit and moves it to the history, listed
on the Dashboard too. The newest 10 ended runs are kept (Settings: runs kept); older ones are deleted.

Deploy copies what your cabinet needs into one directory, for the sets of the **Deploy list** only. Add sets with **Add to Deploy** on a
set's page or on Results; the list is an ordinary [set list](Set-lists) named `deploy`, so it outlives MAME versions.

The directory is set in Settings, under Deploy (see [[Web interface]]). Each part gets its own subdirectory:

| Part | What is copied |
|---|---|
| ROMs | Each set's ROMs with its parent, BIOS and devices |
| CHDs | The CHDs the set needs |
| NVRAM, CFG | MAME's own nvram and cfg: the Deployment files (see [[Machines]]) |
| Resources | Artwork, snaps, videos... from the sources in Settings |
| gameData and credits.dat | As published (see [[Publish]]); tick **gameData and credits.dat with only the Deploy list's sets** to trim both to the list |

The page warns when published files are behind (see [[Publish]]). Seeded sets without Deployment files boot blank: start them on
[[Machines]] first.

Untick a part to leave it alone. Files already there and unchanged are kept, so a second Deploy is fast; files of sets no longer in the
list are removed.

At the end, `mame -verifyroms` checks the copied ROMs, and the run's log lists any set it calls bad or missing.

Resources missing for a set are listed in `missing-resources.tsv` in the Deploy directory (type, set, file name), and the page says how
many.

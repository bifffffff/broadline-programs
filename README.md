# Broadline programs

Training programs the Broadline app downloads with **Settings › Check for updates**.

- `index.json` lists every program: id, name, file, version and the file's SHA-256.
- `programs/*.json` are the program files, in the app's program format.

The app checks every file against its safety rules before saving it. A file that fails is refused, and the program already on the phone stays.

To change a program: edit its file, bump `version` in `index.json`, and update the `sha256`.

Program files use format 2 (Broadline build 68 and later): supersets of 2 or 3 lifts at one station, uneven set counts inside a superset (2 + 3), lifts may list `warmupSets`, and `walkMinutes` sets the warm-up walk (per program, ramp week or day). Builds 67 and older can't read these files.

# Broadline programs

Training programs the Broadline app downloads with **Settings › Check for updates**.

- `index.json` lists every program: id, name, file, version and the file's SHA-256.
- `programs/*.json` are the program files, in the app's program format.

The app checks every file against its safety rules before saving it. A file that fails is refused, and the program already on the phone stays.

To change a program: edit its file, bump `version` in `index.json`, and update the `sha256`.

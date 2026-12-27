# updates/

The update feed of **Spark Live Schedules**. The plug-in checks `latest.json` at most once a day (when the command `SPKSCHEDULES` runs; it can be switched off in the
app or with `SPARK_SCHEDULES_NO_UPDATE=1`), and downloads the installer named in it when its version is newer than the installed one.

```json
{"version":"1.0.1","url":"Spark.Schedule-Setup-1.0.1.exe","sha256":"<64 hex digits>","size":12345678,"published":"2026-12-17","notes":"..."}
```

- `url` is relative to this file (or an absolute https address on this host). `"url": null` (as in the current file for 1.0.0) means "nothing to download, this is the current version".
- The app verifies `size` and `sha256` before it ever starts the installer; a mismatch discards the download.
- Installers are `Spark.Schedule-Setup-<version>.exe` (GitHub Pages files must stay below 100 MB). Only the newest two are kept.

**Do not edit by hand.** Release from the Spark.Schedule checkout:

```
.\build\Build-Installers.ps1 -Version 1.0.1
python tools/publish-update.py artifacts ../spark.schedule.pages    # copies the installer and latest.json here, validates the hash, prunes old installers
python tools/sync-pages.py ../spark.schedule.pages
python ../spark.schedule.pages/tools/check-links.py
```

then commit and push this repository. To withdraw a release publish the previous `latest.json`.

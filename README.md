# Spark Schedules - Pages

Static GitHub Pages site for **Spark Schedules** (Revit-style schedules for AutoCAD and Civil 3D 2022-2027). The source code is in `braileee/Spark.Schedule`.
No build step, no external resources (no CDN fonts or scripts).

Published at <https://braileee.github.io/Spark.Schedule.Pages/>

| URL | File | Origin |
|---|---|---|
| `/` | `index.html` | hand-written product / publish page |
| `/help/` | `help/index.html` | generated: `docs/Help/index.html` of Spark.Schedule |
| `/privacy-policy.html` | `privacy-policy.html` | generated: `docs/Help/PrivacyPolicy.html` |
| `/eula.html` | `eula.html` | generated: `docs/EULA.txt` |
| `/#support` | `index.html`, section `support` | hand-written |
| `/updates/latest.json` | `updates/latest.json`, `updates/Spark.Schedule-Setup-<version>.exe` | the app's update feed, written by `tools/publish-update.py` of Spark.Schedule (see `updates/README.md`) |

`assets/site.css` is the one stylesheet (light / dark via `prefers-color-scheme`). `404.html`, `robots.txt` and `.nojekyll` are standard Pages files.
The Autodesk App Store form and the bundle manifest (`PackageContents.xml`) use these URLs.

## Enable GitHub Pages

Settings > Pages > *Build and deployment* > Source: *Deploy from a branch* > Branch `main`, folder `/ (root)`. A private repository needs a paid GitHub plan for Pages
(otherwise make the repository public).

## Update from Spark.Schedule

In the Spark.Schedule checkout, after changing `docs/` or `store/`:

```
python tools/sync-pages.py ../spark.schedule.pages
python ../spark.schedule.pages/tools/check-links.py     # links, assets, well-formed HTML
```

then commit and push this repository. `index.html`, `assets/site.css`, `404.html` and `assets/screenshots/` are maintained by hand. When the app is published, replace the
`#app-store` link in `index.html` with the listing URL, add the support e-mail address (see the comment in the support section) and the screenshots (`assets/screenshots/README.md`).

# Pomodoro Timer: an example Turtle Extension

A focus timer for Turtle Shell's top bar and quick settings. It's meant to be
read: `extension.js` shows the Turtle Extension API (apiVersion 1) and
`timer.js` holds the timer logic.

## Install

In Turtle Shell, open **Settings → Extensions → + → GitHub Repository…** and enter
`project-turtle/turtle-pomodoro` (or paste `https://github.com/project-turtle/turtle-pomodoro`),
or run:

```sh
turtle-ext install github:project-turtle/turtle-pomodoro
```

It follows the latest release and updates itself once a day. To stay on one
release, pin its tag: `github:project-turtle/turtle-pomodoro@v1.0.0`.

## Develop

From a clone of this repository:

```sh
turtle-ext link .                      # loads it from this folder
turtle-ext watch com.example.pomodoro  # reload whenever a file changes
turtle-ext logs com.example.pomodoro --follow
```

The control shows up in quick settings the first time (a notification says
so; Edit Layout… moves it to the top bar). Right-click it for its settings and
**Reload Extension**; turn on Auto Reload with `turtle-ext watch` or in
Settings → Extensions.

## What it uses

| API | Where |
|---|---|
| `ctx.registerControl({...})` | the Pomodoro control (toggle, menu, text, status icon) |
| `createIndicatorActor()` | the progress ring (an `St.DrawingArea`) in the top bar |
| `buildMenu(menu)` | Start/Pause, Skip, Reset, focus length, a custom row (`menu.addWidget`) |
| `getContextSettings()` | right-click settings |
| `handle.rebuildMenu()`, `handle.notifyContextSettingsChanged()` | after the focus length changes |
| `ctx.store` | durations, notifications, and the timer's state (kept across reloads) |
| `ctx.addInterval()` | the 1-second tick (removed by itself on disable) |
| `ctx.notify()`, `ctx.log()` | end of a phase |

## Releasing

1. Bump `"version"` in `manifest.json` and commit it.
2. Tag the commit `v<version>` and push the tag:

   ```sh
   git tag v1.0.1 && git push origin main v1.0.1
   ```

The [Release workflow](.github/workflows/release.yml) checks that the tag
matches the manifest, builds `com.example.pomodoro-<version>.turtle-ext` with
`scripts/package.sh` (a ZIP of the committed files, minus the paths marked
`export-ignore` in `.gitattributes`), and publishes it as a GitHub release.
Installed copies pick it up on their next daily update check
(`turtle-ext update` checks now).

To build a package locally: `scripts/package.sh` (installs with
`turtle-ext install <file>.turtle-ext`).

## License

GPL-2.0-or-later (see `LICENSE`).

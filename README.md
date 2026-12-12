# es-theme-mo-pixel

An Adventure Time version of the EmulationStation theme [pixel](https://github.com/RetroPie/es-theme-pixel) by Rookervik, made for the BMO handheld (a Raspberry Pi in a 3D-printed BMO case running RetroPie). It flattens the color palette, swaps in a custom pixel font and adds Adventure Time collections (BMO, Enchiridion, Marceline, Prismo, Gunter, Lich, Hambo) plus game-series collections. It's built for small 4:3 screens.

The theme's own notes, with the full collection list, are in [readme.txt](readme.txt).

## Where it fits

This repo is one of three BMO handheld pieces. All three are submodules of [circuit-shield.workspace](https://github.com/claytonsulby/circuit-shield.workspace), under `packages/bmo/`:

```
circuit-shield.workspace/
└── packages/bmo/
    ├── rpi-bmo-setup/              # Pi configs, scripts and RetroPie menu
    ├── es-theme-mo-pixel/          # this theme
    └── cpp-guardians-of-Sunshine/  # the BMO game
```

## Install

Clone this repo into EmulationStation's themes folder on the Pi, then run [install.sh](install.sh) from it (optionally pass a branch name). It resets the folder to the latest commit, so local changes are lost, and copies the splash screens, screensavers and videos into `~/RetroPie/`.

```
sudo ./install.sh
```

## Status

Kept in the December 2026 repo cleanup. Forked from [RetroPie/es-theme-pixel](https://github.com/RetroPie/es-theme-pixel). Last pushed February 23, 2026.

## Claude rules

`.claude/settings.json` turns on the `workspace-standards` and `anything-apps` plugins from [claude-plugins](https://github.com/claytonsulby/claude-plugins), so Claude Code follows the same workspace rules here as in the other repos.

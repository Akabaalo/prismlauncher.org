---
title: CatPacks
---

## Installation

The CatPacks folder location is as follows:

- on **Windows:** `%appdata%\PrismLauncher\catpacks`
- on **Mac:** `~/Library/Application Support/PrismLauncher/catpacks`
- on **Linux:** `~/.local/share/PrismLauncher/catpacks`
- on **Flatpak:** `~/.var/app/org.prismlauncher.PrismLauncher/data/PrismLauncher/catpacks`

After you move the CatPack to the mentioned folder restart Prism Launcher, then open the global settings.
In the Launcher section, click the User Interface tab, and under Cat, choose the newly added CatPack.
Click the Close button, and enjoy your CatPack.

## CatPack Types

### 1. Simple CatPack

The most basic CatPack is a simple image(that's all).

### 2. Advanced CatPack

Is a folder that contains a `catpack.json` file and some images.

For example, the structure of a CatPack is as follows:

```text
└── test_catpack
    ├── catpack.json
    ├── christmas.png
    ├── oneDay.png
    ├── maxwell.png
    ├── newyear.png
    └── newyear2.png

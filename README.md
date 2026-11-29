# Berath's Blessing: Point Balance

[![Nexus Mods](https://img.shields.io/badge/Nexus_Mods-Download-orange?logo=nexusmods)](https://www.nexusmods.com/pillarsofeternity2/mods/792)

## Overview

Berath's Blessings require points earned by completing in-game achievements. However, even with all DLCs, the maximum achievable points total only 105, while unlocking every available blessing requires 174 points.

**Berath's Blessing: Point Balance** addresses this gap by rebalancing achievement rewards, allowing players to earn enough points to unlock every available blessing after completing all achievements.

## Features

### Current Configuration

- **174 Points (Balanced):** Matches the total cost of all available blessings, allowing players to unlock everything by completing all achievements.

### Other Configurations

Additional configurations are available, each offering increasingly generous achievement rewards:

| Configuration  | Maximum Points | Bonus per Achievement |
| -------------- | -------------: | --------------------: |
| Balanced       |            174 |                    +0 |
| Generous       |            229 |                    +1 |
| Very Generous  |            284 |                    +2 |
| Extra Generous |            339 |                    +3 |

Each configuration is maintained on a separate Git branch. Switch to the corresponding branch to access its version.

### Achievement-Based Rewards

Point adjustments respect Xbox/PlayStation achievement values and difficulty, rather than treating every achievement equally.

## Installation

1. Download the desired configuration from [Nexus Mods](https://www.nexusmods.com/pillarsofeternity2/mods/792).
2. Navigate to your PoE2 mod directory:
   `<Pillars of Eternity II>/PillarsOfEternityII_Data/override/`
3. Create the `override` folder if it doesn't already exist.
4. Extract the downloaded mod folder into the `override` directory.
5. Launch the game.

> Git Alternative: You can also clone this repository directly into your override directory. Switch Git branches to change configurations and use git pull to update.

## Updates & Uninstallation

**Updating:** Remove the previous mod folder before installing the new version to avoid leftover or conflicting files.

**Uninstalling:** Remove the mod folder from the `override` directory.

## Important Notes

- **Install only ONE configuration at a time.** Installing multiple configurations may cause conflicts.
- **DLC compatibility:** The mod includes separate game data files for each DLC. If you don't own a particular DLC, delete its corresponding file from the installed mod folder.

Game data files are located in:

`BerathsBlessingPointBalanceXXX/design/gamedata/`

| File                  | Required Content         |
| --------------------- | ------------------------ |
| `Base.gamedatabundle` | Base game                |
| `BoW.gamedatabundle`  | Beast of Winter          |
| `SSS.gamedatabundle`  | Seeker, Slayer, Survivor |
| `TFS.gamedatabundle`  | The Forgotten Sanctum    |

## Credits

Inspired by neuronek's [Base Game Achievements Give 999 Berath's Blessing Points](https://www.nexusmods.com/pillarsofeternity2/mods/259).

## Links

- [Nexus Mods - Berath's Blessing: Point Balance](https://www.nexusmods.com/pillarsofeternity2/mods/792)
- [GitHub Repository](https://github.com/froggologies/poe2-deadfire-beraths-blessing-point-balance)

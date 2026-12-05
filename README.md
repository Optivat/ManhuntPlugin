# Manhunt

A Spigot plugin for Minecraft Manhunt: one or more **speedrunners** try to beat the Ender Dragon while the **hunters** try to kill them first.

[![SpigotMC](https://img.shields.io/badge/SpigotMC-Manhunt-orange)](https://www.spigotmc.org/resources/manhunt.85645/)
[![Downloads](https://img.shields.io/spiget/downloads/85645?label=downloads)](https://www.spigotmc.org/resources/manhunt.85645/)
[![Version](https://img.shields.io/spiget/version/85645?label=version)](https://www.spigotmc.org/resources/manhunt.85645/)
[![Build](https://github.com/Optivat/ManhuntPlugin/actions/workflows/build.yml/badge.svg)](https://github.com/Optivat/ManhuntPlugin/actions/workflows/build.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

**Download:** [spigotmc.org/resources/manhunt.85645](https://www.spigotmc.org/resources/manhunt.85645/) · **Docs:** [Wiki](https://github.com/Optivat/ManhuntPlugin/wiki)

## Features

- **Hunter's Compass:** hunters get a compass that points to a speedrunner's location. Right-click to track (with a configurable cooldown), and left-click to switch to another speedrunner when there are several.
- **Multiple speedrunners and hunters:** anyone not added as a speedrunner is a hunter.
- **Start countdown:** players are frozen, healed and fed during a configurable countdown, then released together.
- **Team chat:** `/teamchattoggle` switches between all chat and team-only chat.
- **Automatic win detection:** the hunters win when every speedrunner has died, and the speedrunners win when the Ender Dragon dies.
- **Fresh worlds every round:** after a game ends, the plugin deletes the Manhunt overworld, Nether and End and generates new ones.
- **Better piglin bartering:** a configurable chance for piglin barters to give ender pearls.

## Compatibility

| | |
|---|---|
| Server | Spigot / Paper |
| Native version | 1.16 |
| Tested versions | 1.16 – 1.20 |
| Java | 8+ |

## Commands

| Command | Aliases | Permission | Description |
|---|---|---|---|
| `/speedrunner add <player>` | `/runner`, `/speedrunners` | `manhunt.speedrunner` | Make a player a speedrunner |
| `/speedrunner remove <player>` | | `manhunt.speedrunner` | Turn a speedrunner back into a hunter |
| `/speedrunner randomize` | | `manhunt.speedrunner` | Pick a random online player as speedrunner |
| `/manhunt start` | | `manhunt.manhunt` | Start the countdown and begin the hunt |
| `/manhunt stop` | | `manhunt.manhunt` | Stop the current hunt |
| `/teamchattoggle` | | none | Toggle between all chat and team chat |

## Configuration

`plugins/Manhunt/config.yml`:

```yaml
# Seconds of countdown before the manhunt starts
manhunt_start_countdown: 10
# Seconds between Hunter's Compass tracks
compass_cooldown_time: 2
# Internal world counter. Do not edit.
number_worlds: 0
# Ender pearl chance for piglin bartering (percent)
piglin_enderpearl_chance: 50
# Seconds before the worlds reset after a game ends
world_restart_timer: 30
```

## Quick start

1. Drop `Manhunt.jar` into your server's `plugins/` folder and restart.
2. `/speedrunner add <player>` for each speedrunner.
3. `/manhunt start`.

When a round ends, all players are disconnected while new worlds generate. Rejoin after about 20 seconds and add the speedrunners again.

## Building from source

Requires JDK 8+ and Maven.

```bash
git clone https://github.com/Optivat/ManhuntPlugin.git
cd ManhuntPlugin
mvn package
```

The plugin jar is written to `target/`. Every push is also built by [GitHub Actions](https://github.com/Optivat/ManhuntPlugin/actions), and pushing a `v*` tag publishes a GitHub release with the jar attached.

## Feedback

Bug reports and feature requests are welcome through [GitHub Issues](https://github.com/Optivat/ManhuntPlugin/issues) or the [SpigotMC discussion page](https://www.spigotmc.org/resources/manhunt.85645/).

## License

[MIT](LICENSE) © 2020 Arnav Gupta (Optivat)

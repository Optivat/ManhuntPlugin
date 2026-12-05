# Installation

## Requirements

- A Spigot or Paper server, Minecraft **1.16 – 1.20**
- Java 8 or newer (use whatever Java your Minecraft version requires: 17+ for 1.18 and up)

Manhunt works best on a **dedicated server or a server used only for Manhunt**. It creates its own worlds and moves every player who joins into them.

## Steps

1. Download `Manhunt.jar` from [SpigotMC](https://www.spigotmc.org/resources/manhunt.85645/).
2. Put it in your server's `plugins/` folder.
3. Start (or restart) the server. On first load the plugin:
   - creates `plugins/Manhunt/config.yml`, and
   - generates the worlds `Manhunt0` (overworld). The Nether and End (`Manhunt0_nether`, `Manhunt0_the_end`) are created when needed.
4. Join the server. You'll be moved to the Manhunt world automatically.
5. Give the [permissions](Commands-and-Permissions.md) to whoever runs the games (operators already have them).

Next: [How a Round Works](How-a-Round-Works.md).

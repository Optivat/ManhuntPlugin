# Building from Source

Requires a JDK (8 or newer) and Maven.

```bash
git clone https://github.com/Optivat/ManhuntPlugin.git
cd ManhuntPlugin
mvn package
```

The jar is written to `target/`.

## Continuous integration

- **Build** (`.github/workflows/build.yml`) compiles the plugin on JDK 17 and 21 for every push and pull request, and uploads the jar as a workflow artifact.
- **Release** (`.github/workflows/release.yml`) runs when a tag like `v1.2.3` is pushed. It builds the jar and publishes a GitHub release with it attached.

To cut a release:

```bash
git tag v1.2.3
git push origin v1.2.3
```

## Project layout

| Path | Contents |
|---|---|
| `Manhunt.java` | Plugin entry point; loads config and creates the first world |
| `SpeedrunnerCommand.java` | `/speedrunner` |
| `ManhuntStartCommand.java` | `/manhunt start` and `stop`, countdown |
| `ManhuntStart.java` | Lobby rules, joins, team chat, piglin bartering |
| `ManhuntEnd.java` | Deaths, win conditions, portals, world reset |
| `HunterCompass.java` | Compass tracking and cooldown |
| `TeamChatToggle.java` | `/teamchattoggle` |

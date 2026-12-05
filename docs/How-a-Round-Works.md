# How a Round Works

## 1. Lobby

Before a hunt starts, every player who joins is moved to the current Manhunt world. Until the game begins:

- players can't move away from where they stand (they can still look around),
- blocks can't be placed or broken, and
- players don't take damage.

Hunters receive a [Hunter's Compass](Hunters-Compass.md).

## 2. Pick speedrunners

Use `/speedrunner add <player>` (or `/speedrunner randomize`). Everyone else is a hunter.

## 3. Countdown

`/manhunt start` begins a countdown (`manhunt_start_countdown`, 10 s by default) with on-screen titles and sounds. Everyone is healed and fed. When it hits zero, **GO!** and everyone is free to move.

## 4. The hunt

Normal survival rules apply. The Nether and End are generated the first time someone enters a portal. Piglin bartering gives extra ender pearls (see [Configuration](Configuration.md)).

When a speedrunner dies, they become a spectator.

## 5. Win conditions

| Result | Condition |
|---|---|
| **Hunters win** | Every speedrunner has died |
| **Speedrunners win** | The Ender Dragon dies |

## 6. World reset

After a round ends, the plugin waits `world_restart_timer` seconds (30 by default), then:

1. clears every player's inventory, resets them to survival and revokes all advancements,
2. disconnects everyone,
3. deletes the old Manhunt overworld, Nether and End, and
4. generates fresh worlds with the next number.

Wait about 20 seconds before rejoining, then add speedrunners again for the next round.

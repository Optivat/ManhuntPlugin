# Configuration

File: `plugins/Manhunt/config.yml`. Restart the server after editing.

```yaml
manhunt_start_countdown: 10
compass_cooldown_time: 2
number_worlds: 0
piglin_enderpearl_chance: 50
world_restart_timer: 30
```

| Option | Default | Description |
|---|---|---|
| `manhunt_start_countdown` | `10` | Seconds of countdown after `/manhunt start`. Players are frozen, healed and fed during it. |
| `compass_cooldown_time` | `2` | Seconds a hunter must wait between compass tracks. |
| `number_worlds` | `0` | Internal counter for the world number (`Manhunt0`, `Manhunt1`, ...). **Do not edit.** |
| `piglin_enderpearl_chance` | `50` | Percent chance that a piglin barter is replaced with 1–3 ender pearls. Set to `0` for vanilla bartering. |
| `world_restart_timer` | `30` | Seconds between the end of a round and the world reset. |

# Commands and Permissions

## `/speedrunner`

Aliases: `/runner`, `/speedrunners` · Permission: `manhunt.speedrunner`

| Usage | Effect |
|---|---|
| `/speedrunner add <player>` | Makes the player a speedrunner and removes their Hunter's Compass |
| `/speedrunner remove <player>` | Turns the player back into a hunter and gives them a Hunter's Compass |
| `/speedrunner randomize` | Picks a random online player and makes them a speedrunner |

The player must be online. Anyone who isn't a speedrunner is a hunter.

## `/manhunt`

Permission: `manhunt.manhunt`

| Usage | Effect |
|---|---|
| `/manhunt start` | Starts the countdown, then begins the hunt. Needs at least one speedrunner. |
| `/manhunt stop` | Stops the current hunt and returns to the lobby state |

## `/teamchattoggle`

No permission required.

Switches your chat between **all chat** and **team chat** (only your team sees your messages). Chat messages are prefixed with `[HUNTER]` or `[SPEEDRUNNER]`.

## Permission summary

| Node | Grants | Default |
|---|---|---|
| `manhunt.speedrunner` | `/speedrunner` | Operators |
| `manhunt.manhunt` | `/manhunt` | Operators |

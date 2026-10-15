# Configuration

Betty's Better Seasons uses Forge's TOML config files, generated automatically on first run. There are two.

## Client config (global)

`config/bbetter_seasons-client.toml` — per-installation, affects only your own display.

| Section | Setting | Default | Description |
| --- | --- | --- | --- |
| `hud` | `enabled` | `true` | Show the date HUD. A mod may turn this off and draw its own. |
| `hud` | `corner` | `TOP_LEFT` | `TOP_LEFT`, `TOP_RIGHT`, `BOTTOM_LEFT`, `BOTTOM_RIGHT` |
| `hud` | `scale` | `1.0` | Size of the HUD panel and its text (0.25–4.0) |
| `hud` | `margin` | `4` | Pixels from the screen edge |
| | `seasonalTooltips` | `true` | Show "Grows in" lines on seed/crop tooltips |
| | `seasonalColors` | `true` | Tint grass and leaves with the season (colours set per season in its [datapack JSON](Datapacks.md#seasons--datansseasonsjson)) |
| `transition` | `enabled` | `true` | Play the fade when the season changes |
| `transition` | `durationTicks` | `80` | Transition length in ticks (20 = 1 second), 20–400 |

## Server config (per-world)

`<world>/serverconfig/bbetter_seasons-server.toml` — stored **inside each world**. Editing it changes only
that world. To set defaults for **new** worlds, place a copy in `defaultconfigs/bbetter_seasons-server.toml`.

### `calendar`

| Setting | Default | Description |
| --- | --- | --- |
| `daysPerSeason` | `31` | Days in every season |
| `ticksPerDay` | `24000` | Ticks per calendar day (24000 = one Minecraft day) |
| `startYear` | `1` | Year the calendar starts from |
| `subSeasonEarlyEnd` | `10` | Last day of the Early sub-season |
| `subSeasonMidEnd` | `21` | Last day of the Mid sub-season (rest is Late) |
| `seasonalDimensions` | `["minecraft:overworld"]` | Dimensions that follow the seasons (crops, weather, grass/leaf colours); others ignore them |

### `weather`

| Setting | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Apply each season's [weather](Datapacks.md#seasonal-weather) (e.g. snow all winter). While a season forces its weather, `/weather` is overridden; set the `doWeatherCycle` gamerule to `false` to lock the weather instead |

### `seasonalCrops`

| Setting | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Master switch for all crop gating/withering |
| `slowFactor` | `0.25` | Growth multiplier for crops with the `slow` rule |
| `witherDropsSeed` | `false` | Whether a withering crop drops its seed |
| `defaultRule` | `NONE` | Rule for crops with no data and no code default (`NONE`/`SLOW`/`STOP`/`WITHER`) |

### `notifications`

| Setting | Default | Description |
| --- | --- | --- |
| `chatNotifications` | `true` | Announce the day's events in chat on day change |
| `leadDays` | `3` | Also announce events up to this many days ahead (0 = today only) |

### `events`

| Setting | Default | Description |
| --- | --- | --- |
| `eventEditPermission` | `OWNER_ONLY` | Who may edit events: `OWNER_ONLY`, `OP`, or `ALL` |

> After editing a server config in a running world, run `/reload` to apply it.

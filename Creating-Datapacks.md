# Datapacks

All of Betty's Better Seasons' content is data-driven. Place files under `data/<namespace>/…` — the library
scans **every** namespace, so a datapack, another mod, or a world's own `datapacks/` folder can all
contribute. Everything is reloaded with `/reload` and re-synced to clients.

> Reminder: a world datapack needs a `pack.mcmeta` at its root, and the files go under
> `datapacks/<pack>/data/<namespace>/…`.

## Seasons — `data/<ns>/seasons/*.json`

One file per season. The file's id (`<ns>:<filename>`) is the season id used everywhere else.

```json
{
  "name": "season.bbetter_seasons.spring",
  "color": "#7FC241",
  "order": 0,
  "icon": "bbetter_seasons:textures/season/spring.png"
}
```

| Field | Required | Meaning |
| --- | --- | --- |
| `name` | no | Translation key for the display name (defaults to `season.<ns>.<path>`) |
| `color` | no | `"#RRGGBB"` string or an integer; used by the HUD and transition |
| `order` | no | Sort order in the calendar cycle (lower first) |
| `icon` | no | Optional icon texture |

The mod ships Spring/Summer/Autumn/Winter (orders 0–3). Add files to insert new seasons; seasons are
referenced by id, so renaming or reordering never breaks crop or event references. If a crop names a
season that doesn't exist, it's treated as growing in **all** seasons and logged as a warning.

## Seasonal crops — `data/<ns>/seasonal/crops/*.json`

Assign blocks/items to seasons and decide what happens out of season. **The library ships none of these**,
so crops behave vanilla until a pack adds entries.

```json
{
  "targets": ["minecraft:wheat", "#forge:crops", "item:minecraft:carrot"],
  "seasons": ["bbetter_seasons:summer"],
  "out_of_season": "wither",
  "growth": { "bbetter_seasons:summer": 1.0 },
  "peak": { "season": "bbetter_seasons:summer", "sub_season": "mid", "growth": 1.25 },
  "replace": false
}
```

| Field | Meaning |
| --- | --- |
| `targets` | List of: a block id, a block tag (`#ns:tag`), or an item id prefixed `item:`. A block's seed/`BlockItem` inherits its block's entry automatically. |
| `seasons` | Season ids the crop grows in. Omit, use `[]`, or `"all"` for every season. |
| `out_of_season` | `none` (default), `slow`, `stop`, or `wither` (see table below) |
| `growth` | Optional per-season growth multiplier (`1.0` = normal, `0.5` = half). Only applies in a season it grows in. |
| `peak` | Optional sub-season bonus: `season`, `sub_season` (`early`/`mid`/`late`), `growth` multiplier |
| `replace` | Datapack override hint (currently last-loaded entry wins per target) |

| `out_of_season` | Random tick out of season | Bonemeal out of season |
| --- | --- | --- |
| `none` | Grows normally (season is tooltip-only) | Allowed |
| `slow` | Growth chance × `slowFactor` (server config, default 0.25) | Allowed |
| `stop` | No growth; crop stays alive | Blocked |
| `wither` | Crop withers on its next tick | Blocked |

### Greenhouse soils — block tag

Add soils to the library's block tag `bbetter_seasons:ignores_seasons` so crops planted on them ignore the
seasons. The file uses the **tag's own namespace**, so it goes at:

`data/bbetter_seasons/tags/blocks/ignores_seasons.json`

```json
{ "replace": false, "values": ["yourmod:greenhouse_soil"] }
```

Dimensions outside the server config's `seasonalDimensions` list also ignore seasons entirely.

## Event templates — `data/<ns>/event_templates/*.json`

Pre-fill a world with a group of events (festivals, holidays). Each template is applied **once per world**
— if a player later deletes a pre-filled event, it stays gone across reloads.

```json
{
  "events": [
    {
      "type": "bbetter_seasons:festival",
      "title": "Harvest Festival",
      "description": "The autumn harvest celebration.",
      "season": "bbetter_seasons:autumn",
      "day": 28,
      "recurrence": "REPEAT_YEARLY",
      "year": 1
    }
  ]
}
```

| Field | Required | Meaning |
| --- | --- | --- |
| `type` | no | Event type id (default `bbetter_seasons:festival`). Built-ins: `birthday`, `festival`, `holiday`, `anniversary` |
| `title` | no | Display title |
| `description` | no | Longer text shown in the tooltip |
| `season` | **yes** | Season id the event falls in |
| `day` | no | Day of the season (default 1) |
| `recurrence` | no | `REPEAT_YEARLY` (default) or `ONE_TIME` |
| `year` | no | Year for `ONE_TIME` events (default 1) |

Template events are **world events** (no owner), so by default only operators can edit or delete them
in-game.

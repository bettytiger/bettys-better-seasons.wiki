# Datapacks

All of Betty's Better Seasons' content is data-driven. Place files under `data/<namespace>/…` — the library
scans **every** namespace, so a datapack, another mod, or a world's own `datapacks/` folder can all
contribute. Everything is reloaded with `/reload` and re-synced to clients.

> Reminder: a world datapack needs a `pack.mcmeta` at its root, and the files go under
> `datapacks/<pack>/data/<namespace>/…`.

## Setting up a datapack

There are two ways to ship this data. Pick based on who you are:

- **Standalone datapack** — for pack authors / players. Lives in one world (or is distributed as a `.zip`).
  Enabled per world, reloadable with `/reload`. **Start here if you're not writing a mod.**
- **Mod resources** — for mod developers. The same `data/<namespace>/…` files go in your mod under
  `src/main/resources/`, ship inside the jar, and are always active. Skip to *"As mod resources"* below.

### A. Standalone datapack — step by step

**1. Find your world's datapack folder.** Create the world first, then open:

```
.minecraft/saves/<Your World>/datapacks/
```

(In a dev environment that's `run/saves/<Your World>/datapacks/`.) Make a new folder for your pack, e.g.
`myseasons`.

**2. Create the folder structure** inside it:

```
myseasons/
├── pack.mcmeta
└── data/
    └── myseasons/                  ← your namespace (any name; lowercase, no spaces)
        ├── seasons/                ← optional: add/override seasons
        ├── seasonal/
        │   └── crops/              ← assign crops to seasons
        ├── event_templates/        ← optional: pre-fill events
        └── tags/
            └── blocks/             ← optional: greenhouse soils
```

You only need the subfolders for the features you're using — a pack that just gates one crop needs only
`data/myseasons/seasonal/crops/`.

**3. Add `pack.mcmeta`** at the pack root (`myseasons/pack.mcmeta`). For Minecraft 1.20.1 the format is `15`:

```json
{
  "pack": {
    "pack_format": 15,
    "description": "My seasonal crops"
  }
}
```

**4. Add your content files** using the formats further down this page. For example, make wheat a
summer-only crop that withers out of season — `data/myseasons/seasonal/crops/wheat.json`:

```json
{
  "targets": ["minecraft:wheat"],
  "seasons": ["bbetter_seasons:summer"],
  "out_of_season": "wither"
}
```

> The filename (`wheat.json`) and the namespace (`myseasons`) are up to you — only the `targets` inside the
> file decide which blocks/items are affected. You can reference the built-in seasons
> (`bbetter_seasons:spring/summer/autumn/winter`) without defining any seasons yourself.

**5. Load it.** If the world is already open, run `/reload`. (A brand-new datapack dropped in while the
world is loaded is picked up by `/reload`; packs present when the world loads are enabled automatically.)

**6. Verify** it loaded:

```
/datapack list
```

`myseasons` should appear as enabled. Then test in-game — e.g. `/season set 1 winter` and watch summer
wheat stop growing. Use `/season check` while looking at the crop to confirm its status.

**Distributing it:** zip the *contents* of the `myseasons` folder (so `pack.mcmeta` is at the zip root, not
inside an extra folder) and share the `.zip` — players drop it straight into their world's `datapacks/`.

### B. As mod resources

If you're writing a mod, put the exact same files under your mod's resources:

```
src/main/resources/data/<your_namespace>/seasonal/crops/*.json
src/main/resources/data/<your_namespace>/seasons/*.json
src/main/resources/data/<your_namespace>/event_templates/*.json
```

No `pack.mcmeta` is needed (your mod already has `pack.mcmeta` for its resources). These load whenever your
mod is installed and reload with `/reload`. This is how a consumer mod like GardenTCG ships its own crop
assignments and festival templates.

---

The rest of this page documents each file format.

## Seasons — `data/<ns>/seasons/*.json`

One file per season. The file's id (`<ns>:<filename>`) is the season id used everywhere else.

```json
{
  "name": "season.bbetter_seasons.spring",
  "color": "#7FC241",
  "order": 0,
  "icon": "bbetter_seasons:textures/season/spring.png",
  "tint": "#7CF05A",
  "tint_strength": 0.4,
  "weather": "vanilla"
}
```

| Field | Required | Meaning |
| --- | --- | --- |
| `name` | no | Translation key for the display name (defaults to `season.<ns>.<path>`) |
| `color` | no | `"#RRGGBB"` string or an integer; used by the HUD and transition |
| `order` | no | Sort order in the calendar cycle (lower first) |
| `icon` | no | Optional icon texture |
| `tint` | no | `"#RRGGBB"` or an integer: the colour grass and leaves blend toward in this season. Omit for vanilla colours |
| `tint_strength` | no | How strongly to blend toward `tint`, `0.0` (vanilla) to `1.0` (exactly `tint`). Default `0.5` |
| `weather` | no | `vanilla` (default), `snow`, `rain` or `clear` — see [Seasonal weather](#seasonal-weather) |

**Seasonal colours.** A season's tint is strongest in the **middle** of the season and blends gradually
toward the neighbouring seasons' tints, so grass and leaves change a little each day and never jump at a
season change (the last season blends back into the first). Each biome keeps its own character, because
the tint is blended over the biome's colour rather than replacing it. Leaves follow the grass, including
birch and spruce. A season without a `tint` fades to vanilla colours at its midpoint. The built-in tints:

| Season | `tint` | `tint_strength` | Look |
| --- | --- | --- | --- |
| Spring | `#7CF05A` | `0.40` | Bright green |
| Summer | `#3FA83A` | `0.30` | Deeper green |
| Autumn | `#E05A24` | `0.70` | Red-orange |
| Winter | `#B4DCF5` | `0.85` | Light blue |

Colours only apply in `seasonalDimensions`, and each player can turn them off with the client config
`seasonalColors`.

### Seasonal weather

| `weather` | Effect for the whole season |
| --- | --- |
| `vanilla` | Vanilla's weather cycle (the default) |
| `snow` | Precipitates the whole season, and rain falls as **snow** everywhere it would rain. Biomes that never rain (deserts, badlands, savannas) stay dry |
| `rain` | Rains the whole season; cold biomes still snow as usual |
| `clear` | Clear skies the whole season |

The built-in **Winter** uses `snow`; the other built-in seasons use `vanilla`. When the season ends, the
weather carries on for up to two minutes and then returns to the vanilla cycle (so the last of winter's
snow turns to spring rain).

While it snows, it counts as snow rather than rain, as in vanilla snowy biomes: fires stay lit, lightning
doesn't strike, mobs don't get wet, and cauldrons fill with powder snow. Snow **doesn't pile up** on the
ground. Only what falls from the sky changes.

Weather only applies in `seasonalDimensions`. `/weather` is overridden while a season forces its weather.
To lock the weather, set the `doWeatherCycle` gamerule to `false` (seasons then leave it alone), or turn
seasonal weather off with the server config `weather.enabled`.

The mod ships Spring/Summer/Autumn/Winter (orders 0–3). Add files to insert new seasons; seasons are
referenced by id, so renaming or reordering never breaks crop or event references. If a crop names a
season that doesn't exist (a typo, or a season a pack removed), that id is ignored and a warning naming the
file is logged; if **none** of a crop's seasons exist, it grows in **all** seasons rather than never.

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
| `seasons` | Season ids the crop grows in: one id as a string, or a list of ids for a multi-season crop. Omit it, or use `[]`, `"all"` or `["all"]`, for a crop that grows all year. |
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

### Multi-season and all-year crops

A **multi-season** crop lists every season it grows in, and can grow at a different speed in each:

```json
{
  "targets": ["minecraft:carrots"],
  "seasons": ["bbetter_seasons:spring", "bbetter_seasons:autumn"],
  "out_of_season": "slow",
  "growth": { "bbetter_seasons:autumn": 0.75 }
}
```

An **all-year** crop is never out of season, so `out_of_season` doesn't apply — but an entry is still useful
to vary its speed through the year, or to override a pack that restricted the crop:

```json
{
  "targets": ["minecraft:potatoes"],
  "seasons": "all",
  "growth": { "bbetter_seasons:winter": 0.5 }
}
```

Tooltips show *"Grows in: Spring, Autumn"* for the first and *"Grows in: All seasons"* for the second.

> `growth` and `peak` values below `1.0` slow any crop down. Values **above** `1.0` only speed up crops whose
> code reads `BetterSeasonsAPI.getGrowthModifier` — vanilla crops can be slowed but not sped up.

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
| `type` | no | Event type id (default `bbetter_seasons:festival`). Built-ins: `birthday`, `festival`, `holiday`, `anniversary`, `general`, `social_gathering`, `formal`, `party` |
| `title` | no | Display title |
| `description` | no | Longer text shown in the tooltip |
| `season` | **yes** | Season id the event falls in |
| `day` | no | Day of the season (default 1) |
| `recurrence` | no | `REPEAT_YEARLY` (default) or `ONE_TIME` |
| `year` | no | Year for `ONE_TIME` events (default 1) |

Template events are **world events** (no owner), so by default only operators can edit or delete them
in-game.

Calendar **presets** that players save in-game (see the [Players Guide](Players.md#-calendar-event-presets))
use this same file format, so a preset file can be dropped into `event_templates/` to ship it in a datapack.

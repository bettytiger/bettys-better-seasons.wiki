# Developer Guide

How to build on Betty's Better Seasons from your own mod. The library is intentionally thin: it owns the
date, the seasonal-crop gate, and the calendar UI, and exposes everything else through a public API and
Forge events. See **[Datapacks](Datapacks.md)** for the data-driven side.

## Adding the dependency

**`build.gradle`** — until the library is on a public Maven, drop the jar in a local `libs/` folder:

```gradle
repositories {
    flatDir { dirs "libs" }
    // or, once published:  maven { url = "https://cursemaven.com" }
}

dependencies {
    implementation fg.deobf("net.bettytiger:bbetter_seasons:1.1.0-1.20.1")
}
```

**`META-INF/mods.toml`**:

```toml
[[dependencies."yourmodid"]]
    modId = "bbetter_seasons"
    mandatory = true                  # false if you keep a no-seasons fallback
    versionRange = "[1.1.0-1.20.1,)"  # match the version you build against
    ordering = "AFTER"
    side = "BOTH"
```

## `BetterSeasonsAPI`

`net.bettytiger.bbetter_seasons.api.BetterSeasonsAPI` — **safe on both sides**. On the server it reads the
authoritative calendar; on the client it reads the synced copy. Methods return `null`/empty/`true` when the
calendar isn't ready yet (e.g. before the first sync).

### Dates & events

| Method | Returns |
| --- | --- |
| `getDate(Level)` | `CalendarDate` — `absDay`, `day`, `seasonIndex`, `subSeason`, `weekday`, `year` |
| `getSeasons(Level)` | `List<Season>` in calendar order |
| `getCurrentSeasonId(Level)` | `ResourceLocation` of the current season |
| `dateFor(Level, long absDay)` | reconstruct a `CalendarDate` from a stored absolute day |
| `formatShort(Level, CalendarDate \| long absDay)` | compact `Component`, e.g. "Spring 9, Year 1" |
| `daysUntil(Level, ResourceLocation season)` | days until that season begins (0 if today), `-1` if unknown |
| `getEventsOn(Level, CalendarDate)` | events on that date (server-side; empty on client) |
| `addEvent(ServerLevel, CalendarEvent)` / `removeEvent(ServerLevel, UUID)` | create/remove events in code |

### Seasonal crops

| Method | Returns |
| --- | --- |
| `getSeasonsFor(Level, Block \| Item)` | season ids the crop grows in (empty = all / not seasonal) |
| `isInSeason(Level, BlockPos, BlockState)` | honors greenhouses, dimensions, and exemptions |
| `isInSeason(Level, Item)` | position-independent (for shops & tooltips) |
| `canGrow(Level, BlockPos, BlockState)` | `false` for `stop`/`wither` crops out of season |
| `getGrowthModifier(Level, BlockPos, BlockState)` | growth-chance multiplier (read it to speed crops up) |
| `registerExemption(SeasonExemption)` | add a greenhouse-style always-in-season rule |

`SeasonExemption` is `(Level, BlockPos, BlockState) -> boolean`. Example:

```java
BetterSeasonsAPI.registerExemption((level, pos, state) ->
        level.getBlockState(pos.above(4)).is(Blocks.GLASS));
```

## Forge events

Fired on `MinecraftForge.EVENT_BUS` (package `net.bettytiger.bbetter_seasons.event`):

| Event | When | Notes |
| --- | --- | --- |
| `DayChangeEvent` | every new calendar day | `getOldDate()`, `getNewDate()`, `getDaysPassed()` |
| `SubSeasonChangeEvent` | Early → Mid → Late | |
| `SeasonChangeEvent` | season rollover | `getOldSeason()`, `getNewSeason()` |
| `YearChangeEvent` | new year | |
| `CalendarEventTriggerEvent` | a calendar event's day begins | **cancelable** |
| `CropSeasonCheckEvent` | before the gate decides in/out of season | set result `ALLOW`/`DENY` to override |
| `CropWitherEvent` | before an out-of-season crop withers | **cancelable** |
| `SeasonalDataReloadEvent` | after seasonal JSON reloads | rebuild your caches here |
| `RegisterEventTypesEvent` | during common setup | register your own `EventType`s |

```java
@SubscribeEvent
public void onSeason(SeasonChangeEvent e) {
    // e.getServer(), e.getOldSeason(), e.getNewSeason()
}

@SubscribeEvent
public void registerTypes(RegisterEventTypesEvent e) {
    e.register(new EventType(new ResourceLocation("yourmod", "harvest_festival"), 0xE0A030, null));
}
```

### Event types & icons

Built-in types (namespace `bbetter_seasons`): `birthday`, `festival`, `holiday`, `anniversary`, `general`,
`social_gathering`, `formal`, `party`. Give your own types a display name with the lang key
`event_type.<namespace>.<path>`.

The calendar draws an 8×8 icon in the middle of each day that has an event. It looks for
`assets/<namespace>/textures/gui/<path>_icon.png` for the event's type — so for
`yourmod:harvest_festival`, ship `assets/yourmod/textures/gui/harvest_festival_icon.png`. Types without an
icon fall back to the library's `general_icon`.

## Code-defined crops: `ISeasonalCrop`

Implement on a crop `Block` to define default seasons/behavior in code. **Datapacks always override these.**

```java
public class MyCropBlock extends CropBlock implements ISeasonalCrop {
    @Override public Set<ResourceLocation> getDefaultSeasons() {
        return Set.of(new ResourceLocation("bbetter_seasons", "summer"));
    }
    @Override public OutOfSeasonRule getDefaultRule() { return OutOfSeasonRule.WITHER; }
    @Override public void onOutOfSeason(ServerLevel level, BlockPos pos, BlockState state) {
        // e.g. remove both halves of a tall crop, then super/default
    }
}
```

The library gates growth through `CropGrowEvent.Pre` and blocks bonemeal through `BonemealEvent`. If you
grow crops in code without firing those events, call `BetterSeasonsAPI.canGrow(...)` yourself first.

> **Speeding crops up is opt-in.** The gate can only *slow* growth; to make a crop grow faster at its peak,
> multiply your own growth chance by `BetterSeasonsAPI.getGrowthModifier(...)`.

## Client-only API

`net.bettytiger.bbetter_seasons.client.BetterSeasonsClientAPI`:

| Method | Use |
| --- | --- |
| `openCalendar()` | open the calendar screen from your own button |
| `createCalendarPanel(x, y, w, h)` | the month grid as an `AbstractWidget` to embed in your screens |
| `getHudBounds()` | where the date HUD is drawn, so your HUD can stack around it |

## Side & timing notes

- Seasonal data lives in datapacks (server only) and is synced to clients on login and `/reload`.
- `addEvent`/`removeEvent` are server-side and re-sync the event list to all players automatically.
- An event's `day` must be within 1–days per season (31 by default; check `getDate(level)` or the server
  config). The in-game editor and the edit packet reject anything outside that range, and an event on a day
  the season doesn't have never triggers.
- The calendar is created on server start; `BetterSeasonsAPI` calls before then return empty/null safely.

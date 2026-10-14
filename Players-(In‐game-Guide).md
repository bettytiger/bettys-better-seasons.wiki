# Players Guide

Everything you can see and do with Betty's Better Seasons in-game. Nothing here requires another mod —
though mods built on the library may add their own festivals, shops, and seasonal crops.

## 🗓️ The calendar

Time flows into a calendar. By default:

- **4 seasons** — Spring, Summer, Autumn, Winter — each **31 days** long.
- Each season has three **sub-seasons**: **Early** (days 1–10), **Mid** (11–21), **Late** (22–31).
- A **7-day week** (Monday–Sunday) and a **year** that counts up from Year 1.

The date comes from the world's time, so **sleeping through the night or using `/time add` advances the
calendar correctly** — one night is one day. A server operator can change any of these rules (see
[Configuration](Configuration.md)) or jump to a date with [commands](Commands.md).

## 🧭 Seeing the date

- **Date HUD** — the current date shows in a screen corner (top-left by default) on its own panel, on two
  lines (e.g. *"Monday, 1 Year 1"* / *"Early Spring Season"*). It hides while the F3 debug screen is open.
  You can move it, scale it, or turn it off in the client config.
- **Season transition** — when a season changes, a short black fade plays: *"End of Summer"* then
  *"Beginning of Autumn"* in the new season's color. The first time you enter a world you'll see a welcome
  fade, e.g. *"Year 1 Spring"*. It can be disabled or its length changed in the client config.
- **Chat notifications** — when the day changes, any calendar events happening that day (and within a few
  days) are announced in chat.

## 📅 The calendar screen

Two items open the calendar screen:

| Item | How to get it | Use |
| --- | --- | --- |
| **Calendar** (handheld) | Craft 8 paper around a clock (or Creative: *Tools & Utilities*) | Right-click to open; **Shift + right-click** a surface to place a Wall Calendar |
| **Wall Calendar** (block) | Placed with the Calendar (Shift + right-click); faces you | Right-click to open |

In singleplayer the game **pauses** while the calendar is open, so you can set up your seasons and events
without time passing.

The screen shows one season as a month grid:

- **◀ ▶** at the top flip between seasons.
- **Today** has a pulsing purple border; click any day to **select** it (blue outline).
- Days with events show the event type's **icon** in the middle of the day — **hover** to read the event's
  title, type and description.
- The **sidebar** shows how many days until the next season, the next upcoming event, and an
  **"In season now"** crop list (click the list header to collapse/expand it).

### Creating & editing events

If you have permission (see below), three buttons appear under the grid:

- **Add Event** — opens the editor, pre-filled with the day you selected.
- **Edit** — edits the event on the selected day.
- **Delete** — removes the event on the selected day.

The editor has fields for **Title**, **Description**, the event **Type** (Birthday, Festival, Holiday,
Anniversary, General, Social Gathering, Formal, Party — click to cycle), **Season**, **Day**, **Year**, and
whether it **Repeats** every year or happens **once**. Save, Cancel, or Delete.

The **Day** must be between 1 and the number of days in a season (31 by default — the label shows the range,
e.g. *Day (1–31)*). If it's out of range, or the Year is empty, the label turns red and **Save** stays
disabled until you fix it.

#### Who can edit events?

Controlled by the server's `eventEditPermission` setting:

| Mode | What it means |
| --- | --- |
| `OWNER_ONLY` *(default)* | You can create events and edit/delete **your own**. World events and others' events are operator-only. |
| `OP` | Only operators can create or edit events. |
| `ALL` | Anyone can edit anything. |

If you can't edit, the buttons simply don't appear.

## 📋 Calendar event presets

A **preset** is a saved set of calendar events — your festivals, birthdays and holidays — that you can
drop into any new world, so a fresh survival world starts with its calendar already filled in.

### Making a preset

There are two ways, both in-game:

- **From the main menu:** *Singleplayer → Create New World → Game* tab → **Calendar Preset** → **New**.
  Give it a name, use **Add Event** / **Edit Event** / **Remove Event** to build the list, then **Save**.
- **From a world you've already set up:** open the calendar and click **Save as Preset**. This copies the
  world's current events into the preset editor, where you can name it, adjust it, and save.

### Using a preset in a new world

1. *Create New World* → **Game** tab → click **Calendar Preset: None**.
2. Pick a preset from the list and click **Use Preset** (it's marked *✔ Chosen for this world*).
3. Create the world as usual. Open your calendar — the preset's events are already there.

The preset is copied into the world once, when it's created; editing the preset later doesn't change worlds
that already used it. In singleplayer the events are owned by you, so you can edit or delete them.
**No Preset** clears your choice.

### Preset files

Presets are plain JSON files in `config/bbetter_seasons/presets/` — the **Open Folder** button opens it.
Copy files in or out to share presets with friends or between installations. They use the same format as
datapack [event templates](Datapacks.md#event-templates--datansevent_templatesjson), so a preset file can
also be shipped as a template in a datapack.

> When you create a preset from the main menu, the season picker offers the built-in seasons. If your
> modpack adds custom seasons, build the calendar in a world and use **Save as Preset** to capture them.

## 🌱 Seasons and your crops

**By default the library ships no crop rules, so vanilla crops are unaffected.** On a modpack that *does*
assign crops to seasons (via datapacks or other mods), here's what you'll notice:

- **Tooltips** — a seed or crop shows **"Grows in: Spring, Summer"** — green when it's currently in season,
  gray when it isn't. Crops that stop or wither out of season also show **"Out of season"** in red, and a
  **"Peak season"** line if they grow faster at a certain time.
- **Growth** — depending on the crop's rule, out of season it may grow **normally**, grow **slower**,
  **stop** growing, or **wither** away. Bonemeal won't work on crops that stop or wither out of season.
- **Withering** — a withered crop leaves a dry remnant on its next tick; offline farms catch up when the
  chunk loads again.
- **Greenhouses** — crops planted on special "greenhouse" soils (or inside structures that mods define)
  ignore the seasons and grow year-round. Dimensions other than the Overworld ignore seasons too, by
  default.

Use **`/season check`** while looking at a crop to see exactly whether it's in season, whether it can grow,
and its current growth rate.

## ⌨️ Commands

See the **[Commands](Commands.md)** page for the full list — querying and setting the date, changing the
season, and checking a crop.

## ⚙️ Settings

See **[Configuration](Configuration.md)** to tweak the HUD, tooltips, transition screen, and the calendar
rules.

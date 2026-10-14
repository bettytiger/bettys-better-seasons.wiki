# Admin Commands

Two command trees: `/calendar` and `/season`. Querying is open to everyone; changing the date or season
requires **permission level 2** (operator). Season names accept either the full id
(`bbetter_seasons:winter`) or just the path (`winter`), with tab-completion.

## `/calendar`

| Command | Permission | Description |
| --- | --- | --- |
| `/calendar` | all | Show the current date |
| `/calendar query` | all | Same as above |
| `/calendar set <year> <season> <day>` | op (2) | Set the full date |
| `/calendar set year <year>` | op (2) | Change only the year, keeping season & day |
| `/calendar set day <day>` | op (2) | Change only the day, keeping season & year |

Setting the date only moves the calendar's internal offset — it never changes the actual world time or the
position of the sun. The day must be within the configured days-per-season.

## `/season`

| Command | Permission | Description |
| --- | --- | --- |
| `/season` | all | Show the current date |
| `/season query` | all | Same as above |
| `/season set <season>` | op (2) | Change only the season, keeping the day & year |
| `/season check` | all | Report the seasonal status of the block you're looking at |
| `/season check <x y z>` | all | Report the seasonal status of a block at coordinates |

`/season check` tells you the crop's name, which seasons it grows in, whether it's **in season**, whether
it **can grow** right now, its **growth** multiplier, and its out-of-season **rule**. Non-seasonal blocks
report that they aren't seasonal crops.

## Examples

```
/calendar set 1 spring 1      → Year 1, Spring, day 1
/calendar set day 9           → jump to day 9 of the current season
/season set winter            → switch to Winter, same day & year
/season check                 → check the crop in your crosshair
```

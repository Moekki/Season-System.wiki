# Commands

## Commands for everyone

| Command | What it does |
|---|---|
| `/season` | Shows season, day, year, temperature, the current event, tomorrow's forecast and the total day count |
| `/season forecast` | Shows today's and tomorrow's weather event |
| `/season temperature` | Shows the current season temperature and the active event |
| `/season event` | Shows the active weather event and its description |

## Admin commands

These commands can be used by:
- players with **OP level 2** or higher,
- the **server console** and command blocks,
- the **host of a singleplayer world**, even with cheats turned off.

Guests in a LAN world need OP like on a normal server.

### Date

| Command | What it does |
|---|---|
| `/season set <season> <day>` | Sets the date in the current year. Seasons: `spring`, `summer`, `autumn` (or `fall`), `winter` |
| `/season set <season> <day> <year>` | Sets the date including the year |
| `/season setday <days>` | Sets the total number of days since the start. `0` is Spring, Day 1, Year 1 |

Examples:
- `/season set winter 1`: winter starts now
- `/season set summer 10 2`: Summer, Day 10, Year 2

### Weather events

| Command | What it does |
|---|---|
| `/season event <name>` | Starts a weather event for today |
| `/season event random` | Starts a random event that fits the current season |
| `/season event clear` | Ends the current event |

Event names: `bloom_day`, `spring_rain`, `heat_wave`, `dry_day`, `harvest_day`, `windy_day`, `frost_night`, `snowstorm`.
Short names also work: `bloom`, `rain`, `heat`, `dry`, `harvest`, `windy` / `wind`, `frost`, `storm`.

The weather changes to match the event straight away (for example rain for Spring Rain, snowfall for Snowstorm).

### Temperature

| Command | What it does |
|---|---|
| `/season temperature set cold` | Starts a Frost Night |
| `/season temperature set hot` | Starts a Heat Wave |
| `/season temperature set normal` | Ends the current event, temperature goes back to normal |

### Config

| Command | What it does |
|---|---|
| `/season reloadconfig` | Reloads `seasonsystem.properties` and the crop profiles without a restart |
| `/season reloadcrops` | Reloads only `seasonsystem-crops.json` |

### Debug

| Command | What it does |
|---|---|
| `/season debugsnow` | Shows why snow can or cannot be placed at your position |
| `/season debugsnow <x> <z>` | The same for any position |

Short forms: `/debugsnow` and `/snowdebug`.

These debug commands are **disabled by default**. To use them, set `debug_commands_enabled=true` in `config/seasonsystem.properties` and run `/season reloadconfig`. Turn them off again afterwards on normal servers.

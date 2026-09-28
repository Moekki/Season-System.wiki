# What's New in 1.2.0

Released on 28 September 2026.

## Available everywhere

Season System 1.2.0 is available for **Fabric, Forge and NeoForge** on Minecraft **1.20.1, 1.21.1, 1.21.11, 26.1.2, 26.2 and 26.3**. See [[Installation]].

## New

- **Calendar time source**: the new option `calendar_time_source` decides whether sleeping and `/time` move the calendar forward (`day_cycle`) or not (`world_age`, default). You can switch on an existing world without the date jumping. See [[Seasons and Calendar|Seasons-and-Calendar]].

## Fixed

- `days_per_season` now really changes the length of a season. The season length and tomorrow's forecast are sent from the server to all players.
- Admin commands (`/season set`, `/season event`, ...) now correctly require OP level 2. The host of a singleplayer world can still use them; LAN guests need OP.
- Seasonal snowfall and rain display fixed.
- On Forge and NeoForge, leaves no longer turn invisible while the seasonal colours are active.
- The calendar on the client is reset when leaving a world, so a different world or server no longer shows the old date for a moment.
- The update checker handles broken links safely.

## Also included (from 1.1.x)

- Separate switches for summer heat effects and winter cold effects
- No heat effects deep underground
- A torch in hand keeps you warm in winter and gives Speed
- Natural snow and ice in cold biomes stays all year
- Only still water freezes, and a torch nearby keeps water from freezing
- Faster thawing after winter
- Better performance on multiplayer servers

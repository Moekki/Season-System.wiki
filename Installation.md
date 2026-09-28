# Installation

Download Season System from [CurseForge](https://www.curseforge.com/minecraft/mc-mods/season-system) or [Modrinth](https://modrinth.com/mod/season-system).

## Requirements

| Minecraft | Java | Fabric | Forge | NeoForge |
|---|---|---|---|---|
| 1.20.1 | 17 | ✔ (Fabric API required) | ✔ | ✔ |
| 1.21.1 | 21 | ✔ (Fabric API required) | ✔ | ✔ |
| 1.21.11 | 21 | ✔ (Fabric API required) | ✔ | ✔ |
| 26.1.2 | 25 | ✔ (Fabric API required) | ✔ | ✔ |
| 26.2 | 25 | ✔ (Fabric API required) | ✔ | ✔ |
| 26.3 | 25 | ✔ (Fabric API required) | ✔ | ✔ (NeoForge 26.3.0.23-beta or newer) |

Always download the file that matches both your Minecraft version and your mod loader.

## Singleplayer

1. Install the mod loader (Fabric, Forge or NeoForge) for your Minecraft version.
2. On Fabric, also put **Fabric API** into the `mods` folder.
3. Put the Season System jar into the `mods` folder.
4. Start the game and open or create a world.

The config files are created in the `config` folder on the first start. See [[Configuration]].

## Multiplayer server

Season System must be installed **on the server and on every client**.

- The server runs the calendar, weather, temperature effects, snow and crop rules.
- The client shows the HUD, the Season Journal, the seasonal colours, particles, sounds and notifications.

Joining a Season System server without the mod on the client is not supported.

## Adding it to an existing world

You can add Season System to a world you already play. The calendar starts in **Spring, Day 1, Year 1**. If you want to start in a different season, an operator can set the date with `/season set` (see [[Commands]]).

## Updating

Replace the old jar with the new one. Your config files and the values you changed are kept.

Season System checks for new versions when a world or server starts and tells players in chat when an update is available. This can be turned off, see [[Configuration#update-checker|Configuration]].

## Removing the mod

When you remove Season System, the world goes back to vanilla behaviour. Snow layers and ice that were placed in winter stay where they are, because they are normal vanilla blocks.

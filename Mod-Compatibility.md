# Mod Compatibility

## Crop and food mods

Crops from other mods follow the seasons automatically: without a profile they behave like wheat. To give them their own seasons and a tooltip, add them to `config/seasonsystem-crops.json`. See [[Crop Profiles|Crop-Profiles]].

Profiles for the **Expanded Food System** crops are already included.

## For mod developers

Season System offers an API that other mods can use to read:

- the current season, day of the season, year and total day count,
- the current temperature,
- whether a crop may grow at a position and how fast,
- the crop profile and tooltip lines of an item,
- whether the winter environment is active.

Mods can also ask for the standard profiles (spring, summer, autumn and winter crop) and reload the crop profiles. The calendar is kept on the server, so these values should be read on the server side.

Compostable items are not changed by Season System. Mods that add crops should register their own composter behaviour.

## Dimensions

Seasonal effects happen in the Overworld only. Dimensions added by other mods are not affected.

## Other season or weather mods

Season System controls the weather, snow and grass/leaf colours in the Overworld. Using it together with another mod that also adds seasons or changes the weather will likely cause conflicts. If you want to keep another mod for one of these parts, turn the matching Season System feature off in the [[Configuration]] (for example `season_weather_enabled`, `winter_environment_enabled` or `season_color_tint_enabled`).

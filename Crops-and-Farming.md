# Crops and Farming

Crops do not grow the same all year. Each crop has a **list of seasons it grows in** and a **best season** in which it grows a little faster.

## Growth speed per season

| Season | Growth speed (default) | Notes |
|---|---|---|
| Spring | 125% | Crops also get a small extra chance to grow a stage |
| Summer | 85% | Only on **wet farmland**. Crops on dry farmland do not grow |
| Autumn | 65% | Crops get a small extra chance to grow a stage |
| Winter | 0% | Only crops made for winter still grow |

On top of that:
- In a crop's **best season**, it grows faster.
- The [[temperature|Temperature]] of the day and the current [[weather event|Weather-and-Events]] speed growth up or slow it down.
- A crop that is **not allowed** to grow in the current season simply stops. It keeps its growth stage and continues once its season comes back.

## Summer: keep your fields wet

In summer, most crops need farmland that is wet enough. By default the farmland needs a moisture level of at least 5 of 7, which means **water close to the field**. Build your farms next to water or bring water to them before summer starts.

Crops that are not planted on farmland (for example sugar cane or cactus) are not affected by this rule.

Optionally, crops on dry farmland can even **lose growth stages** in summer (`summer_dry_crops_can_wither`, off by default).

## Vanilla crops

| Crop | Best season | Grows in | Needs water in summer |
|---|---|---|---|
| Wheat | Spring | Spring, Summer, Autumn | Yes |
| Carrot | Spring | Spring, Summer, Autumn | Yes |
| Potato | Spring | Spring, Summer, Autumn | Yes |
| Beetroot | Spring | Spring, Summer, Autumn | Yes |
| Pumpkin | Autumn | Spring, Summer, Autumn | No |
| Melon | Summer | Spring, Summer | Yes |

No vanilla crop grows in winter by default. Harvest before winter starts.

Crops that have no profile at all (for example crops from other mods that are not listed) behave like wheat: best in spring, growing in spring, summer and autumn, needing water in summer and resting in winter.

## Tooltips

Seeds and crop items that have a profile show their seasons in the item tooltip:

- 🌱 Best Season
- ✅ Grows in
- 💧 Summer water rule
- ❄ Winter growth

## Crops from other mods

Crops from other mods can follow the seasons too. You can add or change crops in the file `config/seasonsystem-crops.json`. How this works is explained on the page [[Crop Profiles|Crop-Profiles]].

## Turning it off

Set `crop_rules_enabled=false` in the [[Configuration#crops|Configuration]] and all crops grow like in vanilla again, all year round.

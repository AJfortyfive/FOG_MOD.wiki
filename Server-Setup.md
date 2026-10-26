# Server Setup

## 1. Load the mod

Subscribe to [Forward Operator Gear](https://steamcommunity.com/sharedfiles/filedetails/?id=2931560672) on the Steam Workshop and add it to both your server's and clients' mod list. Copy the mod's key from its `Keys` folder into your server's `keys` folder.

## 2. Add the Central Economy files

FOG ships its own types files so its items can spawn as loot. [Download the CE files](https://github.com/AJfortyfive/FOG_MOD/archive/refs/heads/main.zip) and find the `FOG_CE` folder inside.

1. Copy the whole `FOG_CE` folder into your mission folder, for example `mpmissions/dayzOffline.chernarusplus/`.
2. Open your mission's `cfgeconomycore.xml` and add this inside `<economycore>`:

```xml
<ce folder="FOG_CE">
    <file name="FOG_Types.xml" type="types" />
    <file name="FOG_Spawnabletypes.xml" type="spawnabletypes" />
</ce>
```

3. Edit `FOG_Types.xml` to set how much of each item spawns. Every item ships with `nominal` set to 0, so **nothing spawns until you raise it**.
4. Run the files through an XML validator, then restart the server.

Servers that don't wipe after CE changes need time for loot to cycle. That can take days or weeks depending on player count.

## 3. Default attachments

`FOG_Spawnabletypes.xml` gives belts, vests and helmets a chance to spawn with pouches, holsters and accessories already attached. Edit or remove entries to change that.

## 4. Traders

Expansion Market users can start from the community [FOG market files](https://github.com/austinjames51/DayZ-Expansion-Market-Forward-Operator-Gear). Prices are placeholders, so adjust them for your server.

## Classnames

The full list is on the [Classname List](Classname-List) page. Each item page also lists its classnames.

## Modding FOG items

All FOG clothing and gear uses proper script inheritance, so you can mod a base class and every variant picks it up. Each item page lists its base class, for example `FOG_Crye_G3_Shirt_ColorBase`.

## Renamed classnames

| Old classname | Use instead |
|---|---|
| `FOG_Hoodie_Jacket_Rolled_*` | `FOG_Hoodie_Jacket_*` (same color) |
| `FOG_Bergen_Rucksack_ERDL`, `FOG_Bergen_Rucksack_Woodland` | `FOG_Bergen_Rucksack_M81` |

---
[Home](Home)

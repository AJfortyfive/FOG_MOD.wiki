# Retextures

A retexture is a new variant of a FOG item, the same model wearing your own textures. It's all done in config. This page assumes your textures are already made and converted to `.paa`, and that you've read [Inheritance and Overrides](Modding-Inheritance-and-Overrides).

## How textures get onto a model

Every FOG model has named parts called **selections** whose texture can be swapped from config. Two arrays control them:

- **`hiddenSelections[]`** lists the selection names, set once on the item's base class. You don't change this.
- **`hiddenSelectionsTextures[]`** lists the textures, one per selection, **in the same order**. This is what every variant sets, and what you set.

The Fast MT helmet's base has two selections:

```cpp
hiddenSelections[] = {"camo_acc", "camo_helmet"};
```

So each Fast MT variant gives two textures, in that order:

```cpp
hiddenSelectionsTextures[] =
{
    "FOG_MOD\Helmets\Fast_MT\Data\FASTMT_ArcRails_RG_co.paa",   // 1st -> camo_acc (rails and accessories)
    "FOG_MOD\Helmets\Fast_MT\Data\FASTMT_Helmet_RG_co.paa"      // 2nd -> camo_helmet (the shell)
};
```

**Order matters.** Swap the two lines and the shell texture is painted onto the rails, and the other way round. The selections and their order for every FOG item family are on the [Modding Reference](Modding-Reference).

## Making a new variant

You need:
1. a `CfgPatches` that requires the FOG patch for the item,
2. a declaration of the FOG base class, and
3. your new class inheriting from it, with `scope = 2` and your textures.

```cpp
class CfgPatches
{
    class MyRetex_FOG
    {
        units[] = {};
        weapons[] = {};
        requiredVersion = 0.1;
        requiredAddons[] = {"FOG_Helmet_FASTMT_shit"};   // patch that defines the Fast MT
    };
};

class CfgVehicles
{
    class FOG_Helmet_FASTMT_Base;                        // declare FOG's base

    class MyRetex_Helmet_FASTMT_Urban: FOG_Helmet_FASTMT_Base
    {
        scope = 2;
        displayName = "Fast MT Super HighCut Helmet (Urban)";
        hiddenSelectionsTextures[] =
        {
            "MyRetex\data\fastmt_arcrails_urban_co.paa",   // camo_acc
            "MyRetex\data\fastmt_helmet_urban_co.paa"      // camo_helmet
        };
    };
};
```

What your class gets:

- **The model, slots, armour, weight and everything else** come from `FOG_Helmet_FASTMT_Base`. You only provide textures.
- **`displayName`** is optional; leave it out and the name is inherited. Setting it makes your variant easy to tell apart in game.
- **Texture paths** point into your own PBO, written the same way FOG's are: the PBO prefix, then the folder path, no leading drive letter.

### Reusing FOG's textures

You don't have to replace every selection. Any slot in the array can point at FOG's own texture. For example, keep FOG's black rails and only paint the shell:

```cpp
hiddenSelectionsTextures[] =
{
    "FOG_MOD\Helmets\Fast_MT\Data\FASTMT_ArcRails_Black_co.paa",   // FOG's own
    "MyRetex\data\fastmt_helmet_urban_co.paa"                      // yours
};
```

To find FOG's texture paths, look at any existing variant in FOG's config. See [Reading FOG's configs yourself](Modding-FOG#reading-fogs-configs-yourself).

## Items with several selections

Some items have many selections. Vests often split the carrier, the pouches and the radio, and every one needs an entry. If an item has three selections, give three textures. The First Spear Siege-R uses:

```cpp
hiddenSelections[] = {"camo_vest", "camo_parts", "camo_radio"};
```

A variant for it lists a vest texture, a parts texture and a radio texture, in that order. If you list fewer textures than selections, the missing ones fall back to whatever the model or base defines, which is usually not what you want.

### The `personality` selection

Many shirts end with a selection called `personality`, for example the Crye G3 shirt's `camo`, `cuffs`, `personality`. That's the **player's own skin** (arms and hands showing through), and the game fills it in with the character's skin tone. **Don't give it a texture.** List textures only for the selections before it, the way FOG's own variants do:

```cpp
hiddenSelectionsTextures[] =
{
    "MyRetex\data\g3_shirt_urban_co.paa",   // camo
    "MyRetex\data\g3_cuffs_urban_co.paa"    // cuffs
    // personality: left out on purpose
};
```

## Materials (rvmats)

`hiddenSelectionsMaterials[]` works like the texture array, one entry per selection in the same order, but sets the **material** (`.rvmat`): shine, roughness and normal maps. For a plain colour retexture you **don't need to touch it**. Your variant keeps FOG's materials, which are made for that model.

If you do change materials, know that **damaged items swap materials on their own**. The base's `DamageSystem` lists materials for each damage state (`healthLevels`). When the item gets worn or damaged, it switches to those, which are FOG's. Overriding `healthLevels` in your class fixes that, but for a colour change it's rarely worth it.

## Getting your variant to spawn

A new class doesn't spawn until it's in the server economy. Add it to the server's `types.xml`, and to `spawnabletypes.xml` if it should spawn with attachments, the same way FOG's own items are listed. See [Server Setup](Server-Setup).

```xml
<type name="MyRetex_Helmet_FASTMT_Urban">
    <nominal>3</nominal>
    <lifetime>14400</lifetime>
    <restock>0</restock>
    <min>1</min>
    <quantmin>-1</quantmin>
    <quantmax>-1</quantmax>
    <cost>100</cost>
    <flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="0" deloot="0"/>
    <category name="clothes"/>
    <usage name="Military"/>
</type>
```

## Limits to know

- **You can only texture existing selections.** If a part of the model isn't covered by a selection, its texture is fixed in the model and can't be changed.
- **The UV layout is fixed.** Paint over FOG's own `_co` textures for that item so everything lines up.
- **Worn and ground models share textures.** The texture array applies to the item on the ground, in your hands and on the player, male and female.
- **Toggle selections aren't textures.** Some items have `simpleHiddenSelections[]` (for example `selection_radio` on the First Spear). Those show and hide parts of the model and have nothing to do with retexturing.

### Upcoming UV changes in v1.14

These items get new UV layouts in v1.14. Retextures made for them now will need repainting once v1.14 is out:

- `FOG_Vest_LVMBAV_ColorBase`
- `FOG_Vest_SSMK4_ColorBase`
- `FOG_Vest_D3CRX_ColorBase`
- `FOG_Vest_LBT6094_Base`
- `FOG_Hoodie_Jacket_ColorBase`
- `FOG_Tactical_Hoodie_ColorBase`
- `FOG_G3_Hoodie_ColorBase`
- Possibly `FOG_Gorka_Jacket_ColorBase` and `FOG_Shirt_Polo_ColorBase`

---
[← Modding FOG](Modding-FOG) · [Home](Home)

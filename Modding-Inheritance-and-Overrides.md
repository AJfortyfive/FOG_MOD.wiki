# Inheritance and Overrides

Almost every FOG modding job comes down to two ideas: **inheritance** (a class copying everything from its parent) and **overrides** (changing a class that already exists). This page explains both, plus `requiredAddons`, which makes sure your changes actually apply.

## Inheritance

Every item in DayZ is a class in `CfgVehicles`. A class can inherit from a parent: it gets everything the parent has, and only lists what's different.

```cpp
class Child: Parent
{
    // only what's different from Parent
};
```

### How FOG items are built

Every FOG item family has one hidden **base class** holding all the shared values, and a set of **variants** that only change the textures. Here's the Fast MT helmet, trimmed down:

```cpp
class Mich2001Helmet;                                   // vanilla helmet FOG builds on

class FOG_Helmet_FASTMT_Base: Mich2001Helmet            // FOG's base: all the real values
{
    scope = 0;                                          // hidden, can't spawn
    displayName = "Fast MT Super HighCut Helmet";
    model = "\FOG_MOD\Helmets\Fast_MT\FOG_Fast_MT_G.p3d";
    attachments[] = {"NVG","FOG_HMTL","SF_Comtacs", ...};
    weight = 1000;
    hiddenSelections[] = {"camo_acc","camo_helmet"};
    class DamageSystem { ... };                         // armour and durability
};

class FOG_Helmet_FASTMT_RG: FOG_Helmet_FASTMT_Base      // a variant
{
    scope = 2;                                          // spawnable
    hiddenSelectionsTextures[] =
    {
        "FOG_MOD\Helmets\Fast_MT\Data\FASTMT_ArcRails_RG_co.paa",
        "FOG_MOD\Helmets\Fast_MT\Data\FASTMT_Helmet_RG_co.paa"
    };
};
```

The chain is `FOG_Helmet_FASTMT_RG` → `FOG_Helmet_FASTMT_Base` → `Mich2001Helmet` → … down to vanilla's `Clothing`. The variant only sets `scope` and textures; its weight, armour, slots and everything else come from the base.

**This is why you nearly always work on the base class.** Change a value on `FOG_Helmet_FASTMT_Base` and every colour of the helmet picks it up. The one exception is when a variant sets that same value itself; the variant's own value wins.

### scope

| Value | Meaning |
|---|---|
| `scope = 0` | Private. A template only; can't be spawned. FOG's bases use this. |
| `scope = 1` | Protected. Exists, but hidden from spawn lists and the editor. |
| `scope = 2` | Public. A real item that can spawn. |

New variants you make need `scope = 2`.

### Declaring a class before you use it

To use a class, the config file has to know it exists. If it lives in another addon (vanilla or FOG), you declare it with an empty line:

```cpp
class FOG_Helmet_FASTMT_Base;   // "this exists somewhere else"
```

That's enough to **inherit from it**. It isn't enough to **change it**; for that, see overrides below.

## Overrides

An override re-opens a class that already exists and changes some of its values. Everything you don't mention stays as it was.

```cpp
class Mich2001Helmet;
class FOG_Helmet_FASTMT_Base: Mich2001Helmet   // same name, same parent as FOG uses
{
    weight = 800;                               // only this changes
};
```

### Rule 1: keep the same parent

When you re-open a class, write it with **exactly the same parent** FOG uses. Leave the parent off, or use a different one, and the game either ignores your change or reports an error like `Updating base class Mich2001Helmet->..., by ...`. The parent you need for every FOG family is listed on the [Modding Reference](Modding-Reference).

### Rule 2: sub-classes merge

Sections like `DamageSystem` are classes inside the item. When you re-open them, you also only write the parts you change:

```cpp
class FOG_Helmet_FASTMT_Base: Mich2001Helmet
{
    class DamageSystem
    {
        class GlobalArmor
        {
            class Projectile
            {
                class Health { damage = 0.4; };   // everything else in DamageSystem is untouched
            };
        };
    };
};
```

### Rule 3: arrays are replaced

A normal array assignment **replaces the whole list**:

```cpp
attachments[] = {"NVG","FOG_HMTL"};   // the helmet now has ONLY these two slots
```

To add to a list without rewriting it, use `+=`. FOG does this itself to fit vanilla items into its slots:

```cpp
inventorySlot[] += {"FOG_navagation_slot"};   // keeps the existing slots, adds one
```

`+=` can only add. To remove something, write out the full list without it.

### Override or new class?

| You want to… | Do this |
|---|---|
| Change every existing copy of an item (server balance, slot changes) | **Override** the FOG base class |
| Add a new colour or version alongside FOG's | **Inherit** from the FOG base into a new class with your own name |

New classes should use **your own prefix** (`MyMod_...`) so they never clash with FOG or other mods.

## requiredAddons and load order

Configs are combined in load order, and **the last one to touch a value wins**. If your override loads before FOG, FOG's config loads afterwards and puts its values back. Your change silently disappears.

`requiredAddons[]` in your `CfgPatches` tells the game which addons must load **before** yours:

```cpp
class CfgPatches
{
    class MyMod_FOG_Tweaks                      // your own unique name
    {
        units[] = {};
        weapons[] = {};
        requiredVersion = 0.1;
        requiredAddons[] =
        {
            "FOG_Helmet_FASTMT_shit"            // the FOG patch that defines the Fast MT
        };
    };
};
```

**Always require the FOG patch that defines the class you touch.** FOG is split into many small patches, roughly one per item folder, so requiring "FOG" in general isn't possible. Each item family's patch name is on the [Modding Reference](Modding-Reference). If you touch several FOG items, list all their patches:

```cpp
requiredAddons[] = {"FOG_Helmet_FASTMT_shit", "FOG_Vest_TacTec_stuff", "FOG_MOD_Slots"};
```

The patch names are used exactly as FOG defines them, odd ones included. They have to match character for character.

## Common problems

| Symptom | Likely cause |
|---|---|
| Your change does nothing | Missing or wrong FOG patch in `requiredAddons`, so FOG loaded after you |
| `Updating base class ...` error | You re-opened a FOG class with a different parent, or none |
| `Undefined base class ...` | You inherited from a class without declaring it first (`class X;`), or the addon defining it isn't loaded |
| An item lost all its slots | You used `attachments[] = {...}` with only the new slot. Use `+=` or list them all |
| Only one colour changed | You overrode a variant instead of the base, or that variant sets the value itself |

---
[← Modding FOG](Modding-FOG) · [Home](Home)

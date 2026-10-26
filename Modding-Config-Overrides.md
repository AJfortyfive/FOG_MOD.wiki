# Config Overrides

Overrides change items that already exist: more armour on a helmet, an extra pouch slot on a vest, a lighter backpack. Every copy of the item on your server picks up the change, including ones already in the world. Read [Inheritance and Overrides](Modding-Inheritance-and-Overrides) first; the three rules there apply to everything on this page.

## The basic shape

Every override file looks like this:

```cpp
class CfgPatches
{
    class MyServer_FOG_Tweaks
    {
        units[] = {};
        weapons[] = {};
        requiredVersion = 0.1;
        requiredAddons[] = {"FOG_Helmet_FASTMT_shit"};   // FOG patch(es) you change
    };
};

class CfgVehicles
{
    class Mich2001Helmet;                                 // parent, declared
    class FOG_Helmet_FASTMT_Base: Mich2001Helmet          // FOG class, same parent as FOG
    {
        // only the values you change
    };
};
```

For any FOG item, find its **base class**, **parent** and **patch name** on the [Modding Reference](Modding-Reference), then override the base so every colour gets the change.

---

## Attachments

Two entries decide what goes where:

| Entry | Lives on | Meaning |
|---|---|---|
| `attachments[]` | The **container** (helmet, vest, belt, bag…) | The slots this item has |
| `inventorySlot[]` | The **item** that goes in | The slots this item fits into |

An item goes into a slot only when the slot is in the container's `attachments[]` **and** in the item's `inventorySlot[]`. Slot names for everything FOG adds are on [Attachment Slots](Attachment-Slots).

### Adding a slot to an item

`+=` adds slots and keeps the existing ones. This gives the MICH 2000 the task light slot:

```cpp
class Mich2001Helmet;
class FOG_Helmet_MICH2000_Base: Mich2001Helmet
{
    attachments[] += {"FOG_HMTL"};
};
```

> **Adding a slot doesn't add a mount on the model.** Attachments show up at mount points (proxies) built into the model, and FOG's models only have mounts for the slots they ship with. The MICH 2000 has no task light mount. With the change above the light can be attached, but it **won't show on the helmet**, and anything that depends on where it sits (like where the beam comes from) may not behave right. That's a model limit and can't be fixed in config. Adding slots works best for things where looks don't matter. Removing slots, below, is always safe visually.

### Removing a slot

`+=` can't remove anything, so write the full list without the slot. This removes the battery pack slot from the Fast MT:

```cpp
class Mich2001Helmet;
class FOG_Helmet_FASTMT_Base: Mich2001Helmet
{
    attachments[] =
    {
        "NVG", "FOG_HMTL", "SF_Comtacs", "FOG_ear_cover",
        "FOG_mand", "FOG_MT_Cover", "FOG_small_patch"
    };
};
```

Copy the item's current list from its wiki page (its **Attachment slots** section shows every slot), then remove what you don't want.

### Making an item fit a slot

To let another item go into a FOG slot, add the slot to **that item's** `inventorySlot[]`. FOG does this itself for several vanilla medical items. This makes vanilla charcoal tablets fit FOG's painkiller slot:

```cpp
class CfgPatches
{
    class MyServer_FOG_Slots
    {
        units[] = {};
        weapons[] = {};
        requiredVersion = 0.1;
        requiredAddons[] = {"DZ_Gear_Medical", "FOG_MOD_Slots"};
    };
};

class CfgVehicles
{
    class Edible_Base;
    class CharcoalTablets: Edible_Base
    {
        inventorySlot[] += {"FOG_painkillers2"};
    };
};
```

### Scripted slots

Some FOG items have **scripted behaviour tied to their slots**. For example, the Fast MT cover blocks the battery pack and small patch slots while it's fitted, and NVG mounts control the NVG. These rules are listed under **Features** on each item's page. Removing or renaming slots on these items can break that behaviour, so test them in game.

---

## Armour and protection

Armour lives in `DamageSystem > GlobalArmor`. Each damage type has three values, and each value is a **multiplier on the damage that reaches the player**:

```cpp
class GlobalArmor
{
    class Projectile                 // bullets
    {
        class Health { damage = 0.25; };   // player takes 25% of the health damage (-75%)
        class Blood  { damage = 0;    };   // no bleeding from hits it stops
        class Shock  { damage = 0.5;  };   // half the shock (knock-out) damage
    };
    class Melee        { ... };      // melee weapons and fists
    class Infected     { ... };      // zombie hits
    class FragGrenade  { ... };      // explosions
};
```

| Value | Effect |
|---|---|
| `1` | No protection. The full damage gets through. |
| `0.5` | Half the damage gets through. |
| `0.25` | A quarter gets through. The wiki shows this as **−75%**. |
| `0` | Full protection from that type. |

**Lower numbers mean more protection.** The **Damage reduction** row on each item page shows the Health values as percentages.

### Example: tougher Fast MT, better against bullets

```cpp
class Mich2001Helmet;
class FOG_Helmet_FASTMT_Base: Mich2001Helmet
{
    class DamageSystem
    {
        class GlobalHealth
        {
            class Health { hitpoints = 450; };   // durability, up from 300
        };
        class GlobalArmor
        {
            class Projectile
            {
                class Health { damage = 0.15; };   // bullets: -85% instead of -75%
                class Shock  { damage = 0.4;  };
            };
        };
    };
};
```

Only the values written change. Melee, Infected, FragGrenade and the item's damage textures all stay as FOG set them.

### Durability

`hitpoints` under `GlobalHealth > Health` is the item's own health, shown on the wiki as **Durability**. When it runs out the item is ruined and stops protecting. Higher values last longer. Leave `healthLevels` alone; it only controls how the item looks as it gets damaged.

---

## Other essential entries

All of these go straight inside the item's class.

| Entry | What it does | Example |
|---|---|---|
| `displayName` | Name shown in game | `displayName = "Fast MT (Server Edition)";` |
| `descriptionShort` | Inventory description | `descriptionShort = "...";` |
| `weight` | Weight in grams, empty | `weight = 800;` |
| `itemSize[]` | Squares it takes in inventory, width × height | `itemSize[] = {4,3};` |
| `itemsCargoSize[]` | Its own storage grid, width × height (clothing, vests, bags) | `itemsCargoSize[] = {6,5};` |
| `heatIsolation` | Insulation, 0 to 1. Higher is warmer | `heatIsolation = 0.25;` |
| `varWetMax` | How wet it can get, 0 to 1. Lower is more waterproof | `varWetMax = 0.249;` |
| `quickBarBonus` | Extra quickbar slots while worn | `quickBarBonus = 2;` |
| `visibilityModifier` | How visible the wearer is to infected. Lower is stealthier | `visibilityModifier = 0.7;` |
| `repairableWithKits[]` | Repair kits that work on it | `repairableWithKits[] = {8};` |
| `repairCosts[]` | How much of the kit each repair uses, one number per kit in `repairableWithKits` | `repairCosts[] = {25};` |
| `noHelmet`, `noMask`, `noEyewear` | Headgear only: blocks wearing that slot at the same time (1 = blocked) | `noMask = 0;` |

### Repair kit numbers

| Number | Kit |
|---|---|
| 2 | Duct Tape |
| 3 | Leather Sewing Kit |
| 4 | Sharpening Stone |
| 5 | Sewing Kit |
| 7 | Electronic Repair Kit |
| 8 | Epoxy Putty |

### Watch for values set on variants

A few FOG items set some values on each colour variant instead of the base. For example, every Crye G3 Pants variant sets its own `visibilityModifier`. Overriding that value on the base won't change those variants. You'd have to override each variant, with the base as its parent:

```cpp
class FOG_Pants_Crye_G3_ColorBase;   // declare the base
class FOG_Pants_Crye_G3_MC: FOG_Pants_Crye_G3_ColorBase
{
    visibilityModifier = 0.6;
};
```

If a base override doesn't seem to apply to some colours, check whether that colour sets the value itself.

---

## A complete example

One server tweak mod changing two FOG items:

```cpp
class CfgPatches
{
    class MyServer_FOG_Balance
    {
        units[] = {};
        weapons[] = {};
        requiredVersion = 0.1;
        requiredAddons[] =
        {
            "FOG_Helmet_FASTMT_shit",
            "FOG_Vest_TacTec_stuff"
        };
    };
};

class CfgVehicles
{
    class Mich2001Helmet;
    class Clothing;

    // Fast MT: heavier, tougher, no battery pack slot
    class FOG_Helmet_FASTMT_Base: Mich2001Helmet
    {
        weight = 1200;
        attachments[] =
        {
            "NVG", "FOG_HMTL", "SF_Comtacs", "FOG_ear_cover",
            "FOG_mand", "FOG_MT_Cover", "FOG_small_patch"
        };
        class DamageSystem
        {
            class GlobalHealth { class Health { hitpoints = 450; }; };
        };
    };

    // 5.11 TacTec: one more quickbar slot, a little less bullet protection
    class FOG_Vest_TacTec_Base: Clothing
    {
        quickBarBonus = 4;
        class DamageSystem
        {
            class GlobalArmor
            {
                class Projectile { class Health { damage = 0.35; }; };
            };
        };
    };
};
```

Pack it, load it after FOG on the server and clients, and check the items in game.

---
[← Modding FOG](Modding-FOG) · [Home](Home)

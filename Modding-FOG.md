# Modding FOG

These guides show you how to build your own mod on top of FOG using config files only: retextures, tweaks to stats and slots, and new variants. They assume you already know how to pack a PBO and test it in game. Scripting isn't covered here.

## The guides

1. **[Inheritance and Overrides](Modding-Inheritance-and-Overrides)**: how classes, parents, `requiredAddons` and load order work. Read this first; everything else builds on it.
2. **[Retextures](Modding-Retextures)**: new colour variants of FOG items using your own textures.
3. **[Config Overrides](Modding-Config-Overrides)**: changing attachments, armour, durability, weight, storage and other values on existing FOG items.
4. **[Modding Reference](Modding-Reference)**: every FOG item family with its base class, the parent you have to declare, the CfgPatches name to require, and its texture selections in order.

## How a FOG addon works

You never edit or repack FOG itself. You make a **separate mod** with its own `config.cpp` that loads **after** FOG and either:

- **adds new classes** that inherit from FOG classes (for example a new colour of the Fast MT helmet), or
- **overrides existing FOG classes**, changing values on items that already exist (for example more armour on the Fast MT helmet).

Your mod then runs alongside FOG: `-mod=@FOG;@YourMod`. Config changes affect what players see and carry, so **both the server and every client need your mod loaded**.

> Don't repack or re-upload FOG's PBOs or files. Your mod should require FOG, not contain it.

## What you can and can't change

| You can | You can't |
|---|---|
| Swap the textures on any texture selection a model already has | Add new texture selections to a FOG model |
| Make new variant classes with your own textures | Change the shape, UVs, fit or weighting of a FOG model |
| Change stats: armour, durability, weight, insulation, wetness, storage, item size | Add or move attachment points, proxies or memory points on a model |
| Add or remove attachment slots, and change which slots an item fits in | Fix clipping or stretching on a model |
| Change names and descriptions | Edit scripted behaviour (that's a scripting job) |

### Why FOG's models are off limits

FOG's `.p3d` models ship **binarized**. When a mod is packed, each model is converted into a compiled, game-ready format. That's what's inside the PBO, and it can't be opened or edited in Object Builder or Blender. The editable source models aren't shipped.

In practice:

- **You can reference FOG's models.** A new class can use `model = "\FOG_MOD\..."` and point at a FOG `.p3d`, and it will work.
- **You can only texture what the model already exposes.** Every model has a fixed set of named texture selections (`camo`, `camo_vest`, `camo_helmet` and so on). Those names are listed on the [Modding Reference](Modding-Reference). A texture aimed at a selection the model doesn't have does nothing.
- **The UV layout is fixed.** Your textures have to follow the same layout as FOG's own textures for that item. The easiest starting point is FOG's own `_co.paa` for the item, used as a template.
- **Fit and animation come from the model.** If a piece of gear clips, stretches or floats, no config change can fix it.
- **Attachment mounts are in the model.** You can add a slot in config, but the attached item only shows if the model has a mount point (proxy) for it. See [Config Overrides](Modding-Config-Overrides#adding-a-slot-to-an-item).

## Reading FOG's configs yourself

This wiki covers what you need for most work. To dig deeper:

- Unpack the FOG PBO with any PBO tool. The configs inside are usually binarized, as `config.bin` files instead of `config.cpp`.
- Convert them back to readable text with **CfgConvert** from DayZ Tools: `CfgConvert.exe -txt -dst config.cpp config.bin`

## Quick glossary

| Term | Meaning |
|---|---|
| **Class** | One entry in the config: an item, a base or a sub-section like `DamageSystem`. |
| **Parent / base class** | The class another one inherits from, written after the colon: `class Child: Parent`. |
| **Variant** | A spawnable item that only changes textures, like `FOG_Helmet_FASTMT_RG`. |
| **Base / ColorBase** | FOG's hidden parent for an item family, holding all the shared values. |
| **CfgPatches** | The block at the top of every `config.cpp` that names the addon and what it depends on. |
| **requiredAddons** | The list of CfgPatches your addon must load after. |
| **Selection** | A named part of a model whose texture can be swapped from config. |

---
[Home](Home)

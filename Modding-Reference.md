# Modding Reference

Everything you need to target a FOG item from your own config, one row per item family. See [Inheritance and Overrides](Modding-Inheritance-and-Overrides) for how each column is used.

- **Base class**: the class to inherit from (new variants) or override (changes to every colour).
- **Declare parent**: the parent to write when you override the base: `class FOG_X_Base: Parent`. Declare the parent first with `class Parent;`.
- **requiredAddons**: the FOG CfgPatches to list in your `requiredAddons[]`.
- **Texture selections**: the `hiddenSelections` in order. Your `hiddenSelectionsTextures[]` must follow this order. Skip `personality`; that's the player's skin (see [Retextures](Modding-Retextures#the-personality-selection)).

Items marked *(v1.14)* aren't released yet.

[Shirts and Jackets](#shirts-and-jackets) · [Pants and Shorts](#pants-and-shorts) · [Hats and Headsets](#hats-and-headsets) · [Helmets](#helmets) · [Helmet Accessories](#helmet-accessories) · [Night Vision](#night-vision) · [Masks and Gas Masks](#masks-and-gas-masks) · [Eyewear](#eyewear) · [Gloves](#gloves) · [Footwear](#footwear) · [Vests and Plate Carriers](#vests-and-plate-carriers) · [Vest Pouches and Panels](#vest-pouches-and-panels) · [Belts](#belts) · [Belt Pouches and Holsters](#belt-pouches-and-holsters) · [Backpacks](#backpacks) · [Ghillies and Hoods](#ghillies-and-hoods) · [Morale Patches](#morale-patches) · [Melee Weapons and Tools](#melee-weapons-and-tools) · [Miscellaneous](#miscellaneous)

<a id="shirts-and-jackets"></a>
## Shirts and Jackets

| Item | Base class | Declare parent | requiredAddons | Texture selections |
|---|---|---|---|---|
| [AEM01 Jacket](AEM01-Jacket) | `FOG_AEM01_Jacket_ColorBase` | `Clothing` | `"FOG_Shirts_AEM01_Jacket"` | `camo` |
| [Arcteryx Gryphon Jacket](Arcteryx-Gryphon-Jacket) | `FOG_Jacket_ArcteryxGryphon_ColorBase` | `Clothing` | `"FOG_Shirts_ArcteryxGryphon"` | `camo` |
| [Arctic Expedition Jacket](Arctic-Expedition-Jacket) | `FOG_Shirt_ArcticJacket_ColorBase` | `Clothing` | `"FOG_Shirt_ArcticJacket"` | `camo` |
| [Athletic Hoodie](Athletic-Hoodie) *(v1.14)* | `FOG_AthleticHoodie_ColorBase` | `Clothing` | `"FOG_Shirt_AthleticHoodie"` | `camo` |
| [Aviation Flight Suit](Aviation-Flight-Suit) | `FOG_FlightSuit_ColorBase` | `Clothing` | `"FOG_MOD_Outfit_FlightSuit"` | `camo_top` → `camo_pants` |
| [Button Up Short Sleeve](Button-Up-Short-Sleeve) | `FOG_ButtonUp_ColorBase` | `Clothing` | `"FOG_MOD_Shirt_ButtonUp"` | `camo` → `personality` |
| [Combat T-Shirt](Combat-T-Shirt) | `FOG_Tshirt_ColorBase` | `Clothing` | `"FOG_Tshirt_Black_Shit"` | `camo` → `personality` |
| [Cronen Athletic Shirt](Cronen-Athletic-Shirt) | `FOG_Cronen_Shirt_ColorBase` | `Clothing` | `"FOG_Cronen_Shirt_Shit"` | `camo` → `personality` |
| [Crye G2 Combat Shirt](Crye-G2-Combat-Shirt) | `FOG_Crye_G2_Shirt_ColorBase` | `Clothing` | `"FOG_Shirts_Crye_G2"` | `camo` → `camocuffs` → `personality` |
| [Crye G3 Combat Shirt](Crye-G3-Combat-Shirt) | `FOG_Crye_G3_Shirt_ColorBase` | `Clothing` | `"FOG_Crye_G3_Shirt_Shit"` | `camo` → `cuffs` → `personality` |
| [Crye G3 with Hoodie](Crye-G3-with-Hoodie) | `FOG_G3_Hoodie_ColorBase` | `Clothing` | `"FOG_MOD_Shirts_G3Hoodie"` | `camo_g3` → `camo_hoodie` → `personality` |
| [Drug Rug Hoodie](Drug-Rug-Hoodie) | `FOG_DrugRug_ColorBase` | `Clothing` | `"FOG_Shirts_DrugRug"` | `camo` |
| [Enhanced PCU](Enhanced-PCU) | `FOG_Enhanced_PCU_ColorBase` | `Clothing` | `"FOG_Enhanced_PCU_Shit"` | `camo` |
| [Flanel Operators Shirt](Flanel-Operators-Shirt) | `FOG_511_Shirt_ColorBase` | `Clothing` | `"FOG_511_Shirt_Shit"` | `camo` → `personality` |
| [Flexion Softshell Jacket](Flexion-Softshell-Jacket) | `FOG_Jacket_SoftShell_ColorBase` | `Clothing` | `"FOG_Jacket_SoftShell_Shit"` | `camo` |
| [Gorka Jacket](Gorka-Jacket) | `FOG_Gorka_Jacket_ColorBase` | `Clothing` | `"FOG_Gorka_Jacket_Shit"` | `camo_shirt` → `camo_pads` |
| [Heavy Riders Jacket](Heavy-Riders-Jacket) | `FOG_HeavyRiders_Jacket_ColorBase` | `Clothing` | `"FOG_HeavyRiders_Jacket_Shit"` | `camo` |
| [Hooded Parka](Hooded-Parka) | `FOG_Hooded_Parka_ColorBase` | `Clothing` | `"FOG_Hooded_Parka_Shit"` | `camo` |
| [ISOF Combat Jacket](ISOF-Combat-Jacket) | `FOG_Shirt_ISOF_Jacket_ColorBase` | `Clothing` | `"FOG_Shirt_ISOF_Jacket_Shit"` | `camo_jacket` → `camo_shirt` |
| [L9 Patagonia Field Shirt](L9-Patagonia-Field-Shirt) | `FOG_L9Patagonia_ColorBase` | `Clothing` | `"FOG_MOD_Shirt_L9Patagonia"` | `camo` → `personality` |
| [MTF Uniform Top](MTF-Uniform-Top) | `FOG_MTF_Shirt_ColorBase` | `Clothing` | `"FOG_MTF_Shirt_Shit"` | `camo` |
| [Polo Shirt](Polo-Shirt) | `FOG_Shirt_Polo_ColorBase` | `Clothing` | `"FOG_Shirt_Polo_Shit"` | `camo` → `personality` |
| [Pull Over Hoodie](Pull-Over-Hoodie) | `FOG_Hoodie_Jacket_ColorBase` | `Clothing` | `"FOG_Hoodie_Jacket_Shit"` | `camo` → `personality` |
| [Tactical Fleece Jacket](Tactical-Fleece-Jacket) | `FOG_Tactical_Fleece_ColorBase` | `Clothing` | `"FOG_Tactical_Fleece_Shit"` | `camo` |
| [Tactical Hoodie](Tactical-Hoodie) | `FOG_Tactical_Hoodie_ColorBase` | `Clothing` | `"FOG_Tactical_Hoodie_Shit"` | `camo` |
| [Tactical Winter Coat](Tactical-Winter-Coat) | `FOG_Shirt_Tactical_Coat_Base` | `Clothing` | `"FOG_Shirt_Tactical_Coat_Shit"` | `camo` → `fur` |
| [Urban Fighters Jacket](Urban-Fighters-Jacket) | `FOG_UFJ_Shirt_ColorBase` | `Clothing` | `"FOG_UFJ_Shirt_Shit"` | `camo_base` → `camo_hood` → `camo_pads` |
| [Urban Utility Jacket](Urban-Utility-Jacket) | `FOG_Shirt_UrbanUtilityJacket_Base` | `Clothing` | `"FOG_Shirt_UrbanUtilityJacket"` | `camo` |
| [USGI FRACU Top](USGI-FRACU-Top) | `FOG_Shirt_FRACU_Top_ColorBase` | `Clothing` | `"FOG_Shirts_FRACU_Top"` | `camo` → `camo_cuff` → `personality` |
| [Velocity Systems Rugby Shirt](Velocity-Systems-Rugby-Shirt) | `FOG_RugbyShirt_ColorBase` | `Clothing` | `"FOG_Shirts_Rugby"` | `camo` → `personality` |
| [Woobie Hoodie](Woobie-Hoodie) | `FOG_WoobieHoodie_ColorBase` | `Clothing` | `"FOG_Shirts_WoobieHoodie"` | `camo` |

<a id="pants-and-shorts"></a>
## Pants and Shorts

| Item | Base class | Declare parent | requiredAddons | Texture selections |
|---|---|---|---|---|
| [Arctic Weather Pants](Arctic-Weather-Pants) | `FOG_ArcticPants_ColorBase` | `Clothing` | `"FOG_MOD_Pants_ArcticPants"` | `camo` |
| [Athletic Shorts](Athletic-Shorts) | `FOG_AthleticShorts_Base` | `Clothing` | `"FOG_MOD_Pants_AthleticShorts"` | `camo` → `camo_acc` → `personality` |
| [Crye Field Pants](Crye-Field-Pants) | `FOG_FieldPants_ColorBase` | `Clothing` | `"FOG_MOD_Pants_FieldPants"` | `camo` |
| [Crye G2 Combat Pants](Crye-G2-Combat-Pants) | `FOG_Pants_Crye_G2_ColorBase` | `Clothing` | `"FOG_Pants_Crye_G2"` | `camo` |
| [Crye G2 Combat Pants (Holster)](Crye-G2-Combat-Pants-Holster) | `FOG_Pants_Crye_G2_Holster_ColorBase` | `Clothing` | `"FOG_Pants_Crye_G2"` | `camo` → `camo_holster` |
| [Crye G3 Combat Pants](Crye-G3-Combat-Pants) | `FOG_Pants_Crye_G3_ColorBase` | `Clothing` | `"FOG_Pants_Crye_G3_Shit"` | `camo_belt` → `camo_pants` |
| [Field Shorts](Field-Shorts) | `FOG_FieldShorts_ColorBase` | `Clothing` | `"FOG_MOD_Pants_FieldShorts"` | `camo` → `personality` |
| [G99 Pants](G99-Pants) | `FOG_G99_Pants_ColorBase` | `Clothing` | `"FOG_Clothing_Pants_G99"` | `camo` |
| [Gorka Pants](Gorka-Pants) | `FOG_Gorka_Pants_ColorBase` | `Clothing` | `"FOG_Gorka_Pants_Shit"` | `camo_pants` → `camo_pads` |
| [L9 Patagonia Pants](L9-Patagonia-Pants) | `FOG_L9_PatagoniaPants_ColorBase` | `Clothing` | `"FOG_MOD_Pants_L9_Patagonia"` | `camo` |
| [MTF Uniform Pants](MTF-Uniform-Pants) | `FOG_MTF_Pants_ColorBase` | `Clothing` | `"FOG_MTF_Pants_Shit"` | `camo` |
| [UFPro HT Pants](UFPro-HT-Pants) *(v1.14)* | `FOG_Pants_UFProHT_ColorBase` | `Clothing` | `"FOG_Pants_UFProHT"` | `camo` |
| [Urban Fighter Pants](Urban-Fighter-Pants) | `FOG_UFP_Pants_ColorBase` | `Clothing` | `"FOG_UFP_Pants_Shit"` | `camo_pants` → `camo_kneepads` |
| [USGI FRACU Trousers](USGI-FRACU-Trousers) | `FOG_Pants_FRACU_ColorBase` | `Clothing` | `"FOG_Pants_FRACU"` | `camo` |

<a id="hats-and-headsets"></a>
## Hats and Headsets

| Item | Base class | Declare parent | requiredAddons | Texture selections |
|---|---|---|---|---|
| [Comtac 3 Headset](Comtac-3-Headset) | `FOG_COMTAC3_Headset_ColorBase` | `Clothing` | `"FOG_COMTAC3_Headset_Stuff"` | `camo` |
| [Comtac 4 Amp Headset](Comtac-4-Amp-Headset) | `FOG_Comtac4_Headset_ColorBase` | `Clothing` | `"FOG_Gear_Headsets_Comtac4"` | `camo` |
| [EARMOR M32 Headset](EARMOR-M32-Headset) | `FOG_M32_Headset_ColorBase` | `Clothing` | `"FOG_M32_Headset_Stuff"` | `camo` |
| [Fleece Cap](Fleece-Cap) | `FOG_Fleececap_ColorBase` | `Clothing` | `"FOG_MOD_FleeceCap"` | `camo` |
| [Ghost's Headset](Ghosts-Headset) | `FOG_Ghost_Headset_ColorBase` | `Clothing` | `"FOG_Ghost_Mask_New_Stuff"` | `camo_headset` |
| [Knight's Mask](Knights-Mask) | `FOG_Knight_Mask_ColorBase` | `Clothing` | `"FOG_Knight_Mask_Stuff"` | `camo` |
| [OpsCore AMP Headset](OpsCore-AMP-Headset) | `FOG_AMP_Headset_ColorBase` | `Clothing` | `"FOG_Gear_Headsets_AMP"` | `camo` |
| [Patrol Cap](Patrol-Cap) | `FOG_SoftCap_ColorBase` | `Clothing` | `"FOG_MOD_SoftCap"` | `camo` |
| [Ronin Ballcap](Ronin-Ballcap) | `FOG_Ronin_Hat_ColorBase` | `Clothing` | `"FOG_Ronin_Hat_Stuff"` | `camo` |
| [Tactical Boonie](Tactical-Boonie) | `FOG_Boonie_ColorBase` | `Clothing` | `"FOG_MOD_Headgear_Boonie"` | `camo` |
| [Watch Cap](Watch-Cap) | `FOG_Watchcap_ColorBase` | `Clothing` | `"FOG_MOD_WatchCap"` | `camo` |

<a id="helmets"></a>
## Helmets

| Item | Base class | Declare parent | requiredAddons | Texture selections |
|---|---|---|---|---|
| [AJs Fast SF Helmet](AJs-Fast-SF-Helmet) | `FOG_Helmet_AJs_FAST_SF_Base` | `FOG_Helmet_FAST_SF_Base` | `"FOG_Helmet_FAST_SF_shit"` | `camo_helmet` → `camo_mount` → `camo_rail` → `camo_airframe` |
| [Crye Airframe](Crye-Airframe) | `FOG_Helmet_Airframe_Base` | `Mich2001Helmet` | `"FOG_Helmet_Airframe_shit"` | `camo_base` → `camo_velcro` |
| [Fast Bump Helmet](Fast-Bump-Helmet) | `FOG_Helmet_FAST_Bump_Base` | `Mich2001Helmet` | `"FOG_Helmet_FAST_Bump_shit"` | `camo_base` → `patch_callsign` |
| [Fast MT Super HighCut Helmet](Fast-MT-Super-HighCut-Helmet) | `FOG_Helmet_FASTMT_Base` | `Mich2001Helmet` | `"FOG_Helmet_FASTMT_shit"` | `camo_acc` → `camo_helmet` |
| [Fast SF Helmet](Fast-SF-Helmet) | `FOG_Helmet_FAST_SF_Base` | `Mich2001Helmet` | `"FOG_Helmet_FAST_SF_shit"` | `camo_helmet` → `camo_mount` → `camo_rail` |
| [Galvion Caimen Helmet](Galvion-Caimen-Helmet) | `FOG_Helmet_Caimen_Base` | `Mich2001Helmet` | `"FOG_Helmet_Caimen"` | `camo` |
| [Gentex HGU-56/P](Gentex-HGU-56-P) | `FOG_Helmet_HGU56_ColorBase` | `Mich2001Helmet` | `"FOG_MOD_Helmet_HGU56"` | `camo` |
| [MICH 2000 Helmet](MICH-2000-Helmet) | `FOG_Helmet_MICH2000_Base` | `Mich2001Helmet` | `"FOG_MOD_Helmet_MICH2000"` | `camo` |
| [MICH 2002 Helmet](MICH-2002-Helmet) *(v1.14)* | `FOG_Helmet_MICH2002_Base` | `Mich2001Helmet` | `"FOG_MOD_Helmet_MICH2002"` | `camo` |
| [MTEK Flux Helmet](MTEK-Flux-Helmet) | `FOG_Helmet_MTEK_Flux_Base` | `Mich2001Helmet` | `"FOG_Helmet_MTEK_Flux"` | `camo_helmet` → `camo_velcro` |
| [Team Wendy Exfil](Team-Wendy-Exfil) | `FOG_Helmet_Exfil_Base` | `Mich2001Helmet` | `"FOG_Helmet_Exfil_shit"` | `camo` |

<a id="helmet-accessories"></a>
## Helmet Accessories

| Item | Base class | Declare parent | requiredAddons | Texture selections |
|---|---|---|---|---|
| [Comtac 3 Headphones](Comtac-3-Headphones) | `FOG_Comtac3_Headphones_Base` | `Inventory_Base` | `"FOG_Helmet_Accessories_Comtac3"` | `arc` → `comtac` |
| [Comtac IV](Comtac-IV) | `FOG_Comtac_IV_Base` | `Inventory_Base` | `"FOG_Helmet_Accessories_Comtac4"` | `camo` |
| [Crye Airframe Cover](Crye-Airframe-Cover) | `FOG_Airframe_Cover_Base` | `Inventory_Base` | `"FOG_Helmet_Accessories_AFCover"` | `camo_cover` |
| [EARMOR M32 Headset (Helmet Mount)](EARMOR-M32-Headset-Helmet-Mount) | `FOG_M32_Helmet_ColorBase` | `Inventory_Base` | `"FOG_M32_Headset_Stuff"` | `camo` |
| [FAST MT Cover](FAST-MT-Cover) | `FOG_FASTMT_Cover_Base` | `Inventory_Base` | `"FOG_Helmet_Accessories_MTCover"` | `camo` |
| [FAST MT Mandable](FAST-MT-Mandable) | `FOG_FastMT_Mandable_Base` | `Inventory_Base` | `"FOG_Helmet_Accessories_MTMand"` | `camo` |
| [FAST SF Battery Pack](FAST-SF-Battery-Pack) | `FOG_SF_BatteryPack_Base` | `Inventory_Base` | `"FOG_Helmet_Accessories_MK1Pack"` | `batterypack` → `helstar3` |
| [FAST SF Cover](FAST-SF-Cover) | `FOG_SF_Cover_Base` | `Inventory_Base` | `"FOG_Helmet_Accessories_SFCover"` | `camo` |
| [FC Torus Battery Pack](FC-Torus-Battery-Pack) | `FOG_FC_Torus_BattPack_ColorBase` | `Inventory_Base` | `"FOG_MOD_Acc_FC_Torus"` | `camo` |
| [Helmet Mounted Task Light](Helmet-Mounted-Task-Light) | `FOG_HMTL_Light_Base` | `UniversalLight` | `"FOG_Helmet_Accessories_HMTL"` | `camo` → `reflector` → `glass` → `reflector_far` |
| [HGU MFS Shield](HGU-MFS-Shield) | `FOG_HGU_MFS_ColorBase` | `Inventory_Base` | `"FOG_MOD_Helmet_HGU56"` | `camo` |
| [HGU Visor](HGU-Visor) | `FOG_HGU_Visor_ColorBase` | `Inventory_Base` | `"FOG_MOD_Helmet_HGU56"` | `camo` |
| [IR_Marker](IR-Marker) | `FOG_IR_Marker_Base` | `Inventory_Base` | `"FOG_Helmet_Accessories_IR_Marker"` | `camo` |
| [Manta Strobe](Manta-Strobe) | `FOG_Manta_Strobe_Base` | `Inventory_Base` | `"FOG_Helmet_Accessories_MantaStrobe"` | `camo` |
| [MOHOC Helmet Camera](MOHOC-Helmet-Camera) | `FOG_MOHOC_Base` | `Inventory_Base` | `"FOG_Helmet_Accessories_MOHOC"` | `camo` |
| [OpsCore AMP Headphones (Helmet)](OpsCore-AMP-Headphones-Helmet) | `FOG_AMP_ColorBase` | `Inventory_Base` | `"FOG_MOD_Headgear_AMP"` | `camo1` → `camo2` |
| [RAC Headphones](RAC-Headphones) | `FOG_FastMT_RAC_Base` | `Inventory_Base` | `"FOG_Helmet_Accessories_RAC"` | `camo` |

<a id="night-vision"></a>
## Night Vision

| Item | Base class | Declare parent | requiredAddons | Texture selections |
|---|---|---|---|---|
| [L3Harris ANVIS9](L3Harris-ANVIS9) | `FOG_ANVIS9_Base` | `NVGoggles` | `"FOG_MOD_NVG_ANVIS9"` | `camo_housing` → `camo_lens` |
| [L3Harris GPNVG18](L3Harris-GPNVG18) | `FOG_GPNVG_Base` | `NVGoggles` | `"FOG_GPNVG_Tarzier_stuff"` | `camo` → `camo_mount` |
| [L3Harris GPNVG18 - GSGM](L3Harris-GPNVG18-GSGM) | `FOG_GPNVG_GSGM_Base` | `NVGoggles` | `"FOG_GPNVG_Tarzier_stuff"` | `camo_gp` → `camo_gsgm` |
| [PVS-31A](PVS-31A) | `FOG_PVS31A_Base` | `FOG_NVG_Togglable_Base` | `"FOG_MOD_PVS31A"` | `camo` → `camo_mount` |
| [UAPNVG Chimera](UAPNVG-Chimera) | `FOG_UAPNVG_Base` | `FOG_NVG_Togglable_Base` | `"FOG_MOD_NVG_UAPNVG"` | `camo` → `camo_bridge` → `camo_mount` |

<a id="masks-and-gas-masks"></a>
## Masks and Gas Masks

| Item | Base class | Declare parent | requiredAddons | Texture selections |
|---|---|---|---|---|
| [Arcteryx Balaclava](Arcteryx-Balaclava) | `FOG_Arcteryx_Balaclava_ColorBase` | `Clothing` | `"FOG_MOD_Mask_ArcteryxBalaclava"` | `camo` |
| [AVON M53A1 Gasmask](AVON-M53A1-Gasmask) | `FOG_AVONM53_Gasmask_Base` | `GasMask` | `"FOG_MOD_Masks_AVONM53"` | `camo_glass` → `camo_mask` |
| [Dripclava](Dripclava) | `FOG_Dripclava_ColorBase` | `Clothing` | `"FOG_Masks_Dripclava"` | `camo` |
| [Ghost's New Mask](Ghosts-New-Mask) | `FOG_Ghost_Mask_New_ColorBase` | `Clothing` | `"FOG_Ghost_Mask_New_Stuff"` | `camo_balaclava` → `camo_head` → `camo_skull` |
| [Half Mask](Half-Mask) | `FOG_HalfMask_ColorBase` | `Clothing` | `"FOG_Masks_HalfMask"` | `camo` |
| [Handlebar Beard](Handlebar-Beard) | `FOG_Beard_Handlebar_ColorBase` | `Clothing` | `"FOG_Beards_Handlebar"` | `camo` |
| [M50 Gasmask](M50-Gasmask) | `FOG_M50_Gasmask_Base` | `GasMask` | `"FOG_Masks_M50Gasmask"` | `camo` |
| [MSA Millenium Gasmask](MSA-Millenium-Gasmask) *(v1.14)* | `FOG_MSAMillenium_Gasmask_Base` | `GasMask` | `"FOG_Masks_MSAMillenium"` | `camo` → `glass` |
| [Mustache](Mustache) | `FOG_Mustache_ColorBase` | `Clothing` | `"FOG_Mustache_Stuff"` | `camo` |
| [OpsCore SOTR](OpsCore-SOTR) | `FOG_OpsCore_SOTR_Base` | `GasMask` | `"FOG_Masks_OpscoreSOTR"` | `camo` |

<a id="eyewear"></a>
## Eyewear

| Item | Base class | Declare parent | requiredAddons | Texture selections |
|---|---|---|---|---|
| [ESS Tactical Eye Protection](ESS-Tactical-Eye-Protection) | `FOG_Glasses_ESS_ColorBase` | `Clothing` | `"FOG_MOD_Glasses_ESS"` | `camo_frame` |
| [Pit Vipers](Pit-Vipers) | `FOG_Glasses_PitViper_ColorBase` | `Clothing` | `"FOG_MOD_Glasses_PitViper"` | `frame` → `lens_left` → `lens_right` → `plastic` |

<a id="gloves"></a>
## Gloves

| Item | Base class | Declare parent | requiredAddons | Texture selections |
|---|---|---|---|---|
| [Ferro Concepts Gloves](Ferro-Concepts-Gloves) | `FOG_FerroGloves_ColorBase` | `Clothing` | `"FOG_MOD_Hands_FerroGloves"` | `camo` → `personality` |
| [Mechanix Gloves](Mechanix-Gloves) | `FOG_MechanixGloves_ColorBase` | `Clothing` | `"FOG_Gear_Hands_MechanixGloves"` | `camo` → `personality` |
| [PIG (FDT) Delta Gloves](PIG-FDT-Delta-Gloves) | `FOG_PIGFDT_Gloves_ColorBase` | `Clothing` | `"FOG_Gear_Hands_PIGFDT_Gloves"` | `camo` → `personality` |
| [Tactical Fingerless Gloves](Tactical-Fingerless-Gloves) | `FOG_Tactical_Fingerless_Gloves_ColorBase` | `Clothing` | `"FOG_Tactical_Fingerless_Gloves_stuff"` | `camo` → `personality` |
| [The Gun Glove](The-Gun-Glove) | `FOG_GunGloves_ColorBase` | `Clothing` | `"FOG_Gear_Hands_GunGloves"` | `camo` → `personality` |
| [Winterized Combat Gloves](Winterized-Combat-Gloves) | `FOG_WinterGloves_Base` | `Clothing` | `"FOG_Gear_Hands_WinterGloves"` | `camo` → `personality` |

<a id="footwear"></a>
## Footwear

| Item | Base class | Declare parent | requiredAddons | Texture selections |
|---|---|---|---|---|
| [Altama Maritime Boots](Altama-Maritime-Boots) | `FOG_Maritime_Shoes_ColorBase` | `Clothing` | `"FOG_MOD_Maritime_Shoes"` | `camo` |
| [Climbing Boots](Climbing-Boots) | `FOG_ClimbingBoots_ColorBase` | `Clothing` | `"FOG_MOD_Shoes_ClimbingBoots"` | `camo` |
| [DEFCON Vans](DEFCON-Vans) | `FOG_DEFCONVans_Shoes_ColorBase` | `Clothing` | `"FOG_MOD_DEFCON_Shoes"` | `camo` |
| [Lerch Boots](Lerch-Boots) | `FOG_Lerch_Boots_ColorBase` | `Clothing` | `"FOG_MOD_Shoes_Lerch"` | `camo` |
| [Lowa Zypher Combat Boots](Lowa-Zypher-Combat-Boots) | `FOG_Zypher_Boots_Base` | `Clothing` | `"FOG_MOD_Boots_Zypher"` | `camo_boots` → `camo_sock` |
| [Operator Combat Boots](Operator-Combat-Boots) | `FOG_Operator_Boots_ColorBase` | `Clothing` | `"FOG_Operator_Boots_shit"` | `camo` |
| [Salomon Quest 4D Boots](Salomon-Quest-4D-Boots) | `FOG_Combat_HikingBoots_Base` | `Clothing` | `"FOG_Combat_HikingBoots_shit"` | `camo` |
| [Salomon XA Forces](Salomon-XA-Forces) | `FOG_XAForces_Shoes_ColorBase` | `Clothing` | `"FOG_Gear_Shoes_XAForces"` | `camo` |

<a id="vests-and-plate-carriers"></a>
## Vests and Plate Carriers

| Item | Base class | Declare parent | requiredAddons | Texture selections |
|---|---|---|---|---|
| [511 TacTec Plate Carrier](511-TacTec-Plate-Carrier) | `FOG_Vest_TacTec_Base` | `Clothing` | `"FOG_Vest_TacTec_stuff"` | `camo` |
| [Aviation Life Support Equipment](Aviation-Life-Support-Equipment) | `FOG_Vest_ALSE_ColorBase` | `Clothing` | `"FOG_Vest_Unarmored_ALSE"` | `camo` → `camo_radio` |
| [Cage Plate Carrier CPC](Cage-Plate-Carrier-CPC) | `FOG_Vest_CPC_Base` | `Clothing` | `"FOG_MOD_Vests_CPC"` | `camo` → `camo_radio` |
| [CQC Osprey MK4A](CQC-Osprey-MK4A) | `FOG_Vest_Osprey_ColorBase` | `Clothing` | `"FOG_Vest_Osprey_stuff"` | `camo_radiopouch` → `camo_vest` |
| [Crye AVS Plate Carrier](Crye-AVS-Plate-Carrier) | `FOG_Vest_AVS_Base` | `Clothing` | `"FOG_Vest_AVS_stuff"` | `camo_vest` → `camo_radiopouch` |
| [Crye JPC 2.0](Crye-JPC-2.0) | `FOG_Vest_JPC2_ColorBase` | `Clothing` | `"FOG_MOD_Vest_JPC2"` | `camo` → `camo_comms` |
| [Crye Precision LV-119](Crye-Precision-LV-119) | `FOG_Vest_LV119_ColorBase` | `Clothing` | `"FOG_Gear_Vest_LV119"` | `camo` |
| [Crye Precision LV-MBAV](Crye-Precision-LV-MBAV) | `FOG_Vest_LVMBAV_ColorBase` | `Clothing` | `"FOG_Gear_Vest_LVMBAV"` | `camo` |
| [Crye SPC](Crye-SPC) | `FOG_Vest_SPC_ColorBase` | `Clothing` | `"FOG_Vest_SPC"` | `camo_vest` → `camo_radiopouch` |
| [Dynamic Principles Plate Carrier](Dynamic-Principles-Plate-Carrier) | `FOG_Vest_DPC_ColorBase` | `Clothing` | `"FOG_Gear_Vest_DPC"` | `camo` |
| [FCPC V5](FCPC-V5) | `FOG_Vest_FCPC_ColorBase` | `Clothing` | `"FOG_Vest_FCPC_stuff"` | `camo` → `camo_radiopocket` |
| [First Spear Siege-R](First-Spear-Siege-R) *(v1.14)* | `FOG_Vest_FirstSpear_ColorBase` | `Clothing` | `"FOG_Vest_FirstSpear"` | `camo_vest` → `camo_parts` → `camo_radio` |
| [Haley Strategic D3CRX](Haley-Strategic-D3CRX) | `FOG_Vest_D3CRX_ColorBase` | `Clothing` | `"FOG_Gear_Vest_D3CRX"` | `camo` |
| [IOTV Gen4 Body Armor](IOTV-Gen4-Body-Armor) | `FOG_Vest_Gen4_ColorBase` | `Clothing` | `"FOG_Vest_Gen4_stuff"` | `camo` → `camo_radio` |
| [JPC Plate Carrier](JPC-Plate-Carrier) | `FOG_Vest_JPC_Base` | `Clothing` | `"FOG_Vest_JPC_stuff"` | `camo_base` → `camo_cum` → `camo_radio` |
| [LBT 6094 Plate Carrier](LBT-6094-Plate-Carrier) | `FOG_Vest_LBT6094_Base` | `Clothing` | `"FOG_MOD_Vest_LBT6094"` | `camo_vest` → `camo_radio` |
| [MMAC Plate Carrier](MMAC-Plate-Carrier) | `FOG_Vest_MMAC_Base` | `Clothing` | `"FOG_Vest_MMAC_stuff"` | `camo_vest` → `camo_radio` |
| [PACA Soft Armor](PACA-Soft-Armor) | `FOG_Vest_PACA_ColorBase` | `Clothing` | `"FOG_Gear_Vest_PACA"` | `camo` |
| [S&S Plateframe Carrier](S-and-S-Plateframe-Carrier) | `FOG_Vest_Plateframe_ColorBase` | `Clothing` | `"FOG_MOD_Vest_Plateframe"` | `camo` → `camo_comms` |
| [Spiritus Systems MK4](Spiritus-Systems-MK4) | `FOG_Vest_SSMK4_ColorBase` | `Clothing` | `"FOG_Gear_Vest_SSMK4"` | `camo_base` → `camo_radiopouch` |
| [Thor Integrated Carrier](Thor-Integrated-Carrier) | `FOG_Vest_Thor_ColorBase` | `Clothing` | `"FOG_Vest_Thor"` | `camo` → `camo_radiopouch` |
| [Wartech LBSTV110 Plate Carrier](Wartech-LBSTV110-Plate-Carrier) | `FOG_TV110T_ColorBase` | `Clothing` | `"FOG_TV110T_Stuff"` | `camo` → `camo_radiopouch` |

<a id="vest-pouches-and-panels"></a>
## Vest Pouches and Panels

| Item | Base class | Declare parent | requiredAddons | Texture selections |
|---|---|---|---|---|
| [Admin Pouch](Admin-Pouch) | `FOG_Pouch_Admin_Small_Base` | `Inventory_Base` | `"FOG_MOD_Vests_Accessories"` | `camo` |
| [AVS Bag Panel](AVS-Bag-Panel) | `FOG_JPC_Panel_Flag_Base` | `Container_Base` | `"FOG_MOD_Vests_Accessories"` | `camo` → `flag` |
| [AVS Mag Pouches](AVS-Mag-Pouches) | `FOG_Pouch_Mag_AVS_Base` | `Container_Base` | `"FOG_MOD_Vests_Accessories"` | `camo` |
| [AVS Mag Pouches (Folded)](AVS-Mag-Pouches-Folded) | `FOG_Pouch_Mag_AVS_Fold_Base` | `FOG_Pouch_Mag_AVS_Base` | `"FOG_MOD_Vests_Accessories"` | `camo` |
| [BlueForce Mag Pouches](BlueForce-Mag-Pouches) | `FOG_Pouch_Mag_BlueFor_Base` | `Container_Base` | `"FOG_MOD_Vests_Accessories"` | `camo` |
| [Crye ZIPON 1.0 Panel](Crye-ZIPON-1.0-Panel) | `FOG_Panel_CryeZipon_Base` | `Container_Base` | `"FOG_MOD_Vests_Accessories"` | `camo` |
| [DOPE Mag Pouches](DOPE-Mag-Pouches) | `FOG_Pouch_Mag_Dope_Base` | `Container_Base` | `"FOG_MOD_Vests_Accessories"` | `camo_dope` → `camo_panelzip` |
| [Double Grenade Pouch](Double-Grenade-Pouch) | `FOG_Pouch_Grenade_Base` | `Inventory_Base` | `"FOG_MOD_Vests_Accessories"` | `camo` |
| [DoubleWide Pouch](DoubleWide-Pouch) | `FOG_Pouch_Mag_DW_Base` | `Container_Base` | `"FOG_MOD_Vests_Accessories"` | `camo` |
| [Fanny Pack](Fanny-Pack) | `FOG_Pouch_FannyPack_Base` | `Container_Base` | `"FOG_MOD_Vests_Accessories"` | `camo` |
| [FC KTAR Mag Pouches](FC-KTAR-Mag-Pouches) | `FOG_Pouch_Mag_KTAR_Base` | `Container_Base` | `"FOG_MOD_Vests_Accessories"` | `camo` |
| [FC TEAR Mag Pouches](FC-TEAR-Mag-Pouches) | `FOG_Pouch_Mag_TEAR_Base` | `Container_Base` | `"FOG_MOD_Vests_Accessories"` | `camo` |
| [Ferro Concepts Adapt Panel](Ferro-Concepts-Adapt-Panel) | `FOG_FC_Panel_Flag_Base` | `Container_Base` | `"FOG_MOD_Vests_Accessories"` | `camo` |
| [Ferro Concepts Admin Pouch](Ferro-Concepts-Admin-Pouch) | `FOG_PouchAdmin_Chest_Base` | `Inventory_Base` | `"FOG_MOD_Vests_Accessories"` | `camo` |
| [Ferro Concepts Banger Panel](Ferro-Concepts-Banger-Panel) | `FOG_Panel_FerroBanger_Base` | `Container_Base` | `"FOG_MOD_Vests_Accessories"` | `camo` |
| [Ferro Concepts Dangler](Ferro-Concepts-Dangler) | `FOG_Pouch_FerroDangler_Base` | `Container_Base` | `"FOG_MOD_Vests_Accessories"` | `camo` |
| [Ferro Concepts Trauma Roll](Ferro-Concepts-Trauma-Roll) | `FOG_Pouch_TraumaRoll_Base` | `Inventory_Base` | `"FOG_MOD_Vests_Accessories"` | `camo` |
| [Flag Roll](Flag-Roll) | `FOG_FlagRoll_Base` | `Inventory_Base` | `"FOG_MOD_Vests_Accessories"` | `camo_flag` → `camo_straps` |
| [FMA ShockProof Phone Case](FMA-ShockProof-Phone-Case) | `FOG_Vest_PhoneCase1_Base` | `Inventory_Base` | `"FOG_MOD_Vests_Accessories"` | `camo_mount` → `camo_phone` |
| [GMR Mini Map Panel](GMR-Mini-Map-Panel) | `FOG_Panel_GMR_MiniMap_Base` | `Container_Base` | `"FOG_MOD_Vests_Accessories"` | `camo` |
| [IFAK Pouch](IFAK-Pouch) | `FOG_Pouch_IFAK_Base` | `Inventory_Base` | `"FOG_MOD_Vests_Accessories"` | `camo` |
| [Kangaroo Mag Pouches](Kangaroo-Mag-Pouches) | `FOG_Pouch_Mag_Kangaroo_Base` | `Container_Base` | `"FOG_MOD_Vests_Accessories"` | `camo` |
| [LV119 Placard](LV119-Placard) | `FOG_Pouch_Mag_LV119_Base` | `Container_Base` | `"FOG_MOD_Vests_Accessories"` | `camo` |
| [Medium Map Pack](Medium-Map-Pack) | `FOG_Panel_MapPackMed_ColorBase` | `Inventory_Base` | `"FOG_MOD_Panel_MapPackMed"` | `camo` |
| [Micro Flight Chassis](Micro-Flight-Chassis) | `FOG_Pouch_Mag_SSMK4_Base` | `Container_Base` | `"FOG_MOD_Vests_Accessories"` | `camo` |
| [Paraclete Placard](Paraclete-Placard) | `FOG_Placard_Paraclete_Base` | `Container_Base` | `"FOG_MOD_Vests_Accessories"` | `camo` |
| [S&S NavBoard FlipMod](S-and-S-NavBoard-FlipMod) | `FOG_NavBoard_Base` | `Inventory_Base` | `"FOG_MOD_Vests_Accessories"` | `camo` |
| [Shaw Dangler](Shaw-Dangler) | `FOG_Pouch_Belly_Base` | `Container_Base` | `"FOG_MOD_Vests_Accessories"` | `camo` |
| [Spiritus Admin Pouch](Spiritus-Admin-Pouch) | `FOG_Pouch_Admin_Spiritus_Base` | `Inventory_Base` | `"FOG_MOD_Vests_Accessories"` | `camo` |
| [Spiritus Systems CCS Placard](Spiritus-Systems-CCS-Placard) | `FOG_Pouch_Mag_SSCCS_Base` | `Container_Base` | `"FOG_MOD_Vests_Accessories"` | `camo` |
| [Spiritus Systems Dangler](Spiritus-Systems-Dangler) | `FOG_Pouch_Belly_Spiritus_Base` | `Container_Base` | `"FOG_MOD_Vests_Accessories"` | `camo` |
| [Spiritus Systems JSTA Pouch](Spiritus-Systems-JSTA-Pouch) | `FOG_Pouch_JSTA_Base` | `Inventory_Base` | `"FOG_MOD_Vests_Accessories"` | `camo` |
| [Spiritus Systems Lunchbox Dangler](Spiritus-Systems-Lunchbox-Dangler) | `FOG_Pouch_Belly_Lunchbox_Base` | `Container_Base` | `"FOG_MOD_Vests_Accessories"` | `camo` |
| [Spiritus Systems Mutant Pouch](Spiritus-Systems-Mutant-Pouch) | `FOG_Pouch_Mutant_Base` | `Inventory_Base` | `"FOG_MOD_Vests_Accessories"` | `camo` |
| [Spiritus Systems Panel Assembly](Spiritus-Systems-Panel-Assembly) | `FOG_Panel_Spiritus_Base` | `Inventory_Base` | `"FOG_MOD_Panel_Spiritus"` | `camo` |
| [Spiritus Tall Admin Pouch](Spiritus-Tall-Admin-Pouch) | `FOG_Pouch_Tall_Spiritus_Base` | `Inventory_Base` | `"FOG_MOD_Vests_Accessories"` | `camo` |
| [TV110 Admin Pouches](TV110-Admin-Pouches) | `FOG_TV110T_AdminPouchBase` | `Container_Base` | `"FOG_TV110T_Stuff"` | `camo` |
| [TV110 Fast Mag Pouch](TV110-Fast-Mag-Pouch) | `FOG_TV110T_FastMagBase` | `Container_Base` | `"FOG_TV110T_Stuff"` | `camo` |
| [TV110 Magazine Pouches](TV110-Magazine-Pouches) | `FOG_TV110T_MagPouchesBase` | `Container_Base` | `"FOG_TV110T_Stuff"` | `camo` |
| [TV110 Medical Pouch](TV110-Medical-Pouch) | `FOG_TV110T_MedkitBase` | `Container_Base` | `"FOG_TV110T_Stuff"` | `camo` |
| [TV110 Single Grenade Pouch](TV110-Single-Grenade-Pouch) | `FOG_TV110T_GrenadePouchBase` | `Container_Base` | `"FOG_TV110T_Stuff"` | `camo` |
| [TV110 Utility Pouch](TV110-Utility-Pouch) | `FOG_TV110T_UtilityPouchBase` | `Container_Base` | `"FOG_TV110T_Stuff"` | `camo` |

<a id="belts"></a>
## Belts

| Item | Base class | Declare parent | requiredAddons | Texture selections |
|---|---|---|---|---|
| [FC BISON Belt](FC-BISON-Belt) | `FOG_BISON_Belt_ColorBase` | `Clothing` | `"FOG_BISON_Belt"` | `camo` |
| [MRB Belt](MRB-Belt) | `FOG_MRB_Belt_ColorBase` | `Clothing` | `"FOG_MRB_Belt"` | `camo_belt` |
| [Ronin Tactics GFB](Ronin-Tactics-GFB) | `FOG_Belt_RTGFB_Base` | `Clothing` | `"FOG_Ronin_Belt_Shit"` | `camo` → `camo_lanyard` |
| [Tactical FannyPack](Tactical-FannyPack) | `FOG_Belt_TacticalFanny_Base` | `Clothing` | `"FOG_Belts_TacticalFanny"` | `camo` |

<a id="belt-pouches-and-holsters"></a>
## Belt Pouches and Holsters

| Item | Base class | Declare parent | requiredAddons | Texture selections |
|---|---|---|---|---|
| [Esstac Mag Pouch](Esstac-Mag-Pouch) | `FOG_Pouch_Esstac_Base` | `Inventory_Base` | `"FOG_MRB_Belt"` | `camo_pouch` |
| [LBT Blowout Medkit](LBT-Blowout-Medkit) | `FOG_Pouch_LBT_Base` | `Inventory_Base` | `"FOG_Ronin_Belt_Shit"` | `camo` |
| [MRB Dump Pouch](MRB-Dump-Pouch) | `FOG_Pouch_Dump_Base` | `Inventory_Base` | `"FOG_MRB_Belt"` | `camo` |
| [Ronin Tactics Holster](Ronin-Tactics-Holster) | `FOG_RTGFB_HolsterBase` | `PlateCarrierHolster` | `"FOG_Ronin_Belt_Shit"` | `camo` |
| [SAS Holster](SAS-Holster) | `FOG_SAS_HolsterBase` | `PlateCarrierHolster` | `"FOG_MRB_Belt"` | `camo_holster` → `camo_paddle` |
| [Single Mag Pouch](Single-Mag-Pouch) | `FOG_Pouch_SingleMag_Base` | `Inventory_Base` | `"FOG_MRB_Belt"` | `camo_pouch` |

<a id="backpacks"></a>
## Backpacks

| Item | Base class | Declare parent | requiredAddons | Texture selections |
|---|---|---|---|---|
| [6SH118 Raid Backpack](6SH118-Raid-Backpack) | `FOG_Bag_6ShTBag_ColorBase` | `Clothing` | `"FOG_Bag_6SHTBag"` | `camoflage` |
| [Arcteryx LEAF Rucksack](Arcteryx-LEAF-Rucksack) | `FOG_Bag_ArcteryxLEAF_ColorBase` | `Clothing` | `"FOG_Characters_Backpacks_ArcteryxLEAF"` | `camo` |
| [Bergen Rucksack](Bergen-Rucksack) | `FOG_Bergen_Rucksack_ColorBase` | `Clothing` | `"FOG_Characters_Backpacks_Bergen"` | `camo` |
| [Camelbak Trizip Bag](Camelbak-Trizip-Bag) | `FOG_Bag_Trizip_ColorBase` | `Clothing` | `"FOG_Bag_Trizip"` | `camoflage` |
| [F4 Terminator Backpack](F4-Terminator-Backpack) | `FOG_Bag_F4Terminator_ColorBase` | `Clothing` | `"FOG_Bag_F4Terminator_shit"` | `camoflage` |
| [Hazard 4 Drawbridge Bag](Hazard-4-Drawbridge-Bag) | `FOG_Bag_DrawBridge_ColorBase` | `Clothing` | `"FOG_Bag_DrawBridge"` | `camoflage` |
| [LBT1475A 3 Day Pack](LBT1475A-3-Day-Pack) | `FOG_Bag_LBT1475A_ColorBase` | `Clothing` | `"FOG_Characters_Backpacks_LBT1475A"` | `camo` |
| [Mystery Ranch ASAP](Mystery-Ranch-ASAP) | `FOG_Bag_MRASAP_ColorBase` | `Clothing` | `"FOG_Bag_MRASAP"` | `camo` |
| [Mystery Ranch BlackJack](Mystery-Ranch-BlackJack) | `FOG_Bag_BlackJack_ColorBase` | `Clothing` | `"FOG_Bag_BlackJack"` | `camo` |
| [Mystery Ranch Commo Bag](Mystery-Ranch-Commo-Bag) | `FOG_Bag_CommsBag_Base` | `Clothing` | `"FOG_Bag_MRCommsBag"` | `camo` |
| [Mystery Ranch Commo Bag (Field Transceiver)](Mystery-Ranch-Commo-Bag-Field-Transceiver) | `FOG_Bag_CommsBag_Transmitter_Base` | `Transmitter_Base` | `"FOG_Bag_MRCommsBag"` | `camo` |
| [Mystery Ranch SATL](Mystery-Ranch-SATL) | `FOG_Bag_SATL_ColorBase` | `Clothing` | `"FOG_Bag_SATL"` | `camo` |
| [SSO Attack 2 Raid Bag](SSO-Attack-2-Raid-Bag) | `FOG_Bag_SSOBag_ColorBase` | `Clothing` | `"FOG_Bag_SSOBag"` | `camoflage` |

<a id="ghillies-and-hoods"></a>
## Ghillies and Hoods

| Item | Base class | Declare parent | requiredAddons | Texture selections |
|---|---|---|---|---|
| [Hooded Cloak](Hooded-Cloak) | `FOG_Hooded_Cloak_Base` | `Clothing` | `"FOG_Hooded_Cloak_Stuff"` | `camo` |
| [Improvised Ghillie](Improvised-Ghillie) | `FOG_GhillieSuit_ColorBase` | `Clothing` | `"FOG_MOD_GhillieSuit"` | `camo` |
| [Sniper Hood](Sniper-Hood) | `FOG_SniperHood_Base` | `Clothing` | `"FOG_MOD_SniperHood"` | `camo` |
| [Viper Hood](Viper-Hood) *(v1.14)* | `FOG_ViperHood_Base` | `Clothing` | `"FOG_MOD_ViperHood"` | `camo_leaf` → `camo_shroud` |

<a id="morale-patches"></a>
## Morale Patches

| Item | Base class | Declare parent | requiredAddons | Texture selections |
|---|---|---|---|---|
| [Circle Patch](Circle-Patch) *(v1.14)* | `FOG_Circle_Patch_Base` | `Inventory_Base` | `"FOG_Data_Patches"` | `camo` |
| [Large Patch](Large-Patch) | `FOG_Big_Patch_Base` | `Inventory_Base` | `"FOG_Data_Patches"` | `camo` |
| [Small Patch](Small-Patch) | `FOG_Small_Patch_Base` | `Inventory_Base` | `"FOG_Data_Patches"` | `camo` |
| [Square Patch](Square-Patch) *(v1.14)* | `FOG_Square_Patch_Base` | `Inventory_Base` | `"FOG_Data_Patches"` | `camo` |

<a id="melee-weapons-and-tools"></a>
## Melee Weapons and Tools

| Item | Base class | Declare parent | requiredAddons | Texture selections |
|---|---|---|---|---|
| [BoltCutters](BoltCutters) | `FOG_BoltCutters_Base` | `Lockpick` | `"FOG_MOD_BoltCutters"` | `camo` |
| [DownRange Tomahawk](DownRange-Tomahawk) | `FOG_DR_Tomahawk_Base` | `Hatchet` | `"FOG_Weapons_Tomahawk"` | `camo` |
| [Gerber Strongarm Knife](Gerber-Strongarm-Knife) | `FOG_Strongarm_Knife_Base` | `HuntingKnife` | `"FOG_MOD_Knife_Strongarm"` | `camo` |
| [SOCOM Slammer](SOCOM-Slammer) | `FOG_SOCOM_Slammer_Base` | `SledgeHammer` | `"FOG_Slammer_Stuff"` | `camo` |

<a id="miscellaneous"></a>
## Miscellaneous

| Item | Base class | Declare parent | requiredAddons | Texture selections |
|---|---|---|---|---|
| [Rifle Sling](Rifle-Sling) | `FOG_Riflesling_Base` | `Clothing` | `"FOG_MOD_Riflesling"` | `camo` |
| [ZynCan 6MG](ZynCan-6MG) | `FOG_ZynCan_Base` | `Inventory_Base` | `"FOG_MOD_ZynCan"` | `camo` |

---
[← Modding FOG](Modding-FOG) · [Home](Home)

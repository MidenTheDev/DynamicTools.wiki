# Overview:
Dynamic Tools allows you to create your own custom materials incredibly easily that players can turn into whatever parts you choose. This is all done via the materials.yml file in the DynamicTools plugin folder. Making custom materials requires no artwork of your own, as just by adding a few hex color codes for your material, the textures will be generated for you.

DynamicTools comes with materials matching vanilla's: `wood`, `stone`, `copper`, `iron`, `gold`, `diamond`, `netherite` and `iron_chain` (chainmail armor). You can change these, remove them, or add as many of your own as you like.

# Creating a blank material:
Each material is a section in materials.yml. Its key is the material's ID, used in commands and stored on parts and tools, so don't change it once players have tools made with it. This is the smallest useful material:

```yaml
ruby:
  display-name: "<#e01b24>Ruby</#e01b24>"
  colors:
    light: "#ff7b7b"
    medium: "#e01b24"
    dark: "#5c0a0f"
  materials:
    - "my_items:ruby"
  stats:
    durability: 500
    attackDamage: 3.5
    attackSpeed: 0.8
    digSpeed: 4.5
    miningLevel: 3
```

Then:
1. Run `/dt reload` to load it.
2. Run `/dt generateTextures`, then `/iazip` (ItemsAdder) or `/ce reload all` (CraftEngine), to generate its textures and add them to the resource pack.

# Every option

| Option | What it does |
|---|---|
| `display-name` | The material's name in part and tool names. [MiniMessage](https://docs.advntr.dev/minimessage/format.html) formatting is supported. |
| `materials` | The items the Part Crafter turns into parts of this material. See [Input items](#input-items). |
| `colors` | (optional) `light`, `medium` and `dark` hex colors the part and tool textures are recolored with. See [Colors](#colors). |
| `stats` | The material's stats. See [Stats](#stats). |
| `multipliers` | (optional) Multipliers for the stats. See [Stats](#stats). |
| `part-whitelist` / `part-blacklist` | (optional) Which parts this material can make. See [Parts](#parts). |
| `material-cost-ratio` | (optional) Multiplies how many of this material the Part Crafter uses for each part. See [Parts](#parts). Defaults to `1`. |
| `modifiers` | (optional) The modifiers tools made with this material get, as `modifier id: level`. See [Modifiers](#modifiers). |
| `custom-attributes` | (optional) This material's values for the stats in custom-attributes.yml. See [[Custom Attributes\|Custom-Attributes-(custom‐attributes.yml)]]. |
| `custom-data` | (optional) Data added to parts and tools made with this material, for other plugins to read. See [Custom data](#custom-data). |

## Input items
`materials` is a list of the items that can be crafted into parts of this material. Each entry is one of:

| Entry | Example | Matches |
|---|---|---|
| An item tag | `"#minecraft:planks"` | every item in the tag |
| A vanilla item | `"minecraft:iron_ingot"` | that item |
| A custom item | `"my_items:ruby"` | that ItemsAdder or CraftEngine item, by its namespaced ID |

Custom items only match their own ID. A custom item built on a vanilla item doesn't match that vanilla item's tags. If an item is an input for more than one material, the material listed first in materials.yml is used.

The same items repair tools in an anvil: a tool is repaired with its head's material.

## Colors
DynamicTools generates every part and tool texture by recoloring its base textures with the material's three colors: the darkest pixels become `dark`, the middle tones `medium` and the highlights `light`. Pick a mid-tone for your material, then a lighter and a much darker shade of it.

Colors are hex codes like `"#a1b2c3"`, in quotes. A material without `colors` uses the uncolored base textures, and a material with a missing or invalid color logs a warning. After changing colors, run `/dt generateTextures` and then `/iazip` or `/ce reload all`.

## Stats

| Stat | Default | Used for |
|---|---|---|
| `durability` | `100` | Tool durability. |
| `attackDamage` | `1` | Attack damage. |
| `attackSpeed` | `0.8` | Attack speed. |
| `digSpeed` | `2` | Mining speed. |
| `miningLevel` | `0` | Which blocks the tool can mine: `1` wood, `2` stone, `3` iron, `4` diamond. Only the head's material counts. |
| `armor` | `0` | Armor points. |
| `armorToughness` | `0` | Armor toughness. |
| `armorDurability` | `15` | Armor durability, separate from tool durability. Vanilla's values are leather 5, gold 7, copper 11, iron and chainmail 15, diamond 33, netherite 37. |

`multipliers` has `durability`, `attackDamage`, `attackSpeed`, `digSpeed`, `armor` and `armorToughness`, all defaulting to `1.0`. Armor also uses the `durability` multiplier.

### How a tool's stats are worked out
A tool is made of three parts: its head (counts fully), handle and binding (count for half each). For armor, the frame counts fully and the core and binding count for half. Each stat is:

> **(head's stat + ½ handle's stat + ½ binding's stat) × average of the three parts' multipliers × the tool type's multiplier**

The tool type's multiplier is what makes a sword hit harder than a shovel made of the same materials. Tool durability, mining speed and armor toughness don't have one. Modifiers are applied after this. `/dt inspect` shows exactly how each of a tool's stats was worked out.

The mining level decides which vanilla item a tool is built on (wooden, stone, iron or diamond), which decides the blocks it can mine. For armor, the frame's mining level picks the base armor (leather, chainmail, iron or diamond). This only changes which blocks are mined and the armor's base item. The stats always come from the materials.

## Parts
By default a material can make every part. Limit it with **one** of these:
- `part-whitelist`: only these parts
- `part-blacklist`: every part except these

The default wood and stone materials use a blacklist so they can't make armor, and `iron_chain` uses a whitelist so it only makes armor.

| Part | Used in | Standard cost |
|---|---|---|
| `PICKAXE_HEAD` | pickaxe | 3 |
| `AXE_HEAD` | axe | 3 |
| `SHOVEL_HEAD` | shovel | 1 |
| `HOE_HEAD` | hoe | 2 |
| `SWORD_BLADE` | sword | 2 |
| `SPEAR_HEAD` | spear | 1 |
| `MACE_CORE` | mace | 1 |
| `HANDLE` | every tool and weapon | 1 |
| `BINDING` | every tool and weapon | 1 |
| `HELMET_FRAME` | helmet | 3 |
| `CHESTPLATE_FRAME` | chestplate | 6 |
| `LEGGINGS_FRAME` | leggings | 5 |
| `BOOTS_FRAME` | boots | 2 |
| `ARMOR_CORE` | every armor piece | 1 |
| `ARMOR_BINDING` | every armor piece | 1 |

The standard cost is how many input items the Part Crafter uses for the part. Tool heads match the number of items in the vanilla recipe. `material-cost-ratio` multiplies it, rounded down, with a minimum of 1. For example, the default netherite material has `material-cost-ratio: 0.5`, so a netherite chestplate frame costs 3 netherite ingots instead of 6.

## Modifiers
```yaml
  modifiers:
    reinforced: 1
    frigid: 2
```
Tools made with this material get these modifiers at these levels. Each modifier only goes on the tool types it supports, so one material can list modifiers for different kinds of tools. For example, `frigid` only goes on weapons. See [[Modifiers]] for the list and how levels add up.

## Custom data
`custom-data` adds values to the persistent data container of parts and tools made with this material, unchanged, for other plugins to read. Use it to tag items with a property. Use [[custom attributes|Custom-Attributes-(custom‐attributes.yml)]] instead for numbers that should be combined from the parts like a stat.

```yaml
  custom-data:
    element:                              # any name
      namespaced-key: "myplugin:element"  # lowercase letters, numbers, _ - . and /. No namespace means dynamictools
      data-type: STRING                   # BYTE, SHORT, INTEGER, LONG, FLOAT, DOUBLE, BOOLEAN or STRING
      value: "fire"
```

If two of a tool's materials set the same key, the head's (or armor frame's) value is used, then the handle's (or armor core's).

# Updating existing tools
Tools keep the stats they were made with. After changing a material, hold a tool and run `/dt rebuild` to update it. It keeps its damage, enchantments, name, repair cost and the modifiers added to it by command.

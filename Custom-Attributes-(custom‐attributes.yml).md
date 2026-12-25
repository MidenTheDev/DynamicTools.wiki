# Overview
The Custom Attributes system allows server owners and other plugin developers to add custom data to created tools without needing to use the API. Attributes are stored in the item's PersistentDataContainer as a double for easy retrieval, and their final value is calculated like the other attributes (Dig Speed, Attack Damage, Attack Speed, etc).

# Custom Attributes vs Custom Data
You may notice there is also a custom-data option for your materials. The custom-data field represents a value inserted into the part item's Persistent Data Container that is passed directly onto the tool with zero editing or math. This is useful if you need to tag a part or tool as having a certain material or property without using the Modifiers system.

Use a custom attribute when the value should depend on all three parts, like a stat. Use [custom data](Custom-Materials-(materials.yml)#custom-data) when it's a fixed tag.

# Defining an attribute
Attributes are defined in `custom-attributes.yml`. Each key is the attribute's ID, which can only use lowercase letters, numbers, `_`, `-`, `.` and `/`:

```yaml
mana_regen:
  namespace: myplugin
  display-on-tools: true
  display-name: "+%final_value% Mana Regen"
  default-value: 0.0
  default-multiplier: 1.0
  valid-tool-types:
    - SWORD
    - HELMET
    - CHESTPLATE
    - LEGGINGS
    - BOOTS
```

| Option | Default | What it does |
|---|---|---|
| `namespace` | `dynamictools` | The namespace of the key the value is stored under. The example above is stored as `myplugin:mana_regen`. |
| `display-on-tools` | `false` | Shows the value in the tool's stats lore. |
| `display-name` | `%final_value% <id>` | The lore line. `%final_value%` is replaced with the value, and [MiniMessage](https://docs.advntr.dev/minimessage/format.html) formatting is supported. Without a color it matches the tool's other stats: dark green on tools and weapons, blue on armor. |
| `default-value` | `0` | The value for materials that don't set one. |
| `default-multiplier` | `1` | The multiplier for materials that don't set one. |
| `valid-tool-types` | every tool type | The tool types that get this attribute, e.g. `PICKAXE`, `SWORD` or `CHESTPLATE`. Other tools don't store or show it. |

# Giving materials a value
Materials set their values in materials.yml under `custom-attributes`, by attribute ID:

```yaml
netherite:
  custom-attributes:
    mana_regen:
      value: 1.5
      multiplier: 1.0
```

A tool's value is worked out like attack damage:

> **(head's value + ½ handle's value + ½ binding's value) × average of the three parts' multipliers**

Parts made of materials that don't set the attribute use its `default-value` and `default-multiplier`. A tool only gets the attribute if at least one of its materials sets it. The Tool Inspector (`/dt inspect`) lists a tool's custom attributes under its normal stats, and shows how each was worked out. Attributes with a value of zero aren't listed.

Run `/dt reload` after changing the file. Tools that already exist keep their old values until they're rebuilt with `/dt rebuild`.

# Reading attributes from another plugin
Without depending on DynamicTools, read the value from the item's persistent data container:

```java
NamespacedKey key = NamespacedKey.fromString("myplugin:mana_regen");
Double value = item.getPersistentDataContainer().get(key, PersistentDataType.DOUBLE); // null if the tool doesn't have it
```

With the DynamicTools API you can also get a player's total: the tool in their main hand, their armor, their equipped Relique relics, and any amount other plugins have added to the player. See [[API and Addons|API-and-Addons#custom-attributes]].

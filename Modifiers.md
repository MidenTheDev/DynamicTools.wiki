# Overview:
Modifiers are special effects tools get from their materials, like extra durability or slowing enemies on hit. They're shown in the tool's lore with their level, like enchantments.

Materials give modifiers in materials.yml:
```yaml
iron:
  modifiers:
    reinforced: 1
```

# How levels work
- **Different materials add up.** A tool with a Frigid I head and a Frigid II binding has Frigid III.
- **The same material counts once.** A tool with an iron head, handle and binding still only gets iron's modifiers once.
- **Each modifier only goes on certain tool types.** A material can list modifiers for every kind of tool, and each tool only gets the ones that apply to it. For example, Frigid only goes on weapons.
- **Some modifiers only count from certain parts.** Sharp and Light only work when their material is the head.
- **Admins can add modifiers by command.** `/dt addModifier <modifier> [level]` adds a modifier to the tool in your hand, on top of the ones from its materials. Add `true` after the level to put it on a tool type it doesn't normally support.

# Built-in modifiers
"Weapons" are axes, swords, maces and spears. "Tools" are pickaxes, axes, shovels and hoes. Axes count as both.

| Modifier | ID | Goes on | Effect |
|---|---|---|---|
| Reinforced | `reinforced` | everything | +25% durability per level. |
| Fireproof | `fireproof` | everything | The item can't burn in fire or lava when dropped, like netherite. The level doesn't matter. |
| Diamond Tipped | `diamond_tipped` | everything except armor | Raises the mining level by 1, up to diamond. Tools that are already at diamond or higher keep their level. Works from any part. |
| Haste | `haste` | tools | +0.8 mining speed per level. |
| Conduit | `conduit` | tools | Reduces the underwater mining penalty by 20% per level. Level 5 removes it, the same as Aqua Affinity. |
| Sharp | `sharp` | weapons, head only | +1 attack damage per level. |
| Light | `light` | weapons, head only | +10% attack speed per level. |
| Bouncy | `bouncy` | weapons | +0.5 attack knockback per level. |
| Frigid | `frigid` | weapons | Gives hit enemies Slowness. Higher levels last longer and are stronger (up to Slowness III). |
| Poisonous | `poisonous` | weapons | Poisons hit enemies. Higher levels last longer and are stronger (up to Poison III). |
| Withering | `withering` | weapons | Gives hit enemies Wither. Higher levels last longer and are stronger (up to Wither III). |
| Sus | `sus` | weapons | Gives hit enemies a random potion effect, including effects added by other plugins. Higher levels last longer and are stronger. |
| Lifesteal | `lifesteal` | weapons | Heals you for 8% of the damage you deal per level. |
| Beheading | `beheading` | weapons | Mobs you kill have a 10% chance per level to drop their head. See [[mob‐heads.yml]]. |
| Heavy | `heavy` | armor | Knockback resistance, with each level adding half as much as the one before. Heavy III gives 0.25 per piece, so a full set of four is needed for complete knockback resistance. |

The default materials give iron **Reinforced I** and netherite **Fireproof I**.

# Adding your own
Modifiers can be added with addons, small jars in the `plugins/DynamicTools/addons` folder. See [[API and Addons|API-and-Addons]].

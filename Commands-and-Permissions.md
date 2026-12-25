# Commands
Every command starts with `/dt`. Arguments in `<>` are required and arguments in `[]` are optional. Tab completion suggests tool types, part types, materials and modifiers.

| Command | Permission | What it does |
|---|---|---|
| `/dt inspect` | `dynamictools.commands.inspect` | Opens the Tool Inspector, which shows how a tool's stats and modifiers are worked out from its parts. |
| `/dt open <partCrafter\|partAssembler\|toolInspector> [player]` | `dynamictools.commands.open` | Opens a workstation GUI, for yourself or another player (needs `dynamictools.commands.open.others`). |
| `/dt give tool <toolType> <head> <handle> <binding> [player] [bypassChecks]` | `dynamictools.commands.give` | Gives a finished tool. The three materials are the IDs from materials.yml. `bypassChecks` set to `true` allows materials that normally can't make those parts. |
| `/dt give part <partType> <material> [player] [amount] [bypassChecks]` | `dynamictools.commands.give` | Gives parts. `bypassChecks` set to `true` allows a material that normally can't make that part. |
| `/dt give misc <item> [player] [amount]` | `dynamictools.commands.give` | Gives the Part Crafter or Part Assembler block. |
| `/dt addModifier <modifier> [level] [bypassToolTypes]` | `dynamictools.commands.addmodifier` | Adds a modifier to the tool in your hand, on top of the ones from its materials. Levels from the command add to the materials' levels. `bypassToolTypes` set to `true` allows modifiers the tool type doesn't normally support. |
| `/dt rebuild` | `dynamictools.commands.rebuild` | Rebuilds the tool in your hand with the current materials.yml, keeping its damage, enchantments, name, repair cost and the modifiers added by command. Use it after changing a material. |
| `/dt reload` | `dynamictools.commands.reload` | Reloads config.yml, materials.yml, custom-attributes.yml and mob-heads.yml. If a file has an error, nothing is changed and the error is logged. It doesn't regenerate textures, and changing the custom item plugin needs a restart. |
| `/dt generateTextures` | `dynamictools.commands.generatetextures` | Regenerates the textures and models for every material. Run `/iazip` or `/ce reload all` afterwards to rebuild the resource pack. |

Tool types: `PICKAXE`, `AXE`, `SHOVEL`, `HOE`, `SWORD`, `MACE`, `SPEAR`, `HELMET`, `CHESTPLATE`, `LEGGINGS`, `BOOTS`. For armor, the three materials are the frame, core and binding. Part types are listed on the [[materials page|Custom-Materials-(materials.yml)#parts]].

# Permissions

| Permission | Default |
|---|---|
| `dynamictools.commands.inspect` | everyone |
| `dynamictools.commands.open` | op |
| `dynamictools.commands.open.others` | op |
| `dynamictools.commands.give` | op |
| `dynamictools.commands.addmodifier` | op |
| `dynamictools.commands.rebuild` | op |
| `dynamictools.commands.reload` | op |
| `dynamictools.commands.generatetextures` | op |
| `dynamictools.commands.debug` | op |

Players don't need any permission to use the Part Crafter and Part Assembler blocks, or smithing tables and anvils when `share-`/`replace-` is turned on in [[config.yml]].

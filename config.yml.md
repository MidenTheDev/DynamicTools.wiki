# Overview:
The plugin's config is used to configure the plugin settings. If you want to add/edit the materials themselves, this is done in the [materials.yml](Custom-Materials-(materials.yml)) file.

After changing it, run `/dt reload`. Settings that add files to ItemsAdder or CraftEngine (like `custom-block`) need a restart, then `/iazip` or `/ce reload all`.

# General settings

| Setting | Default | What it does |
|---|---|---|
| `check-for-updates` | `true` | Checks Modrinth on startup and logs a message if a newer release is available. Only full releases are announced, not snapshots or release candidates. |
| `block-vanilla-tools` | `false` | Stops vanilla tools from being crafted, including netherite upgrades in the smithing table and maces. Repairing vanilla tools by combining them still works. |
| `block-vanilla-armor` | `false` | Stops vanilla armor from being crafted, including netherite upgrades. Repairing vanilla armor and armor trims still work. |
| `anvil-repair.durability-per-material` | `30` | How much of a tool's max durability each of its head's material restores in an anvil, in percent. Each material used costs a level, like vanilla repairs. |
| `preferred-custom-item-plugin` | `ItemsAdder` | `ItemsAdder` or `CraftEngine`. If the one you choose isn't installed, DynamicTools uses whichever one is. |
| `resource-pack.generate` | `true` | Generates part and tool textures from each material's colors and adds them to the custom item plugin's resource pack. If `false`, parts use the custom item plugin's models and tools look like vanilla tools. |
| `debug-mode` | `false` | Logs more detail about what the plugin is doing. Leave this off unless you're reporting a bug. |

# Repairing tools
- **Anvil:** put the tool in the first slot and its **head's** material (an armor piece's frame material) in the second. Each material restores `durability-per-material` percent of its max durability and costs one level, plus the tool's earlier repair cost, like vanilla. Any other material, including the vanilla item the tool is based on, doesn't work.
- **Combining:** two identical tools (same type, materials and added modifiers) can be combined in an anvil or the crafting grid, like vanilla tools.
- Tools can't be upgraded in a smithing table, but armor trims work.

# The workstations
DynamicTools has three GUIs. Each one has its own section, with the same `gui` settings:

| Setting | What it does |
|---|---|
| `title` | The GUI's title. [MiniMessage](https://docs.advntr.dev/minimessage/format.html) formatting is supported. |
| `fill-empty-slots` | Fills the unused slots with `fill-material`. |
| `fill-material` | The item in the unused slots. Either a vanilla item (e.g. `GRAY_STAINED_GLASS_PANE`) or the namespaced ID of an ItemsAdder or CraftEngine item (e.g. `my_items:fancy_pane`). |
| `pointer-material` | The item pointing from the inputs to the results. Accepts custom items like `fill-material`. |

## Part Crafter (`part-crafter`)
Players put a material in the input slot, and every part it can make shows up on the right with its cost. Clicking a part crafts it.

| Setting | Default | What it does |
|---|---|---|
| `share-smithing-table` | `false` | Right-clicking a smithing table asks the player whether to open the vanilla smithing table or the Part Crafter. |
| `replace-smithing-table` | `false` | Right-clicking a smithing table always opens the Part Crafter. Takes priority over `share-smithing-table`. |
| `custom-block` | `true` | Adds a Part Crafter block to ItemsAdder or CraftEngine. Right-clicking the placed block opens the Part Crafter. It's crafted from two sticks on top of four planks (a 2×3 shape). |

If all three are off, the Part Crafter can only be opened with `/dt open partCrafter`.

## Part Assembler (`assembler`)
Players put the three parts of a tool in its slots, and the finished tool shows up in the result slot.

| Setting | Default | What it does |
|---|---|---|
| `share-anvil` | `false` | Right-clicking an anvil asks the player whether to open the vanilla anvil or the Part Assembler. |
| `replace-anvil` | `false` | Right-clicking an anvil always opens the Part Assembler. Takes priority over `share-anvil`. Players then can't repair tools in an anvil. |
| `custom-block` | `true` | Adds a Part Assembler block to ItemsAdder or CraftEngine. It's crafted from two copper ingots on top of four planks (a 2×3 shape). |

If all three are off, the Part Assembler can only be opened with `/dt open partAssembler`.

## Tool Inspector (`tool-inspector`)
Opened with `/dt inspect`. Players put a tool in it to see each of its materials, where its modifiers come from, and how every stat is worked out from its parts. Parts can be put in too, to see what they're used for and their material's stats.

It has two extra settings: `stats-material` (default `BOOK`), the item showing the stat breakdown, and `modifiers-material` (default `ENCHANTED_BOOK`), the item showing the modifiers.

# Overview:
The mob-heads.yml file serves as the provider for the custom player heads used by the built-in Beheading modifier. For most users, you can leave this alone. However, if you want to change the appearance of some of the mob heads, you can do so within this file.

# How Beheading picks a head
Mobs killed with a Beheading weapon have a 10% chance per level to drop their head:
- Zombies, skeletons, wither skeletons, creepers, piglins, the ender dragon and players drop their **vanilla** head. They don't need an entry in this file.
- Every other mob drops a **player head** with the texture from this file.
- Mobs without a vanilla head or an entry here don't drop anything.

DynamicTools comes with a head for every vanilla mob that doesn't have one.

# Entries
Each entry is under `heads`, keyed by the mob's entity type as used in `/summon` (e.g. `cow`, `iron_golem`):

```yaml
heads:
  cow:
    texture: "..."
    name: "<white>Cow Head"
```

| Option | What it does |
|---|---|
| `texture` | The head's skin. Either the texture ID (the long hex string at the end of a `textures.minecraft.net` URL) or the full base64 "Value" that head websites give you. |
| `name` | (optional) The head's name. [MiniMessage](https://docs.advntr.dev/minimessage/format.html) formatting is supported. Defaults to `<mob name> Head`. |

You can find textures on head websites such as [minecraft-heads.com](https://minecraft-heads.com). Check the website's terms before copying heads from it. Mobs from other plugins can be added too, as long as they use their own entity type.

Run `/dt reload` after changing the file.

# License
The heads that come with DynamicTools are from [PlayerHeads](https://github.com/crashdemons/PlayerHeads) by crashdemons and its contributors. mob-heads.yml is under the [Mozilla Public License 2.0](https://mozilla.org/MPL/2.0/), separately from the rest of DynamicTools. Keep the license header at the top of the file if you share it.

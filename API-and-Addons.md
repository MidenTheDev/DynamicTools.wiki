# API vs Addons:
Dynamic Tools offers both an API and an Addon system. If all you're trying to do is create new modifiers for your server, the Addon system is the best way to do that. If you are looking to extend the functionality of the plugin or integrate some of its features (like, for example, the custom attributes) into your server, then you need to use the API.

| | Addon | Plugin using the API |
|---|---|---|
| Installed in | `plugins/DynamicTools/addons` | `plugins` |
| Main class | implements `DynamicToolsAddon` | a normal Paper plugin |
| Good for | new modifiers | reading tools, custom attributes, events, integrating with your own plugin |

Addons load while DynamicTools is starting, before materials.yml, so their modifiers can be used by materials. A plugin can register modifiers too, but only addons are guaranteed to load in time.

# Adding the API:
DynamicTools is published to Miden's Maven repository, with sources and javadocs, as `us.to.midensthings:DynamicTools`. Use the [latest version](https://github.com/MidenTheDev/DynamicTools/releases), and always use the `provided` (Maven) or `compileOnly` (Gradle) scope, since DynamicTools is installed on the server.

From 1.1.0, releases are also on Modrinth's Maven repository as `maven.modrinth:dynamic-tools`.

## Maven:
```xml
<repositories>
    <repository>
        <id>papermc-repo</id>
        <url>https://repo.papermc.io/repository/maven-public/</url>
    </repository>
    <repository>
        <id>midens-repo</id>
        <url>https://midenthedev.github.io/maven/</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>io.papermc.paper</groupId>
        <artifactId>paper-api</artifactId>
        <version>26.1.2.build.74-stable</version>
        <scope>provided</scope>
    </dependency>
    <dependency>
        <groupId>us.to.midensthings</groupId>
        <artifactId>DynamicTools</artifactId>
        <version>1.0.2</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

## Gradle:
```kotlin
repositories {
    mavenCentral()
    maven("https://repo.papermc.io/repository/maven-public/")
    maven("https://midenthedev.github.io/maven/")
}

dependencies {
    compileOnly("io.papermc.paper:paper-api:26.1.2.build.74-stable")
    compileOnly("us.to.midensthings:DynamicTools:1.0.2")
}
```

Then make your plugin load after DynamicTools. In `paper-plugin.yml`:
```yaml
dependencies:
  server:
    DynamicTools:
      load: BEFORE
      required: true
      join-classpath: true
```
or in `plugin.yml`:
```yaml
depend: [DynamicTools]
```

# Using the API
Everything starts from the plugin instance:
```java
DynamicTools dynamicTools = DynamicTools.getPlugin(DynamicTools.class);
```

## Tools and parts
```java
ToolItems.isTool(item);                          // is this a DynamicTools tool (or armor piece)?
ToolItems.isPart(item);                          // is this a part?
ToolMaterial head = ToolItems.getHeadMaterial(item);

Part part = Part.fromItemStack(item);            // null if it isn't a part
part.getPartType();                              // e.g. PartType.PICKAXE_HEAD
part.getToolMaterial();

// Make a tool from code
ToolMaterial iron = dynamicTools.getToolMaterialRegistry().getToolMaterial("iron");
ToolMaterial wood = dynamicTools.getToolMaterialRegistry().getToolMaterial("wood");
Tool tool = Tool.constructTool(ToolType.PICKAXE, iron, wood, wood);
ItemStack pickaxe = tool.getItemStack();
tool.getStats().getDigSpeed();

// Make a part from code
ItemStack handle = dynamicTools.getPartManager().getNewPartStack(PartType.HANDLE, wood);
```

## Modifiers
```java
ModifierRegistry registry = dynamicTools.getModifierRegistry();
Modifier frigid = registry.getModifier("frigid");

ModifierManager modifiers = dynamicTools.getModifierManager();
int level = modifiers.getLevel(item, frigid);             // 0 if the item doesn't have it
Map<Modifier, Integer> all = modifiers.getModifiers(item);
```

## Custom attributes
[[Custom attributes|Custom-Attributes-(custom‐attributes.yml)]] can be read from a single item or totalled for a player:

```java
// The total for a player (or any living entity): the tool in their main hand, the armor they're wearing,
// their equipped relics if Relique is installed, and the amount plugins have added to them
double total = CustomAttribute.getValue(player, "mana_regen");

// A single item
CustomAttribute attribute = dynamicTools.getCustomAttributes().get("mana_regen");
double onItem = attribute.getValue(item);
```

A tool only counts in the slot it gives its stats in, like vanilla attributes, so a helmet held in the main hand doesn't add anything.

Plugins can also give a player an amount of an attribute on top of their items, for example from a buff or a skill. It's stored on the player, stays after they log out and is included in `getValue`. Several plugins can share it, so there's no way to set it. Add an amount, and remove the same amount when it should end:

```java
CustomAttribute.addValue(player, "mana_regen", 2.0);     // returns false if there's no attribute with that ID
CustomAttribute.removeValue(player, "mana_regen", 2.0);
attribute.getEntityValue(player);                       // only the amount added by plugins
```

On Folia, call these on the player's thread.

## Events
*From 1.1.0.* Both events can be cancelled, and the item the player gets can be replaced with `setResult`. They're called when the player takes the result, before it's given to them and before anything is used up. Cancelling leaves the player with what they put in.

| Event | Called when | Gives you |
|---|---|---|
| `PartCraftEvent` | a player crafts a part in the Part Crafter | `getPartType()`, `getMaterial()`, `getMaterialCost()`, `getResult()` |
| `ToolCraftEvent` | a player assembles a tool or armor piece in the Part Assembler | `getTool()`, `getToolType()`, the three materials, `getResult()` |

```java
@EventHandler
public void onToolCraft(ToolCraftEvent e) {
    if (e.getToolType() == ToolType.MACE && !e.getPlayer().hasPermission("myplugin.mace")) {
        e.setCancelled(true);
        e.getPlayer().sendMessage("You can't craft maces yet.");
    }
}
```

# Creating an Addon:

## Project Setup:
First, create a new, blank, Java Project in your IDE of choice. Then you must add PaperMC and Dynamic Tools to your new java project's dependencies:

### Maven:
Add the repositories and dependencies from [Adding the API](#maven).

### Gradle:
Add the repositories and dependencies from [Adding the API](#gradle).

## addon.yml
Every addon needs an `addon.yml` at the root of its jar (in `src/main/resources`):

```yaml
name: MyAddon
main: com.example.myaddon.MyAddon   # the class implementing DynamicToolsAddon, with a no-argument constructor
version: 1.0
depend: [ProjectKorra]               # (optional) plugins the addon needs, it's skipped with a warning if one is missing
softdepend: [WorldGuard]             # (optional) plugins the addon can use if they're installed
```

Addons can use DynamicTools' classes, the Paper API, and the classes of the plugins listed in `depend` and `softdepend`.

## The main class
```java
public class MyAddon implements DynamicToolsAddon {
    @Override
    public void onLoad(DynamicTools plugin) {
        plugin.getModifierRegistry().registerModifier(new GlowingModifier());
        plugin.getModifierRegistry().registerModifier(new ExtraReachModifier());
        plugin.getModifierRegistry().registerModifier(new IgnitingModifier());
    }

    @Override
    public void onDisable() {
        // optional
    }
}
```

`onLoad` runs while DynamicTools is enabling, before materials.yml is loaded. Other plugins may not be enabled yet, but their classes can be used.

## Making modifiers
Every modifier needs:
- `getId()`: a unique ID, used in materials.yml. Only lowercase letters, numbers, `_`, `-`, `.` and `/`. It can't be the same as a built-in modifier's (see [[Modifiers]]) or another addon's, or registering it fails.
- `getDisplayName()`: the lore name in MiniMessage, e.g. `"<aqua>Frigid"`. The level numeral is added to the end with the same formatting, so leave tags unclosed. Without a color it's gray, like enchantments.
- `getValidToolTypes()`: the tool types it can go on. `TypeSets` has `onlyTools`, `onlyWeapons`, `onlyArmor`, `noArmor` and `all`.

Optionally, `getValidPartSlots()` limits it to materials used in certain parts, e.g. `EnumSet.of(PartSlot.PRIMARY)` for heads only.

There are three kinds of modifiers:

### Stat modifiers
Change the tool's stats once, when the tool is built:
```java
public class ExtraReachModifier implements StatModifier {
    @Override
    public void apply(ToolStats stats, int level) {
        // attack damage, attack speed, durability, dig speed, armor and armor toughness have setters,
        // and any other attribute can be added
        stats.addAttribute(Attribute.ENTITY_INTERACTION_RANGE, 0.5 * level, AttributeModifier.Operation.ADD_NUMBER);
    }

    @Override public String getId() { return "extra_reach"; }
    @Override public String getDisplayName() { return "<green>Extra Reach"; }
    @Override public Set<ToolType> getValidToolTypes() { return TypeSets.onlyWeapons; }
}
```

### Event modifiers
React to events. Their `@EventHandler` methods are registered automatically, and `getLevel` gives the modifier's total level on the items the entity has in the active slots (the main hand unless `getActiveSlot()` is overridden):
```java
public class IgnitingModifier implements EventModifier {
    @EventHandler
    public void onHit(EntityDamageByEntityEvent e) {
        if (!(e.getDamager() instanceof LivingEntity attacker)) {
            return;
        }
        int level = getLevel(attacker);
        if (level > 0) {
            e.getEntity().setFireTicks(40 * level);
        }
    }

    @Override public String getId() { return "igniting"; }
    @Override public String getDisplayName() { return "<red>Igniting"; }
    @Override public Set<ToolType> getValidToolTypes() { return TypeSets.onlyWeapons; }
}
```

### Item modifiers
Change the item itself (data components, for example) once, when the tool is built, by implementing `Modifier` and overriding `applyToItem`. Modifiers can also change the tool's mining level by overriding `modifyMiningLevel`.
```java
public class GlowingModifier implements Modifier {
    @Override
    public void applyToItem(ItemStack item, int level) {
        item.setData(DataComponentTypes.ENCHANTMENT_GLINT_OVERRIDE, true);
    }

    @Override public String getId() { return "glowing"; }
    @Override public String getDisplayName() { return "<yellow>Glowing"; }
    @Override public Set<ToolType> getValidToolTypes() { return TypeSets.all; }
}
```

## Installing
Build the jar, put it in `plugins/DynamicTools/addons`, and restart the server. The console lists the addons that loaded. Then add your modifiers to materials in materials.yml.

DynamicTools supports Folia, where the Bukkit scheduler doesn't work. Schedule tasks with `us.to.midensthings.dynamicTools.util.Schedulers`, or Paper's entity, region and async schedulers.

## Example Addon:
You can find a premade Example Addon [HERE](https://github.com/MidenTheDev/DynamicTools-ExampleAddon) that demonstrates the three kinds of Modifiers you can create and how to register them. If your new Addon isn't loading properly or isn't working as intended, check your code against the Example to make sure you didn't leave out any important parts.

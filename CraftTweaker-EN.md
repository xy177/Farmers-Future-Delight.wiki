# CraftTweaker

[简体中文](CraftTweaker) | English

Applies to Farmer's Future Delight 1.5.0, Minecraft Forge 1.12.2, and CraftTweaker 4.1.20.

Place `.zs` scripts in the instance's `scripts` directory. Restart the game or server after changing a script, then run `/ct syntax` to check ZenScript and FFD definition errors.

## Workstation recipes

Import the workstation script class:

```zenscript
import mods.farmersfuturedelight.Workstations;
```

### Recipe types

| Type | Input slots | Function |
| --- | ---: | --- |
| `SMOKING` | 1 | Smoker |
| `BLASTING` | 1 | Blast furnace |
| `CAMPFIRE_COOKING` | 1 | Campfire cooking |
| `STONECUTTING` | 1 | Stonecutter |
| `GRINDING_SINGLE` | 1 | Single-input grindstone recipe |
| `GRINDING` | 2 | Two-input grindstone recipe |
| `SMITHING` | 3 | Smithing table; template, base item, addition |

### Add, group, and remove recipes

```zenscript
Workstations.addRecipe(
    "example:smoked_apple",
    "SMOKING",
    [<minecraft:apple>],
    <minecraft:golden_apple>,
    100,
    0.35
);

Workstations.setRecipeGroup("SMOKING", "example:smoked_apple", "example:fruit");
Workstations.removeRecipe("SMOKING", "example:smoked_apple");
```

`addRecipe(id, type, inputs, output, processingTime, experience)` uses a `namespace:path` recipe ID. The number of `inputs` must match the table above. `processingTime` is a positive number of ticks, and `experience` is nonnegative.

`setRecipeGroup(type, id, group)` sets the group used by JEI and the recipe book. Pass an empty string as `group` to clear it.

`removeRecipe(type, id)` removes a recipe by type and ID.

### Smithing recipes with empty slots

`addSmithingTransform(id, template, base, addition, output)` copies durability, enchantments, and NBT from the base item to the output. The base is required. The template and addition may independently be `null`.

```zenscript
// Base item only
Workstations.addSmithingTransform(
    "example:upgrade_without_template_or_material",
    null,
    <minecraft:diamond_sword>,
    null,
    <minecraft:golden_sword>
);

// Base item and addition
Workstations.addSmithingTransform(
    "example:upgrade_without_template",
    null,
    <minecraft:iron_sword>,
    <minecraft:diamond>,
    <minecraft:diamond_sword>
);
```

When adding a `SMITHING` recipe through the general `addRecipe` method, retain all three positions, for example `[null, <minecraft:diamond_sword>, null]`.

## Composting rules

```zenscript
Workstations.addCompostingRule(
    "example:apple_composting",
    <minecraft:apple>,
    0.65,
    true
);

Workstations.removeCompostingRule("example:apple_composting");
```

For `addCompostingRule(id, input, chance, villagerCanCompost)`, `chance` ranges from `0.0` to `1.0`. `villagerCanCompost` controls whether villagers may use the item for composting.

## Create and edit raids

```zenscript
import mods.farmersfuturedelight.Raids;

val invasion = Raids.create("example:invasion");
invasion.setName("zh_cn", "村庄保卫战");
invasion.setName("en_us", "Village Defense");

invasion.addWaveMob(2, "minecraft:zombie", 5, 0, 3.0, true);
invasion.addWaveMob(2, "minecraft:skeleton", null, null, 1.0, true);
invasion.setWaveMobCount(2, 10);
invasion.setRestTime(2, 100);
invasion.setLoop(2, 2);

invasion.addWaveMob(4, "minecraft:zombie", 1.0, true);
invasion.setWaveMobCount(4, 4, 8);

invasion.setRange("circle", 96.0, 48.0);
invasion.setCenter("triggerer");
invasion.setRaidTarget("minecraft:villager");
invasion.setHostileTarget("minecraft:iron_golem");
invasion.setPlayerAttitude("hostile");
invasion.register();
```

`Raids.create(id)` creates a definition. `Raids.get(id)` returns an editable builder for a registered definition; explicit edits replace the corresponding parts of that definition:

```zenscript
val vanillaRaid = Raids.get("farmers_future_delight:raid");
vanillaRaid.setRestTime(1, 200);
vanillaRaid.register();
```

Call `register()` once after configuring a builder. Registering a definition and starting a raid in a world are separate operations.

### Names

Set text for individual language codes:

```zenscript
invasion.setName("zh_cn", "村庄保卫战");
invasion.setName("en_us", "Village Defense");
```

Use a translation key supplied by a language file:

```zenscript
invasion.setName("event.example.invasion");
```

### Waves

| Method | Purpose |
| --- | --- |
| `addWaveMob(wave, entity, maximum, minimum, weight, adjust)` | Add or update one mob entry in a wave |
| `addWaveMob(wave, entity, weight, adjust)` | Add a mob without count bounds |
| `setWaveMob(wave, entity, maximum, minimum, weight, adjust)` | Clear the wave's pool and set its first mob |
| `setWaveMobCount(wave, count)` | Set a fixed draw count |
| `setWaveMobCount(wave, minimum, maximum)` | Choose the draw count from the inclusive range |
| `setRestTime(wave, ticks)` | Set the delay after the wave |
| `setLoop(wave, cycles)` | Set the total execution count; `0` repeats indefinitely |

Wave numbers are positive integers. They may have gaps and execute in ascending numeric order. An entity argument may be a registry name, `IEntityDefinition`, or `IEntityLiving`. The full parameter order is `maximum, minimum, weight, adjust`; pass `null` for an omitted bound.

With `adjust=true`, slots above a maximum are reassigned and minimums are filled. With `adjust=false`, slots above a maximum are discarded and the final count may be below the draw count.

### Range, center, and targets

```zenscript
invasion.setRange("circle", 96.0, 48.0);
invasion.setRange("square", 96.0);

invasion.setCenter("triggerer");
invasion.setCenter(blockPos);
invasion.setCenter(blockPos, 0);

invasion.setRaidTarget("minecraft:villager");
invasion.setHostileTarget("minecraft:iron_golem");
invasion.setPlayerAttitude("normal");
```

The shape is `circle` or `square`. `size` is the diameter or side length. The optional `height` is the vertical range in each direction from the center.

`setCenter("triggerer")` follows the triggering player. A fixed center accepts an `IBlockPos` and may also specify a dimension ID.

`setRaidTarget` adds a protected target; the raid fails when all protected targets are dead. `setHostileTarget` adds a target that participants attack without affecting victory or defeat. Both methods may be called multiple times.

Player attitudes are:

| Value | Behavior |
| --- | --- |
| `normal` | Retain each participant's existing attitude toward players |
| `hostile` | Attack players; a player death does not directly fail the raid |
| `attack` | Attack players and treat them as protected targets |

## Player raid interface

These methods extend CraftTweaker's `IPlayer` directly:

| Method | Return value or effect |
| --- | --- |
| `player.startRaid(id)` | Start the raid from this player and return whether it was accepted |
| `player.isInRaid()` | Test whether the player is associated with any raid |
| `player.isInRaid(id)` | Test whether the player is associated with a specified raid |
| `player.isInRaidWave(id, wave)` | Test whether the player is in a specified wave |
| `player.isInRaidWave(id, minimum, maximum)` | Test whether the current wave is in a numeric range |
| `player.getRaidWave()` / `player.getRaidWave(id)` | Return the wave number, or `0` when there is no matching wave |
| `player.getRaids()` | Return the associated raid registry names |
| `player.getRaidElapsedTicks([id[, wave]])` | Return elapsed raid or wave ticks; `wave=0` selects the entire raid |
| `player.endRaidWave([id,] remaining)` | Force the current wave to end |
| `player.endRaid([id,] clear, result)` | End a raid |

For ending a wave, `remaining` accepts:

- `"delete"`: remove remaining members.
- `"keep"`: retain members without counting them in later waves.
- `"add"`: retain members and count them in the next wave.

For ending a raid, `clear` controls whether remaining members are removed. `result` accepts `"victory"`, `"defeat"`, or `"over"`. Boolean overloads map `true` to victory or clearing and `false` to defeat or retaining.

## Raid callbacks

Global callbacks:

```zenscript
Raids.onEnter("example:invasion", function(event) {
    print(event.player.name + " entered " + event.id);
});

Raids.onWave("example:invasion", 2, "start", function(event) {
    print("Wave " + event.wave + " started");
});

Raids.onWave("example:invasion", 2, "over", function(event) {
    print("Wave " + event.wave + " ended");
});

Raids.onResult("example:invasion", "victory", function(event) {
    print(event.player.name + " won");
});
```

Overloads without a raid ID match every raid. Results are `victory`, `defeat`, or `over`. Wave phases are `start` or `over`.

Callbacks may also be registered for one player:

```zenscript
player.onRaidEnter("example:invasion", function(event) {});
player.onRaidResult("example:invasion", "victory", function(event) {});
player.onRaidWave("example:invasion", 2, "start", function(event) {});
```

Callback events expose:

| Property | Meaning |
| --- | --- |
| `event.player` | Player receiving the callback |
| `event.id` | Raid definition registry name |
| `event.instanceId` | UUID of this raid instance |
| `event.wave` | Wave number |
| `event.phase` | Callback phase |
| `event.result` | End result |
| `event.elapsedTicks` | Elapsed ticks for this raid instance |
| `event.center` | Current raid center as an `IBlockPos` |

## Validate scripts

Run this command in game:

```text
/ct syntax
```

It checks ZenScript syntax and types, FFD raid definition errors, and invalid literal wave references that can be identified statically. Dynamic values are validated when the script executes.

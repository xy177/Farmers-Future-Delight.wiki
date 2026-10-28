# CraftTweaker

[简体中文](CraftTweaker) | English

Applies to Farmer's Future Delight 1.5.0, Minecraft Forge 1.12.2, and CraftTweaker 4.1.20.

Place scripts in `scripts/*.zs` in the instance directory and use the default loader. Restart the game or server after editing, then run `/ct syntax` to check syntax and FFD definition errors.

## Workstations: short form

Import a class for each workstation and specify the ingredients and result directly. Recipe IDs are generated automatically. Use the `Workstations` interface below for stable IDs or recipe groups. Both forms can be used in the same script.

Each example demonstrates adding and removing recipes. Omit the removal lines to keep the example recipes. Processing inputs use `IIngredient`, supporting items, metadata, ore dictionary entries, and CraftTweaker NBT matching conditions.

### Smoker

```zenscript
import mods.farmersfuturedelight.Smoker;

Smoker.addRecipe(<minecraft:beef>, <minecraft:cooked_beef>, 100, 0.35);
Smoker.removeRecipe(<minecraft:beef>);
```

### Blast furnace

```zenscript
import mods.farmersfuturedelight.BlastFurnace;

BlastFurnace.addRecipe(<minecraft:iron_ore>, <minecraft:iron_ingot>, 100, 0.7);
BlastFurnace.removeRecipe(<minecraft:iron_ore>);
```

### Campfire

```zenscript
import mods.farmersfuturedelight.Campfire;

Campfire.addRecipe(<minecraft:potato>, <minecraft:baked_potato>, 600);
Campfire.removeRecipe(<minecraft:potato>);
```

### Stonecutter

```zenscript
import mods.farmersfuturedelight.Stonecutter;

Stonecutter.addOutput(<minecraft:stone>, <minecraft:stone_slab> * 2);
Stonecutter.addOutputs(<minecraft:stone>, <minecraft:stone_stairs>, <minecraft:stone_slab> * 2);
Stonecutter.removeOutputs(<minecraft:stone>, <minecraft:stone_stairs>);
Stonecutter.removeAllOutputsForInput(<minecraft:stone>);
```

### Smithing table

```zenscript
import mods.farmersfuturedelight.SmithingTable;

SmithingTable.addRecipe(<minecraft:iron_sword>, <minecraft:diamond>, <minecraft:diamond_sword>);
SmithingTable.removeRecipe(<minecraft:iron_sword>, <minecraft:diamond>);
SmithingTable.addRecipe(<minecraft:paper>, <minecraft:iron_axe>, null, <minecraft:diamond_axe>);
SmithingTable.removeRecipe(<minecraft:paper>, <minecraft:iron_axe>, null);
SmithingTable.addRecipe(null, <minecraft:iron_shovel>, null, <minecraft:diamond_shovel>);
SmithingTable.removeRecipe(null, <minecraft:iron_shovel>, null);
```

### Grindstone

```zenscript
import mods.farmersfuturedelight.Grindstone;

Grindstone.addRecipe(<minecraft:flint>, <minecraft:gravel>, 1.0);
Grindstone.removeRecipe(<minecraft:flint>);
Grindstone.addRecipe(<minecraft:gravel>, <minecraft:sand>, <minecraft:flint>, 2.0);
Grindstone.removeRecipe(<minecraft:gravel>, <minecraft:sand>);
```

### Composter

```zenscript
import mods.farmersfuturedelight.Composter;

Composter.addRecipe(<minecraft:rotten_flesh>, 0.65, false);
Composter.removeRecipe(<minecraft:rotten_flesh>);
```

### Parameters and batch operations

| Class | Methods and rules |
| --- | --- |
| `Smoker`, `BlastFurnace`, `Campfire` | `addRecipe(input, output[, duration[, experience]])`. Default time: 100 ticks for smokers and blast furnaces, 600 for campfires; default experience: 0. `removeRecipe(input)` and `removeRecipeForInput(input)` remove by input; `removeRecipeForOutput(output)` removes by output. |
| `Stonecutter` | `addOutput(input, output)` adds one result; `addOutputs(input, outputs...)` adds several. `removeOutputs(input, outputs...)` removes selected combinations; `removeRecipe(input)` and `removeAllOutputsForInput(input)` remove every result for that input. |
| `SmithingTable` | Three-argument addition: base, addition, output. Four-argument addition: template, base, addition, output. Removal uses the same input order. Template and addition may independently be `null`, requiring that slot to be empty. |
| `Grindstone` | Single input: `addRecipe(input, output, experience)`. Two inputs: `addRecipe(first, second, output, experience)`. Removal takes one or two inputs respectively; two inputs match in slot order. |
| `Composter` | `addRecipe(input, chance[, villagerCanCompost])`; probability ranges from `0.0` to `1.0`, and villager use defaults to `true`. |

Each class provides `clearRecipes()`, clearing its recipes or composting rules registered up to that call, including defaults, API entries, configuration entries, and earlier script additions. `SmithingTable.clearDefaults()` and `Composter.clearValidItems()` are compatibility names for the corresponding clear operations.

Processing time is a positive integer in ticks. Experience is finite and nonnegative. Removal takes `IItemStack` inputs and outputs; metadata and NBT can refine matching. Item-based removal deletes an entire recipe whose accepted input set overlaps the specified item. For example, removing an iron ingot input also removes an ore dictionary recipe accepting that ingot. Use stable IDs for complex dynamic conditions.

The short smithing form inherits durability, enchantments, and NBT from the base. A directly specified undamaged damageable item matches any durability. Use `.withDamage(n)` to specify nonzero damage, or ingredient conditions for finer matching.

The composter also accepts FutureMC-style `addValidItem(input, rarity)`, `removeValidItem(input)`, `replaceValidItemChance(input, rarity)`, and `clearValidItems()`. Integer `rarity` ranges from `0` to `100`, following FutureMC 0.2.21's actual `(random integer 0–99) <= rarity` check: `65` means 66%, `0` means 1%, and `99` or `100` means 100%. For a direct probability, use `addRecipe(input, 0.65)` for 65%.

## Workstations: operations by ID

The existing interface remains available. Import:

```zenscript
import mods.farmersfuturedelight.Workstations;
```

| Type | Input slots | Function |
| --- | ---: | --- |
| `SMOKING` | 1 | Smoker |
| `BLASTING` | 1 | Blast furnace |
| `CAMPFIRE_COOKING` | 1 | Campfire |
| `STONECUTTING` | 1 | Stonecutter |
| `GRINDING_SINGLE` | 1 | Single-input grindstone |
| `GRINDING` | 2 | Two-input grindstone |
| `SMITHING` | 3 | Smithing table: template, base, addition |

`addRecipe(id, type, inputs, output, processingTime, experience)` uses a `namespace:path` ID. Input array lengths follow the table. Each example includes addition and removal by ID:

### Smoker

```zenscript
Workstations.addRecipe("example:smoking", "SMOKING", [<minecraft:beef>], <minecraft:cooked_beef>, 100, 0.35);
Workstations.removeRecipe("SMOKING", "example:smoking");
```

### Blast furnace

```zenscript
Workstations.addRecipe("example:blasting", "BLASTING", [<minecraft:iron_ore>], <minecraft:iron_ingot>, 100, 0.7);
Workstations.removeRecipe("BLASTING", "example:blasting");
```

### Campfire

```zenscript
Workstations.addRecipe("example:campfire_cooking", "CAMPFIRE_COOKING", [<minecraft:potato>], <minecraft:baked_potato>, 600, 0.0);
Workstations.removeRecipe("CAMPFIRE_COOKING", "example:campfire_cooking");
```

### Stonecutter

```zenscript
Workstations.addRecipe("example:stonecutting", "STONECUTTING", [<minecraft:stone>], <minecraft:stone_slab> * 2, 1, 0.0);
Workstations.removeRecipe("STONECUTTING", "example:stonecutting");
```

### Smithing table

```zenscript
Workstations.addSmithingTransform("example:smithing", null, <minecraft:iron_sword>, <minecraft:diamond>, <minecraft:diamond_sword>);
Workstations.removeRecipe("SMITHING", "example:smithing");
```

### Grindstone

```zenscript
Workstations.addRecipe("example:grinding_single", "GRINDING_SINGLE", [<minecraft:flint>], <minecraft:gravel>, 1, 1.0);
Workstations.removeRecipe("GRINDING_SINGLE", "example:grinding_single");
Workstations.addRecipe("example:grinding", "GRINDING", [<minecraft:gravel>, <minecraft:sand>], <minecraft:flint>, 1, 2.0);
Workstations.removeRecipe("GRINDING", "example:grinding");
```

### Composter

```zenscript
Workstations.addCompostingRule("example:compost", <minecraft:rotten_flesh>, 0.65, false);
Workstations.removeCompostingRule("example:compost");
```

`addSmithingTransform(id, template, base, addition, output)` inherits durability, enchantments, and NBT from the base; template and addition independently accept `null`. General `addRecipe` keeps all three `SMITHING` array positions, for example `[null, <minecraft:iron_sword>, null]`. Use `addSmithingTransform` when data inheritance is required.

`addCompostingRule(id, input, chance, villagerCanCompost)` uses a `0.0`–`1.0` probability. `removeCompostingRule(id)` removes a rule by ID.

### Recipe groups

Set a group between adding and removing the recipe:

```zenscript
Workstations.addRecipe("example:grouped", "SMOKING", [<minecraft:beef>], <minecraft:cooked_beef>, 100, 0.35);
Workstations.setRecipeGroup("SMOKING", "example:grouped", "example:cooked_beef");
```

`setRecipeGroup(type, id, group)` sets the group used by JEI and the recipe book. An empty string clears the group.

## Loading FutureMC recipe scripts

With FFD and CraftTweaker installed, FutureMC 0.2.21 scripts using these six recipe classes can apply recipes to FFD when FutureMC is absent:

| Class | Supported methods |
| --- | --- |
| `mods.futuremc.Smoker` | `addRecipe`, `removeRecipe`, `removeRecipeForInput`, `removeRecipeForOutput`, `clearRecipes` |
| `mods.futuremc.BlastFurnace` | `addRecipe`, `removeRecipe`, `removeRecipeForInput`, `removeRecipeForOutput`, `clearRecipes` |
| `mods.futuremc.Campfire` | `addRecipe`, `removeRecipe`, `clearRecipes` |
| `mods.futuremc.Stonecutter` | `addOutput`, `addOutputs`, `removeOutputs`, `removeRecipe`, `removeAllOutputsForInput`, `clearRecipes` |
| `mods.futuremc.SmithingTable` | `addRecipe`, `removeRecipe`, `clearDefaults` |
| `mods.futuremc.Composter` | `addValidItem`, `removeValidItem`, `replaceValidItemChance`, `clearValidItems` |

```zenscript
import mods.futuremc.Campfire;

Campfire.addRecipe(<minecraft:potato>, <minecraft:baked_potato>, 600);
Campfire.removeRecipe(<minecraft:potato>);
```

A script containing `#modloaded futuremc` is skipped by CraftTweaker while FutureMC is absent. When migrating such scripts, change the line to `#modloaded farmers_future_delight`, or remove the loading condition.

With FutureMC installed, `mods.futuremc.*` and `<futuremc:...>` are handled by FutureMC itself. Use `mods.farmersfuturedelight.*` to edit FFD recipes.

### FutureMC item references

While FutureMC is absent, the following `<futuremc:path>` references resolve to the effective corresponding item, including FFD's configured content substitutions. Metadata (`:number`), wildcard metadata (`:*`), and `<item:futuremc:path>` are supported:

`sweet_berries`, `honey_bottle`, `honeycomb`, `honey_block`, `honeycomb_block`, `bee_nest`, `beehive`, `bamboo`, `scaffolding`, `suspicious_stew`, `crossbow`, `trident`, `nautilus_shell`, `cod_bucket`, `salmon_bucket`, `pufferfish_bucket`, `tropical_fish_bucket`, `smoker`, `blast_furnace`, `campfire`, `stonecutter`, `smithing_table`, `composter`, `grindstone`, `loom`, `cartography_table`, `fletching_table`, `lectern`, `barrel`, `bell`, `lantern`, `blue_ice`, `cornflower`, `lily_of_the_valley`, `wither_rose`, `netherite_ingot`, `netherite_scrap`, `ancient_debris`, `netherite_sword`, `netherite_shovel`, `netherite_pickaxe`, `netherite_axe`, `netherite_hoe`, `netherite_helmet`, `netherite_chestplate`, `netherite_leggings`, `netherite_boots`.

These entry points cover recipe script compatibility. Other FutureMC APIs, combined metadata items such as `dyes` and `banner_pattern`, and IDs outside this list require the API or item ID of the mod actually providing that content.

## Loading order and example files

Workstations apply defaults, Java API registrations, JSON configuration, and finally CraftTweaker operations in script execution order. Later matching recipes take priority.

On first initialization, examples are copied to `config/farmers_future_delight/workstations/`: `_example_workstations.zs` uses IDs; `_example_workstations_simple.zs` uses the short form. Put the chosen content in `scripts/*.zs` to activate it. Existing example files keep their contents.

Workstations such as the cartography table and loom use their own map and banner pattern interactions. The seven processing recipe types and composting rules listed here use the script entry points above.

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

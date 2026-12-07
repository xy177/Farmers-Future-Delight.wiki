# Archaeology Loot

[简体中文](考古战利品) | English

For **Minecraft Forge 1.12.2**. The scripts use CraftTweaker and LootTweaker 0.4.1.

Suspicious sand and suspicious gravel use the `LootTable` field in their block entity NBT. The first successful brush stroke rolls the table. The item drops when brushing is complete. Each built-in table below has a pool named `find`.

| Source | Loot table ID |
| --- | --- |
| Desert well | `farmers_future_delight:archaeology/desert_well` |
| Desert pyramid | `farmers_future_delight:archaeology/desert_pyramid` |
| Cold ocean ruins | `farmers_future_delight:archaeology/ocean_ruin_cold` |
| Warm ocean ruins | `farmers_future_delight:archaeology/ocean_ruin_warm` |
| Trail ruins, common loot | `minecraft:archaeology/trail_ruins_common` |
| Trail ruins, rare loot | `minecraft:archaeology/trail_ruins_rare` |

## Add Loot to Desert Wells

Save the following as `scripts/archaeology.zs`. After restarting, desert well suspicious sand whose loot is still pending uses the edited table, including blocks that have already generated.

```zenscript
import loottweaker.LootTweaker;

val well = LootTweaker.getTable("farmers_future_delight:archaeology/desert_well")
    .getPool("find");

well.addItemEntry(<minecraft:gold_ingot>, 2, "example_gold_ingot");
```

The gold ingot has a weight of `2`. Existing entries remain in the pool. To replace the entire pool with gold ingots, call `well.clearEntries();` before adding the entry.

## Create Suspicious Sand with Custom Loot

Create a `.zs` file under `scripts/` and define a table that rolls one gold ingot. LootTweaker generates the loot table file when the world starts.

```zenscript
import loottweaker.LootTweaker;

val table = LootTweaker.newTable("example:archaeology/custom_find");
val find = table.addPool("find", 1, 1, 0, 0);
find.addItemEntry(<minecraft:gold_ingot>, 1, "gold_ingot");
```

Restart, then run this command to obtain a block of suspicious sand bound to the table.

```mcfunction
/give @p farmers_future_delight:suspicious_sand 1 0 {BlockEntityTag:{LootTable:"example:archaeology/custom_find"}}
```

In CraftTweaker, use `withTag` to define the same item. You can use `customSand` as a recipe output.

```zenscript
val customSand = <farmers_future_delight:suspicious_sand>.withTag({
    BlockEntityTag: {
        LootTable: "example:archaeology/custom_find"
    }
});
```

Placing the item copies its `BlockEntityTag` into the block entity. Place the suspicious sand on a supporting block and finish brushing it to obtain a gold ingot. For suspicious gravel, use the item ID `farmers_future_delight:suspicious_gravel`.

---

[Back to Home](Home-EN)

# CraftTweaker

简体中文 | [English](CraftTweaker-EN)

适用版本：Farmer's Future Delight 1.5.0、Minecraft Forge 1.12.2、CraftTweaker 4.1.20。

脚本放在游戏目录的 `scripts/*.zs`，使用默认加载器。修改后重启游戏或服务器，使用 `/ct syntax` 检查语法及 FFD 定义错误。

## 工作方块：简洁写法

按工作方块导入对应类，直接填写输入和输出。配方 ID 自动生成；需要稳定 ID 或配方分组时使用下方的 `Workstations` 接口。两套写法可以在同一脚本中使用。

以下示例逐一演示添加和移除；要保留示例配方，请省略对应的移除行。加工材料使用 `IIngredient`，支持物品、元数据、矿物词典及 CraftTweaker 的 NBT 匹配条件。

### 烟熏炉

```zenscript
import mods.farmersfuturedelight.Smoker;

Smoker.addRecipe(<minecraft:beef>, <minecraft:cooked_beef>, 100, 0.35);
Smoker.removeRecipe(<minecraft:beef>);
```

### 高炉

```zenscript
import mods.farmersfuturedelight.BlastFurnace;

BlastFurnace.addRecipe(<minecraft:iron_ore>, <minecraft:iron_ingot>, 100, 0.7);
BlastFurnace.removeRecipe(<minecraft:iron_ore>);
```

### 营火

```zenscript
import mods.farmersfuturedelight.Campfire;

Campfire.addRecipe(<minecraft:potato>, <minecraft:baked_potato>, 600);
Campfire.removeRecipe(<minecraft:potato>);
```

### 切石机

```zenscript
import mods.farmersfuturedelight.Stonecutter;

Stonecutter.addOutput(<minecraft:stone>, <minecraft:stone_slab> * 2);
Stonecutter.addOutputs(<minecraft:stone>, <minecraft:stone_stairs>, <minecraft:stone_slab> * 2);
Stonecutter.removeOutputs(<minecraft:stone>, <minecraft:stone_stairs>);
Stonecutter.removeAllOutputsForInput(<minecraft:stone>);
```

### 锻造台

```zenscript
import mods.farmersfuturedelight.SmithingTable;

SmithingTable.addRecipe(<minecraft:iron_sword>, <minecraft:diamond>, <minecraft:diamond_sword>);
SmithingTable.removeRecipe(<minecraft:iron_sword>, <minecraft:diamond>);
SmithingTable.addRecipe(<minecraft:paper>, <minecraft:iron_axe>, null, <minecraft:diamond_axe>);
SmithingTable.removeRecipe(<minecraft:paper>, <minecraft:iron_axe>, null);
SmithingTable.addRecipe(null, <minecraft:iron_shovel>, null, <minecraft:diamond_shovel>);
SmithingTable.removeRecipe(null, <minecraft:iron_shovel>, null);
```

### 砂轮

```zenscript
import mods.farmersfuturedelight.Grindstone;

Grindstone.addRecipe(<minecraft:flint>, <minecraft:gravel>, 1.0);
Grindstone.removeRecipe(<minecraft:flint>);
Grindstone.addRecipe(<minecraft:gravel>, <minecraft:sand>, <minecraft:flint>, 2.0);
Grindstone.removeRecipe(<minecraft:gravel>, <minecraft:sand>);
```

### 堆肥桶

```zenscript
import mods.farmersfuturedelight.Composter;

Composter.addRecipe(<minecraft:rotten_flesh>, 0.65, false);
Composter.removeRecipe(<minecraft:rotten_flesh>);
```

### 参数和批量操作

| 类 | 方法与规则 |
| --- | --- |
| `Smoker`、`BlastFurnace`、`Campfire` | `addRecipe(input, output[, duration[, experience]])`；烟熏炉、高炉默认 100 tick，营火默认 600 tick，默认经验为 0。`removeRecipe(input)` 与 `removeRecipeForInput(input)` 按输入移除；`removeRecipeForOutput(output)` 按输出移除。 |
| `Stonecutter` | `addOutput(input, output)` 添加一个结果；`addOutputs(input, outputs...)` 添加多个结果。`removeOutputs(input, outputs...)` 移除指定组合；`removeRecipe(input)` 与 `removeAllOutputsForInput(input)` 移除该输入的全部结果。 |
| `SmithingTable` | 三参数添加依次为基础物品、材料、产物；四参数添加依次为模板、基础物品、材料、产物。移除时使用相同的输入顺序。模板和材料可分别使用 `null`，表示该槽应为空。 |
| `Grindstone` | 单输入添加为 `addRecipe(input, output, experience)`，双输入为 `addRecipe(first, second, output, experience)`；移除分别填写一个或两个输入，双输入按槽位顺序匹配。 |
| `Composter` | `addRecipe(input, chance[, villagerCanCompost])`；概率 `0.0`～`1.0`，村民使用默认为 `true`。 |

每个类均提供 `clearRecipes()`，清空该类截至此调用的配方或堆肥规则，包括默认、API、配置及此前脚本添加的条目。`SmithingTable.clearDefaults()` 与 `Composter.clearValidItems()` 分别是对应清空操作的兼容名称。

加工时间为正整数 tick，经验为有限的非负数。删除方法的输入和输出参数使用 `IItemStack`；带元数据或 NBT 的物品可用于定向匹配。按物品删除会移除输入匹配集合与指定物品相交的整条配方；例如删除一项铁锭输入，也会移除接受该铁锭的矿词配方。复杂动态条件建议使用稳定 ID 删除。

锻造简洁写法继承基础物品的耐久、附魔及 NBT；直接填写未损坏的可损坏物品时，耐久按通配处理。使用 `.withDamage(n)` 可指定非零损伤，或用材料条件定义更细的匹配。

堆肥桶还接受 FutureMC 风格的 `addValidItem(input, rarity)`、`removeValidItem(input)`、`replaceValidItemChance(input, rarity)`、`clearValidItems()`。`rarity` 为整数 `0`～`100`，遵循 FutureMC 0.2.21 的实际判定 `(随机整数 0～99) <= rarity`：`65` 对应 66%，`0` 对应 1%，`99` 和 `100` 对应 100%。直接填写百分比时，推荐使用 `addRecipe(input, 0.65)` 表示 65%。

## 工作方块：按 ID 操作

原有接口继续使用。先导入：

```zenscript
import mods.farmersfuturedelight.Workstations;
```

| 类型 | 输入槽数 | 功能 |
| --- | ---: | --- |
| `SMOKING` | 1 | 烟熏炉 |
| `BLASTING` | 1 | 高炉 |
| `CAMPFIRE_COOKING` | 1 | 营火 |
| `STONECUTTING` | 1 | 切石机 |
| `GRINDING_SINGLE` | 1 | 砂轮单输入 |
| `GRINDING` | 2 | 砂轮双输入 |
| `SMITHING` | 3 | 锻造台：模板、基础物品、材料 |

`addRecipe(id, type, inputs, output, processingTime, experience)` 的 ID 使用 `namespace:path`；输入数组长度按上表填写。以下示例均包含添加及按 ID 移除：

### 烟熏炉

```zenscript
Workstations.addRecipe("example:smoking", "SMOKING", [<minecraft:beef>], <minecraft:cooked_beef>, 100, 0.35);
Workstations.removeRecipe("SMOKING", "example:smoking");
```

### 高炉

```zenscript
Workstations.addRecipe("example:blasting", "BLASTING", [<minecraft:iron_ore>], <minecraft:iron_ingot>, 100, 0.7);
Workstations.removeRecipe("BLASTING", "example:blasting");
```

### 营火

```zenscript
Workstations.addRecipe("example:campfire_cooking", "CAMPFIRE_COOKING", [<minecraft:potato>], <minecraft:baked_potato>, 600, 0.0);
Workstations.removeRecipe("CAMPFIRE_COOKING", "example:campfire_cooking");
```

### 切石机

```zenscript
Workstations.addRecipe("example:stonecutting", "STONECUTTING", [<minecraft:stone>], <minecraft:stone_slab> * 2, 1, 0.0);
Workstations.removeRecipe("STONECUTTING", "example:stonecutting");
```

### 锻造台

```zenscript
Workstations.addSmithingTransform("example:smithing", null, <minecraft:iron_sword>, <minecraft:diamond>, <minecraft:diamond_sword>);
Workstations.removeRecipe("SMITHING", "example:smithing");
```

### 砂轮

```zenscript
Workstations.addRecipe("example:grinding_single", "GRINDING_SINGLE", [<minecraft:flint>], <minecraft:gravel>, 1, 1.0);
Workstations.removeRecipe("GRINDING_SINGLE", "example:grinding_single");
Workstations.addRecipe("example:grinding", "GRINDING", [<minecraft:gravel>, <minecraft:sand>], <minecraft:flint>, 1, 2.0);
Workstations.removeRecipe("GRINDING", "example:grinding");
```

### 堆肥桶

```zenscript
Workstations.addCompostingRule("example:compost", <minecraft:rotten_flesh>, 0.65, false);
Workstations.removeCompostingRule("example:compost");
```

`addSmithingTransform(id, template, base, addition, output)` 继承基础物品的耐久、附魔及 NBT，模板和材料分别支持 `null`。通用 `addRecipe` 的 `SMITHING` 数组保留全部三个位置，例如 `[null, <minecraft:iron_sword>, null]`；需要继承数据时使用 `addSmithingTransform`。

`addCompostingRule(id, input, chance, villagerCanCompost)` 使用 `0.0`～`1.0` 概率。`removeCompostingRule(id)` 按 ID 移除规则。

### 配方分组

在添加与移除之间设置分组：

```zenscript
Workstations.addRecipe("example:grouped", "SMOKING", [<minecraft:beef>], <minecraft:cooked_beef>, 100, 0.35);
Workstations.setRecipeGroup("SMOKING", "example:grouped", "example:cooked_beef");
```

`setRecipeGroup(type, id, group)` 设置 JEI 和配方书使用的组，空字符串清除分组。

## 读取 FutureMC 配方脚本

仅安装 FFD 和 CraftTweaker 时，可以沿用 FutureMC 0.2.21 的以下六个配方类，将配方应用到 FFD：

| 类 | 支持的方法 |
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

脚本若带有 `#modloaded futuremc`，CraftTweaker 会在未安装 FutureMC 时跳过整个文件。移植这类脚本时，将该行改为 `#modloaded farmers_future_delight`，或移除该加载条件。

安装 FutureMC 时，`mods.futuremc.*` 和 `<futuremc:...>` 由 FutureMC 自己处理；要修改 FFD 配方，使用 `mods.farmersfuturedelight.*`。

### FutureMC 物品引用

FutureMC 缺席时，以下 `<futuremc:路径>` 可解析到当前有效的对应物品（包括 FFD 的避让结果），支持 `:元数据`、`:*` 及 `<item:futuremc:路径>`：

`sweet_berries`, `honey_bottle`, `honeycomb`, `honey_block`, `honeycomb_block`, `bee_nest`, `beehive`, `bamboo`, `scaffolding`, `suspicious_stew`, `crossbow`, `trident`, `nautilus_shell`, `cod_bucket`, `salmon_bucket`, `pufferfish_bucket`, `tropical_fish_bucket`, `smoker`, `blast_furnace`, `campfire`, `stonecutter`, `smithing_table`, `composter`, `grindstone`, `loom`, `cartography_table`, `fletching_table`, `lectern`, `barrel`, `bell`, `lantern`, `blue_ice`, `cornflower`, `lily_of_the_valley`, `wither_rose`, `netherite_ingot`, `netherite_scrap`, `ancient_debris`, `netherite_sword`, `netherite_shovel`, `netherite_pickaxe`, `netherite_axe`, `netherite_hoe`, `netherite_helmet`, `netherite_chestplate`, `netherite_leggings`, `netherite_boots`.

这是一组配方脚本兼容入口。其他 FutureMC API、合并元数据物品（例如 `dyes`、`banner_pattern`）及此表之外的注册名，需要改用实际提供该内容的模组接口或物品 ID。

## 加载顺序与示例文件

工作方块依次应用默认配方、Java API 注册、JSON 配置，最后按脚本执行顺序应用 CraftTweaker 操作。后添加的匹配配方优先。

首次初始化会将示例复制到 `config/farmers_future_delight/workstations/`：`_example_workstations.zs` 为按 ID 写法，`_example_workstations_simple.zs` 为简洁写法。将选用的内容放入 `scripts/*.zs` 后生效。已有同名示例文件保留原内容。

制图台、织布机等按自身交互规则工作的方块，使用各自的地图、旗帜图案等机制；本页列出的七类加工配方与堆肥规则使用上述脚本入口。

## 创建和修改袭击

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

`Raids.create(id)` 创建新袭击定义。`Raids.get(id)` 取得已注册定义的可编辑构建器，显式设置的内容会覆盖原定义的对应部分：

```zenscript
val vanillaRaid = Raids.get("farmers_future_delight:raid");
vanillaRaid.setRestTime(1, 200);
vanillaRaid.register();
```

每个构建器在设置完成后调用一次 `register()`。注册定义与触发世界中的袭击是两个独立步骤。

### 名称

直接为语言代码设置文字：

```zenscript
invasion.setName("zh_cn", "村庄保卫战");
invasion.setName("en_us", "Village Defense");
```

使用语言文件中的键名：

```zenscript
invasion.setName("event.example.invasion");
```

### 波次

| 方法 | 用途 |
| --- | --- |
| `addWaveMob(wave, entity, maximum, minimum, weight, adjust)` | 添加或更新该波次的一种生物 |
| `addWaveMob(wave, entity, weight, adjust)` | 添加没有上下限的生物 |
| `setWaveMob(wave, entity, maximum, minimum, weight, adjust)` | 清空该波次的生物池并设置第一种生物 |
| `setWaveMobCount(wave, count)` | 设置固定抽取总数 |
| `setWaveMobCount(wave, minimum, maximum)` | 在闭区间内确定抽取总数 |
| `setRestTime(wave, ticks)` | 设置该波次结束后的间隔 |
| `setLoop(wave, cycles)` | 设置总执行次数；`0` 表示无限循环 |

波次编号为正整数，可以不连续，并按数字从小到大执行。生物参数可使用注册名、`IEntityDefinition` 或 `IEntityLiving`。完整参数的顺序是 `maximum, minimum, weight, adjust`，无上下限时传入 `null`。

`adjust=true` 会重新分配超过上限的名额，并补足下限；`adjust=false` 会丢弃超过上限的名额并允许最终数量少于抽取总数。

### 范围、中心和目标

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

范围形状为 `circle` 或 `square`；`size` 表示直径或边长；可选的 `height` 表示中心上下各自的垂直范围。

`setCenter("triggerer")` 让中心跟随触发者。固定中心接受 `IBlockPos`，并可指定维度 ID。

`setRaidTarget` 设置保护目标；保护目标全部死亡时袭击失败。`setHostileTarget` 设置会被参与生物攻击、但不参与胜负判定的目标。两种方法均可调用多次。

玩家态度可设为：

| 值 | 行为 |
| --- | --- |
| `normal` | 保留参与生物原有的玩家态度 |
| `hostile` | 主动攻击玩家，玩家死亡不直接判定失败 |
| `attack` | 主动攻击玩家，并将玩家作为保护目标 |

## 玩家袭击接口

以下方法直接扩展在 CraftTweaker 的 `IPlayer` 上：

| 方法 | 返回值或效果 |
| --- | --- |
| `player.startRaid(id)` | 从该玩家触发袭击，返回是否成功接受 |
| `player.isInRaid()` | 判断玩家是否关联任意袭击 |
| `player.isInRaid(id)` | 判断玩家是否关联指定袭击 |
| `player.isInRaidWave(id, wave)` | 判断玩家是否处于指定波次 |
| `player.isInRaidWave(id, minimum, maximum)` | 判断玩家是否处于指定波次范围 |
| `player.getRaidWave()` / `player.getRaidWave(id)` | 返回波次编号；没有对应波次时返回 `0` |
| `player.getRaids()` | 返回玩家关联的袭击注册名数组 |
| `player.getRaidElapsedTicks([id[, wave]])` | 返回袭击或波次已运行的 tick 数；`wave=0` 表示整场袭击 |
| `player.endRaidWave([id,] remaining)` | 强制结束当前波次 |
| `player.endRaid([id,] clear, result)` | 结束袭击 |

结束波次时，`remaining` 可使用：

- `"delete"`：清除剩余成员。
- `"keep"`：保留成员并移出后续计数。
- `"add"`：保留成员并计入下一波。

结束袭击时，`clear` 决定是否清除剩余成员，`result` 可使用 `"victory"`、`"defeat"` 或 `"over"`。布尔重载将 `true` 映射为胜利或清除，将 `false` 映射为失败或保留。

## 袭击回调

全局回调：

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

省略袭击 ID 的重载会匹配任意袭击。结果使用 `victory`、`defeat` 或 `over`；波次阶段使用 `start` 或 `over`。

也可以为单个玩家注册回调：

```zenscript
player.onRaidEnter("example:invasion", function(event) {});
player.onRaidResult("example:invasion", "victory", function(event) {});
player.onRaidWave("example:invasion", 2, "start", function(event) {});
```

回调事件提供以下属性：

| 属性 | 含义 |
| --- | --- |
| `event.player` | 接收回调的玩家 |
| `event.id` | 袭击定义注册名 |
| `event.instanceId` | 本场袭击实例 UUID |
| `event.wave` | 波次编号 |
| `event.phase` | 当前回调阶段 |
| `event.result` | 结束结果 |
| `event.elapsedTicks` | 本场袭击已运行 tick 数 |
| `event.center` | 当前袭击中心 `IBlockPos` |

## 检查脚本

在游戏中执行：

```text
/ct syntax
```

该命令检查 ZenScript 语法、类型、袭击定义错误，以及能够静态识别的无效波次引用。动态参数会在脚本实际执行时校验。

# CraftTweaker

简体中文 | [English](CraftTweaker-EN)

适用版本：Farmer's Future Delight 1.5.0、Minecraft Forge 1.12.2、CraftTweaker 4.1.20。

脚本文件放在游戏目录的 `scripts` 文件夹中，扩展名为 `.zs`。修改脚本后重启游戏或服务器，并使用 `/ct syntax` 检查语法和 FFD 记录的定义错误。

## 工作方块配方

导入工作方块脚本类：

```zenscript
import mods.farmersfuturedelight.Workstations;
```

### 配方类型

| 类型 | 输入槽数 | 对应功能 |
| --- | ---: | --- |
| `SMOKING` | 1 | 烟熏炉 |
| `BLASTING` | 1 | 高炉 |
| `CAMPFIRE_COOKING` | 1 | 营火烹饪 |
| `STONECUTTING` | 1 | 切石机 |
| `GRINDING_SINGLE` | 1 | 砂轮单输入 |
| `GRINDING` | 2 | 砂轮双输入 |
| `SMITHING` | 3 | 锻造台，顺序为模板、基础物品、材料 |

### 添加、分组和移除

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

`addRecipe(id, type, inputs, output, processingTime, experience)` 的配方 ID 使用 `namespace:path`。`inputs` 数量应符合上表；`processingTime` 为正整数，单位为 tick；`experience` 为非负数。

`setRecipeGroup(type, id, group)` 设置 JEI 和配方书使用的配方组。将 `group` 设为空字符串可清除分组。

`removeRecipe(type, id)` 按类型和 ID 移除配方。

### 可空槽位的锻造配方

`addSmithingTransform(id, template, base, addition, output)` 会把基础物品的耐久、附魔及 NBT 继承到输出。基础物品必填；模板和材料可分别设为 `null`。

```zenscript
// 只使用基础物品
Workstations.addSmithingTransform(
    "example:upgrade_without_template_or_material",
    null,
    <minecraft:diamond_sword>,
    null,
    <minecraft:golden_sword>
);

// 使用基础物品和材料
Workstations.addSmithingTransform(
    "example:upgrade_without_template",
    null,
    <minecraft:iron_sword>,
    <minecraft:diamond>,
    <minecraft:diamond_sword>
);
```

使用通用 `addRecipe` 添加 `SMITHING` 配方时，数组仍保留三个槽位，例如 `[null, <minecraft:diamond_sword>, null]`。

## 堆肥规则

```zenscript
Workstations.addCompostingRule(
    "example:apple_composting",
    <minecraft:apple>,
    0.65,
    true
);

Workstations.removeCompostingRule("example:apple_composting");
```

`addCompostingRule(id, input, chance, villagerCanCompost)` 中，`chance` 为 `0.0` 至 `1.0`；`villagerCanCompost` 决定村民是否会使用该物品进行堆肥。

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

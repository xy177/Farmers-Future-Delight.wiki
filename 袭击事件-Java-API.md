# 袭击事件 Java API

简体中文 | [English](Raid-Event-Java-API)

适用版本：Farmer's Future Delight 1.5.0、Minecraft Forge 1.12.2。

公开类型位于：

```java
xy177.farmersfuturedelight.api.raid
```

该 API 用于注册类袭击事件，定义触发条件、各难度波次、参与生物、计时、Boss 栏、奖励和 Java 回调。事件定义为不可变对象；使用 `RaidEventDefinition.Builder` 完成构造后注册。

## 最小完整示例

下面的示例注册一个可由手动触发层启动的两波袭击。注册应在 `RaidEventRegistrationEvent` 中完成。

```java
package example;

import java.util.Arrays;
import java.util.Collections;
import net.minecraft.nbt.NBTTagCompound;
import net.minecraft.util.ResourceLocation;
import net.minecraft.world.BossInfo;
import net.minecraft.world.EnumDifficulty;
import net.minecraftforge.fml.common.Mod;
import net.minecraftforge.fml.common.eventhandler.SubscribeEvent;
import xy177.farmersfuturedelight.api.raid.RaidEventCallbacks;
import xy177.farmersfuturedelight.api.raid.RaidEventDefinition;
import xy177.farmersfuturedelight.api.raid.RaidEventDefinition.BossBar;
import xy177.farmersfuturedelight.api.raid.RaidEventDefinition.Participant;
import xy177.farmersfuturedelight.api.raid.RaidEventDefinition.Reward;
import xy177.farmersfuturedelight.api.raid.RaidEventDefinition.Timing;
import xy177.farmersfuturedelight.api.raid.RaidEventDefinition.Trigger;
import xy177.farmersfuturedelight.api.raid.RaidEventDefinition.Wave;
import xy177.farmersfuturedelight.api.raid.RaidEventRegistrationEvent;
import xy177.farmersfuturedelight.api.raid.RaidEventRegistry;

@Mod.EventBusSubscriber(modid = "example")
public final class ExampleRaids {
    private ExampleRaids() {
    }

    @SubscribeEvent
    public static void registerRaids(RaidEventRegistrationEvent event) {
        Participant zombies = new Participant(
                new ResourceLocation("minecraft:zombie"),
                4,
                false,
                new NBTTagCompound(),
                Collections.emptyList());

        Participant skeletons = new Participant(
                new ResourceLocation("minecraft:skeleton"),
                2,
                false,
                new NBTTagCompound(),
                Collections.emptyList());

        Wave firstWave = new Wave(Collections.singletonList(zombies));
        Wave secondWave = new Wave(Arrays.asList(zombies, skeletons));

        RaidEventDefinition definition = RaidEventDefinition
                .builder(new ResourceLocation("example:village_defense"))
                .trigger(new Trigger(
                        new ResourceLocation("farmers_future_delight:manual"),
                        Collections.emptySet(),
                        Collections.emptySet(),
                        false,
                        0,
                        255))
                .radius(48.0D)
                .timing(new Timing(100, 200, 40, 200, 24000))
                .bossBar(new BossBar(
                        true,
                        "event.example.village_defense",
                        "event.example.village_defense.victory",
                        "event.example.village_defense.defeat",
                        BossInfo.Color.RED,
                        BossInfo.Overlay.PROGRESS))
                .waves(EnumDifficulty.EASY, Arrays.asList(firstWave, secondWave))
                .waves(EnumDifficulty.NORMAL, Arrays.asList(firstWave, secondWave))
                .waves(EnumDifficulty.HARD, Arrays.asList(firstWave, secondWave))
                .victoryRewards(Collections.singletonList(
                        Reward.experience(Reward.Recipient.HEROES, 100)))
                .callbacks(RaidEventCallbacks.NONE)
                .build();

        RaidEventRegistry.register(definition);
    }
}
```

语言文件示例：

```properties
event.example.village_defense=村庄保卫战
event.example.village_defense.victory=袭击胜利
event.example.village_defense.defeat=袭击失败
```

使用 `farmers_future_delight:manual` 触发类型的定义可通过 CraftTweaker 的 `IPlayer.startRaid("example:village_defense")` 启动。其他触发类型由对应的触发层在创建袭击实例时传入。

## 注册表

```java
RaidEventRegistry.register(RaidEventDefinition definition);
RaidEventRegistry.registerData(RaidEventDefinition definition);
RaidEventRegistry.remove(ResourceLocation id);
RaidEventRegistry.get(ResourceLocation id);
RaidEventRegistry.snapshot();
```

普通模组应在 `RaidEventRegistrationEvent` 中调用 `register`。该事件在内置定义注册完成后、玩家 JSON 与 CraftTweaker 修改应用前发布。

- `register`：注册新定义，或用同 ID 定义完整替换现有定义，包括 Java 回调。
- `registerData`：替换同 ID 的数据并保留现有 Java 回调，供数据与脚本覆盖路径使用。
- `remove`：移除指定 ID，返回是否存在该定义。
- `get`：读取当前定义；没有该 ID 时返回 `null`。
- `snapshot`：读取当前不可变注册表快照。

标识符必须使用完整的小写 `namespace:path`。注册时会校验实体、群系、奖励物品和药水效果引用；校验失败的定义不会发布到注册表。

## 定义组成

```java
RaidEventDefinition.builder(ResourceLocation id)
    .trigger(Trigger trigger)
    .waves(EnumDifficulty difficulty, Collection<Wave> waves)
    .bonusWaves(EnumDifficulty difficulty, Collection<Wave> waves)
    .bonusOmenLevel(int level)
    .radius(double radius)
    .timing(Timing timing)
    .bossBar(BossBar bossBar)
    .victoryRewards(Collection<Reward> rewards)
    .defeatRewards(Collection<Reward> rewards)
    .callbacks(RaidEventCallbacks callbacks)
    .build();
```

| 类型 | 构造器与含义 |
| --- | --- |
| `Trigger` | `Trigger(type, dimensions, biomes, requiresVillage, minOmenLevel, maxOmenLevel)`；空维度或群集合集表示不限制该项。 |
| `Wave` | `Wave(participants)`；一波中的根实体和全部乘客合计最多 1024 个，最多一个显式队长。 |
| `Participant` | `Participant(entity, count, leader, nbt, passengers)`；实体必须是已注册的 `EntityLiving`，乘客树最大深度为 16。 |
| `Timing` | `Timing(preparationTicks, waveDelayTicks, victoryDelayTicks, celebrationTicks, timeoutTicks)`；前四项为非负服务器刻，超时必须大于 0。 |
| `BossBar` | `BossBar(enabled, titleKey, victoryTitleKey, defeatTitleKey, color, overlay)`；标题参数为语言键。 |

至少一个非和平难度需要普通波次。每个难度最多 64 波；普通波次与附加波次合计也不得超过 64 波。`bonusOmenLevel` 为 0 时不配置附加波次；配置附加波次时，该难度也必须存在普通波次。

`radius` 是事件有效区域和 Boss 栏观看范围的半径，取值范围为 `(0, 512]`。

参与者 NBT 会复制到生成实体，但以下字段由袭击管理器控制：`id`、`Pos`、`UUID`、`UUIDMost`、`UUIDLeast`、`Passengers`、`Riding`、`Dimension`。

## 奖励

```java
Reward.item(recipient, itemId, count, nbt);
Reward.item(recipient, itemId, count, metadata, nbt);
Reward.lootTable(recipient, lootTableId, rolls);
Reward.effect(recipient, effectId, duration, amplifier);
Reward.experience(recipient, amount);
```

接收者：

- `Reward.Recipient.HEROES`：参与并被记录为英雄的玩家。
- `Reward.Recipient.TRIGGER_PLAYER`：触发本次袭击的玩家。

物品数量和战利品表抽取次数范围为 1—1024，经验范围为 1—1000000，药水效果持续时间必须大于 0。

## Java 回调

实现 `RaidEventCallbacks` 并通过 `.callbacks(...)` 附加到定义：

```java
public interface RaidEventCallbacks {
    boolean canTrigger(RaidEventContext context);
    void onLifecycle(RaidEventContext context, Lifecycle phase);
    Outcome getOutcome(RaidEventContext context);
    void onReward(RaidEventContext context, Outcome outcome);
}
```

所有方法都有 Java 8 默认实现，可以只覆盖需要的方法。

生命周期：`START`、`RESTORE`、`TICK`、`WAVE_START`、`WAVE_END`、`FINISH`。

结束判定：`CONTINUE`、`VICTORY`、`DEFEAT`、`STOPPED`。

- `canTrigger`：补充触发条件。
- `onLifecycle`：接收袭击开始、存档恢复、运行刻、波次开始/结束和最终结束通知。
- `getOutcome`：返回当前自定义结束判定。
- `onReward`：在结算数据奖励后执行附加奖励逻辑。

回调在服务器线程执行。访问世界和实体时应遵守 Forge 的服务器线程约束。

## 上下文

`RaidEventContext` 提供本次袭击的只读状态：

| 方法 | 内容 |
| --- | --- |
| `getWorld()` | 服务端世界 |
| `getInstanceId()` | 本次袭击实例 UUID |
| `getEventId()` | 事件定义 ID |
| `getTriggerType()` | 本次使用的触发类型 |
| `getCenter()` | 当前中心位置 |
| `getBiome()` | 中心群系 |
| `getTriggerPlayerId()` | 触发玩家 UUID，可为 `null` |
| `getDifficulty()` | 创建上下文时的世界难度 |
| `getDimension()` | 维度 ID |
| `getOmenLevel()` | 事件等级，范围 0—255 |
| `getWave()` | 当前波次；首波开始前为 0 |
| `getActiveTicks()` | 有效运行刻数 |
| `getRemainingParticipants()` | 剩余参与者数量 |
| `isVillage()` | 当前中心是否满足村庄条件 |
| `getHeroes()` | 英雄玩家 UUID 集合 |

## Forge 事件

### `RaidEventRegistrationEvent`

在定义加载阶段发布。外部模组在此事件中注册、替换或移除袭击定义。

### `RaidParticipantEvent`

袭击生物成功加入事件后发布，提供：

```java
event.getEntity();
event.getContext();
event.isLeader();
```

可用它为新加入的袭击生物添加能力、属性或其他模组自己的运行状态。


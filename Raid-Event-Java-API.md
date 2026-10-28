# Raid Event Java API

[简体中文](袭击事件-Java-API) | English

Applies to Farmer's Future Delight 1.5.0 and Minecraft Forge 1.12.2.

The public types are in:

```java
xy177.farmersfuturedelight.api.raid
```

This API registers raid-like events and defines trigger conditions, difficulty-specific waves, participants, timing, boss bars, rewards, and Java callbacks. Definitions are immutable; build them with `RaidEventDefinition.Builder` and then register them.

## Minimal complete example

This example registers a two-wave raid that the manual trigger layer can start. Register definitions during `RaidEventRegistrationEvent`.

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

Language file example:

```properties
event.example.village_defense=Village Defense
event.example.village_defense.victory=Raid Victory
event.example.village_defense.defeat=Raid Defeat
```

A definition using the `farmers_future_delight:manual` trigger type can be started through CraftTweaker with `IPlayer.startRaid("example:village_defense")`. Other trigger types are supplied by their corresponding trigger integration when it creates a raid instance.

## Registry

```java
RaidEventRegistry.register(RaidEventDefinition definition);
RaidEventRegistry.registerData(RaidEventDefinition definition);
RaidEventRegistry.remove(ResourceLocation id);
RaidEventRegistry.get(ResourceLocation id);
RaidEventRegistry.snapshot();
```

Mods should normally call `register` during `RaidEventRegistrationEvent`. The event is posted after built-in definitions are installed and before player JSON and CraftTweaker edits are applied.

- `register` registers a definition or fully replaces the same ID, including its Java callbacks.
- `registerData` replaces data under the same ID while retaining existing Java callbacks. It is intended for data and script override paths.
- `remove` removes an ID and returns whether it existed.
- `get` reads the current definition and returns `null` when the ID is absent.
- `snapshot` returns the current immutable registry snapshot.

Identifiers must be explicit lowercase `namespace:path` values. Registration validates entity, biome, reward item, and potion-effect references before publishing the new registry snapshot.

## Definition components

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

| Type | Constructor and meaning |
| --- | --- |
| `Trigger` | `Trigger(type, dimensions, biomes, requiresVillage, minOmenLevel, maxOmenLevel)`. Empty dimension or biome collections accept every value for that field. |
| `Wave` | `Wave(participants)`. Root entities and all passengers together are limited to 1024 entities per wave, with at most one explicit leader. |
| `Participant` | `Participant(entity, count, leader, nbt, passengers)`. The entity must be a registered `EntityLiving`; passenger trees may be at most 16 levels deep. |
| `Timing` | `Timing(preparationTicks, waveDelayTicks, victoryDelayTicks, celebrationTicks, timeoutTicks)`. The first four values are nonnegative server ticks; timeout must be positive. |
| `BossBar` | `BossBar(enabled, titleKey, victoryTitleKey, defeatTitleKey, color, overlay)`. The three title values are translation keys. |

At least one non-peaceful difficulty must have base waves. Each difficulty supports at most 64 waves, including base and bonus waves combined. A zero `bonusOmenLevel` pairs with no bonus waves; a difficulty with bonus waves must also have base waves.

`radius` is the event area and boss-bar viewer radius, in the range `(0, 512]`.

Participant NBT is copied to spawned entities. The raid manager owns these fields: `id`, `Pos`, `UUID`, `UUIDMost`, `UUIDLeast`, `Passengers`, `Riding`, and `Dimension`.

## Rewards

```java
Reward.item(recipient, itemId, count, nbt);
Reward.item(recipient, itemId, count, metadata, nbt);
Reward.lootTable(recipient, lootTableId, rolls);
Reward.effect(recipient, effectId, duration, amplifier);
Reward.experience(recipient, amount);
```

Recipients:

- `Reward.Recipient.HEROES` targets players recorded as heroes of this instance.
- `Reward.Recipient.TRIGGER_PLAYER` targets the player who triggered this instance.

Item counts and loot-table roll counts range from 1 to 1024. Experience ranges from 1 to 1,000,000. Effect durations must be positive.

## Java callbacks

Implement `RaidEventCallbacks` and attach it with `.callbacks(...)`:

```java
public interface RaidEventCallbacks {
    boolean canTrigger(RaidEventContext context);
    void onLifecycle(RaidEventContext context, Lifecycle phase);
    Outcome getOutcome(RaidEventContext context);
    void onReward(RaidEventContext context, Outcome outcome);
}
```

Every method has a Java 8 default implementation, so implementations can override only the methods they need.

Lifecycle phases: `START`, `RESTORE`, `TICK`, `WAVE_START`, `WAVE_END`, and `FINISH`.

Outcome values: `CONTINUE`, `VICTORY`, `DEFEAT`, and `STOPPED`.

- `canTrigger` adds a trigger condition.
- `onLifecycle` receives start, save restoration, tick, wave start/end, and final completion notifications.
- `getOutcome` supplies a custom completion decision.
- `onReward` runs additional reward logic after data rewards are processed.

Callbacks run on the server thread. World and entity access must follow Forge server-thread rules.

## Context

`RaidEventContext` exposes read-only state for the current raid instance:

| Method | Value |
| --- | --- |
| `getWorld()` | Server world |
| `getInstanceId()` | Raid instance UUID |
| `getEventId()` | Event definition ID |
| `getTriggerType()` | Trigger type used for this instance |
| `getCenter()` | Current center position |
| `getBiome()` | Center biome |
| `getTriggerPlayerId()` | Trigger player UUID, possibly `null` |
| `getDifficulty()` | World difficulty captured by the context |
| `getDimension()` | Dimension ID |
| `getOmenLevel()` | Event level from 0 to 255 |
| `getWave()` | Current wave; 0 before the first wave starts |
| `getActiveTicks()` | Active elapsed ticks |
| `getRemainingParticipants()` | Remaining participant count |
| `isVillage()` | Whether the current center meets the village condition |
| `getHeroes()` | Hero player UUIDs |

## Forge events

### `RaidEventRegistrationEvent`

Posted during definition loading. Other mods use it to register, replace, or remove raid definitions.

### `RaidParticipantEvent`

Posted after a raid mob successfully joins an instance. It provides:

```java
event.getEntity();
event.getContext();
event.isLeader();
```

Use it to attach capabilities, attributes, or other mod-owned runtime state to newly joined raid mobs.


# Waterlogging API and Integration

[简体中文](含水系统与开发者接入) | English

For **Farmer's Future Delight 1.4.7 / Minecraft Forge 1.12.2**.

FFD provides a public waterlogging API. Mod developers can implement a block interface or register an adapter for existing wet/dry states. Players and modpack authors can also allow additional blocks through configuration.

## Choose an integration method

| Goal | Method | Who persists the state? |
| --- | --- | --- |
| Give a block you develop native waterlogging support | Implement `IWaterloggableBlock` | Your mod saves and synchronizes the wet/dry state |
| Integrate existing wet/dry states without changing the block's class declaration | Register a `WaterloggedBlockApi.Adapter` | Your mod still persists the state; the adapter only identifies and converts it |
| Allow an additional block without changing code | Configure `waterloggingAdditionalBlocks` | FFD uses separate fluid storage when no native wet state exists |

## Player and modpack configuration

Edit the `features` category in `config/farmers_future_delight.cfg` under the game or server directory actually in use. This is a snippet inside that category; replace `examplemod:example_block` with a real block registry ID:

```cfg
S:waterloggingMode=AUTO
S:fluidloggingScope=WATER
S:waterloggingAdditionalBlocks <
    examplemod:example_block
>
```

- Enter one complete block registry ID per line. This list matches blocks and has no metadata or property-filter syntax.
- The additional list is empty by default. A listed block does not need to add its own `waterlogged` property.
- `WATER` permits only water. `ALL_FLUIDS` permits all placeable fluids; `WHITELIST` and `BLACKLIST` filter through `fluidloggingFluidList`.
- Fluid entries accept Forge fluid names, such as `water` and `lava`, or the complete registry ID of the corresponding fluid block.
- Fully restart the game or server after changes, and check client configuration in multiplayer. Validate existing models and special block behavior using the checklist below.

The additional block list and the fluid list serve different purposes: the former allows extra hosts, while the latter selects permitted fluids.

## Development dependency and public entry points

The public types ship with the FFD mod:

```java
import xy177.farmersfuturedelight.api.IWaterloggableBlock;
import xy177.farmersfuturedelight.api.WaterloggedBlockApi;
```

Use a development dependency with mappings compatible with your project, and install the corresponding FFD mod JAR at runtime. Do not copy or bundle these API classes into your own mod.

For an optional dependency, isolate direct references in a compatibility class and load it only after checking `Loader.isModLoaded("farmers_future_delight")`. A base block class that directly implements the interface itself depends on FFD; a runtime check alone does not remove that dependency.

## Method 1: implement the block interface

The interface has two methods:

```java
boolean isWaterloggedState(IBlockState state);
IBlockState setWaterloggedState(IBlockState state, boolean waterlogged);
```

The following members belong inside a block class implementing `IWaterloggableBlock`. This is a fragment, not a complete block implementation:

```java
public static final PropertyBool WATERLOGGED = PropertyBool.create("waterlogged");

@Override
public boolean isWaterloggedState(IBlockState state) {
    return state.getBlock() == this && state.getValue(WATERLOGGED);
}

@Override
public IBlockState setWaterloggedState(IBlockState state, boolean waterlogged) {
    return state.withProperty(WATERLOGGED, waterlogged);
}
```

You also need to:

1. Add the property to your `BlockStateContainer` and initialize a dry default state.
2. Persist and synchronize the wet/dry state reliably. Ordinary 1.12.2 metadata has only four bits; inspect existing orientation, age, and other state encoding before assigning a bit. If none is available, design another persistence mechanism.
3. Preserve existing direction, shape, and other properties when switching wet/dry states.
4. Handle an existing water source in your placement implementation and delegate fluid updates from the appropriate lifecycle callbacks.

**Adding a property named `waterlogged` does not complete integration.** FFD's injected universal property and a block's own property of the same name are different property instances and must not be mixed.

## Method 2: register an adapter

Use an adapter when the block already has persistable wet/dry states. This snippet assumes `myBlock` is the registered target block and `WATERLOGGED` is its existing boolean property; substitute the actual objects:

```java
WaterloggedBlockApi.registerAdapter(new WaterloggedBlockApi.Adapter() {
    @Override
    public boolean matches(IBlockState state) {
        return state.getBlock() == myBlock;
    }

    @Override
    public boolean isWaterlogged(IBlockState state) {
        return state.getValue(WATERLOGGED);
    }

    @Override
    public IBlockState withWaterlogged(IBlockState state, boolean waterlogged) {
        return state.withProperty(WATERLOGGED, waterlogged);
    }
});
```

Register after the block instance and configuration are available, before entering a world, with matching compatibility registrations on the client and server. To remove an adapter, retain its instance and call `unregisterAdapter(adapter)`.

An adapter does not create properties, allocate persistence bits, or implement lifecycle methods overridden by the target block. If several adapters match, the first registered match is used. A native `IWaterloggableBlock` implementation or FFD's universal property takes precedence over adapters.

Read or convert the target state directly inside adapter callbacks. Do not call back into the same API to resolve an adapter recursively.

## Query and set fluids

| Entry point | Purpose |
| --- | --- |
| `canBeWaterlogged(state)` | Checks whether an interface, universal property, or adapter can produce a wet state |
| `withWaterlogged(state, wet)` | Only returns a converted state; does not write to the world, record a fluid, or schedule updates. May return `null` if unsupported |
| `isWaterlogged(world, pos)` | Checks native wet state or separate storage; despite the name, this may represent a contained fluid other than water |
| `containsWater(world, pos)` | Checks for water at the position, including ordinary water blocks |
| `getContainedFluid(world, pos)` | Returns the fluid at the position, including ordinary fluid blocks, or `null` |
| `getFluidState(world, pos)` | Returns the corresponding fluid block state |
| `setContainedFluid(world, pos, state, fluid, flags)` | Tries to add a fluid to a dry host under the effective configuration, records it, schedules updates, and reports success |
| `restoreFluid(world, pos, state, flags)` | Replaces a host with its contained fluid for removal paths you handle yourself |

Separate storage may not appear in `IBlockState`. Prefer overloads taking `world, pos` when querying a real position. Likewise, `canBeWaterlogged(state)` alone does not fully account for the additional-block configuration list.

Example server-side write:

```java
if (!world.isRemote) {
    IBlockState current = world.getBlockState(pos);
    boolean changed = WaterloggedBlockApi.setContainedFluid(
            world, pos, current, FluidRegistry.WATER, 3);
}
```

Pass the current host state at the target position. The operation may fail if fluid is already present, the configuration rejects the fluid, or the host is unsupported. It does not check player permissions, consume a container, or process block drops for the caller; preserve those rules in custom interactions.

## Updates, removal, and rendering

| Place in your block's implementation | API |
| --- | --- |
| Schedule fluid updates after adding the block | `onBlockAdded(world, pos, block)` |
| Schedule fluid updates after neighbor changes | `onNeighborChanged(world, pos, block)` |
| Run fluid behavior during scheduled ticks | `updateTick(world, pos, state)` |
| Preserve fluid during custom removal | `restoreFluid(world, pos, state, flags)` |
| Supply fluid extended-render-state information | `extendedProperties()`, `getExtendedState(state, world, pos)` |
| Register an ordinary baked block model | `registerRenderedBlock(block)`, or `registerRenderedModel(model)` where needed |

Keep the block's existing callbacks. When delegating to the API from overridden callbacks, check that the block still exists and the state still belongs to it, so a prior removal is not accidentally reversed. Call `restoreFluid` while the host and contained-fluid record are still readable; do not clear the host first and then rely on this method to recover the fluid. Preserving fluid and processing drops are separate operations: `restoreFluid` does not replace the host's drop handling.

Register ordinary baked models on the client before model baking, for example during `ModelRegistryEvent`. Supply extended state through `ExtendedBlockState` and the API while preserving existing listed/unlisted properties. Contained-fluid rendering also needs the translucent layer; check blocks overriding `canRenderInLayer` or using special render paths separately.

In 1.4.7, normal chunk rendering delegates contained fluids to the shared fluid renderer for flow, textures, lighting, and water color. Do not hardcode water to blue or replace all host colors with water color. `registerWaterColorBlock` remains a public registration entry point, but does not replace the block's own color handling or integration for special models and renderers.

Direct model drawing, TESRs, custom renderers, and calls bypassing chunk rendering are not covered merely by ordinary baked-model registration.

## Coexistence with Fluidlogged API

- `waterloggingMode=AUTO`: FFD's universal waterlogging system defers when `fluidlogged_api` is installed.
- `DISABLED`: disables universal waterlogging.
- `ENABLED`: forces FFD's universal implementation on; it does not automatically resolve two systems handling the same block.

Native `IWaterloggableBlock` state recognition differs from the configuration-controlled universal adapter path. Disabling universal waterlogging does not mean all native wet states disappear. Actual fluid insertion remains subject to the effective fluid policy.

Registering an FFD adapter does not register it with Fluidlogged API or synchronize the two stores. Mods supporting both should handle each integration separately. [World migration](Fluidlogged-API-Migration) is a one-way import after removing Fluidlogged API, distinct from runtime API integration.

## Integration checklist

- Wet/dry transitions preserve all existing state; a full save and reload retains both the fluid and original host identity.
- Bucket insertion and extraction, Creative/Survival container behavior, and client/server state agree.
- Normal harvesting, support loss, custom removal, and explosions handle host drops and remaining fluid as intended.
- Scheduled ticks and neighbor changes update fluids without restoring a removed host.
- Check above/below-water views, still water, outward flow, host render layers, and custom resource packs.
- The mod loads without optional dependencies, and behaves correctly with Fluidlogged API installed under the selected system without storing the same fluid twice.

These are checks for integration authors, not a claim that FFD has validated every third-party block or renderer.

---

[Back to Home](Home-EN)

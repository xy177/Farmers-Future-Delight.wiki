# Custom Armor Trims

[简体中文](自定义盔甲纹饰) | English

For **Farmer's Future Delight 1.7.3 and later / Minecraft Forge 1.12.2**.

Use JSON or CraftTweaker to add armor trim patterns and materials. Both examples register a star pattern that uses paper as its template and a trim material that uses a prismarine shard. Choose one method to register a given set of IDs.

## Using JSON

Edit `config/farmers_future_delight/workstations/armor_trims.json` in your game or server directory. Add the definitions to `patterns` and `materials`.

```json
{
  "patterns": [
    {
      "id": "example:star",
      "template": "minecraft:paper",
      "translationKey": "trim_pattern.example.star",
      "humanoid": "example:textures/trims/entity/humanoid/star.png",
      "leggings": "example:textures/trims/entity/humanoid_leggings/star.png"
    }
  ],
  "materials": [
    {
      "id": "example:prismarine",
      "ingredient": "minecraft:prismarine_shard",
      "translationKey": "trim_material.example.prismarine",
      "color": "#61DD98",
      "palette": "example:textures/palettes/trim/prismarine.png"
    }
  ]
}
```

## Using CraftTweaker

Install CraftTweaker and save the following as `scripts/armor_trims.zs`.

```zenscript
import mods.farmersfuturedelight.ArmorTrims;

ArmorTrims.addPattern(
    "example:star", <minecraft:paper>, "trim_pattern.example.star",
    "example:textures/trims/entity/humanoid/star.png",
    "example:textures/trims/entity/humanoid_leggings/star.png"
);

ArmorTrims.addMaterial(
    "example:prismarine", <minecraft:prismarine_shard>,
    "trim_material.example.prismarine", 0x61DD98,
    "example:textures/palettes/trim/prismarine.png"
);
```

## Textures, Color, and Names

- `humanoid` is the pattern texture for helmets, chestplates, and boots. `leggings` is the texture for leggings. Use the base colors from `trim_base.png` to draw the pattern on both textures.
- `palette` sets the colors of the trim on the armor. Use the same dimensions and color positions as FFD's `textures/palettes/trim_base.png`. `color` sets the tooltip text color. Use `"#RRGGBB"` in JSON and `0xRRGGBB` in CraftTweaker.
- Put the PNGs in the corresponding paths under `assets/example/textures/` in your client resource pack. Add the display names for the `translationKey` entries to `assets/example/lang/en_us.lang`.

Enable the resource pack and restart. Put paper, a piece of armor, and a prismarine shard in the smithing table to preview and apply the trim. In multiplayer, use the same trim definitions on the client and server.

---

[Back to Home](Home-EN)

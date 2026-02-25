# Structure Teleport

[Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/)

Type ID: `frostedlib:structure_teleport`

## What does this action type do?

This action teleports the entity to a specified structure within the target dimension.

## What variables does this action type have?

|Field|Type|Default|Description|
|-----|----|-------|-----------|
|`structure_id`|[Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/)|_Required_|The ID of the structure to teleport to (e.g., `minecraft:swamp_hut`, `minecraft:village_plains`). Can also be a tag ID (e.g., `minecraft:village`).|
|`strict_structure`|[Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/)|`true`|If `true`, considers positions that are not within the precise bounding box of the structure as unviable. In other words, it makes sure that the player is actually placed within the structure and not just somewhere nearby. This is especially useful for underground structures like the `minecraft:stronghold`.|
|`target_dimension`|[Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/)|_Optional_|The dimension to search for the structure in. If not specified, uses the current dimension.|
|`chunk_search_radius`|[Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/)|`100`|The radius (in chunks) to search for the structure.|
|`scale_factor`|[Double](https://origins.readthedocs.io/en/latest/types/data_types/double/)|`1.0`|Scales the starting search position based on current coordinates. Useful for cross-dimensional travel.|
|`search_radius`|[Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/)|`32`|Radius (in blocks) to search for a safe landing spot.|
|`max_search_attempts`|[Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/)|`50`|The maximum number of attempts to find a safe position.|
|`target_height`|[String](https://origins.readthedocs.io/en/latest/types/data_types/string/)|`fixed`|The [height-finding strategy](https://github.com/FutureFrost/frostedlib/wiki/Target-Height-Strategies) used. Defaults to `fixed` for structure teleport to use the structure's Y-level.|
|`target_y`|[Double](https://origins.readthedocs.io/en/latest/types/data_types/double/)|_Optional_|Used if `target_height` is set to `fixed`. If not specified, uses the structure's natural Y-level.|
|`strict_height`|[Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/)|`false`|If `true`, the action fails when exact height requirements aren't met.|
|`liquids_safe`|[Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/)|`false`|If `true`, only liquids set by `liquid_condition` are considered safe. If `false`, only liquids set by `liquid_condition` are considered unsafe.|
|`liquid_condition`|[Fluid Condition Type](https://origins.readthedocs.io/en/latest/types/fluid_condition_types/)|_Optional_|The specific liquids that are considered safe or unsafe. Defaults to all liquids.|
|`generate_platform`|[Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/)|`false`|Whether to create a safe position via a platform when one cannot be found (when over liquids or in a void).|
|`force_platform`|[Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/)|`false`|If `true`, it will force a platform to be spawned even when not needed. Requires `generate_platform` to be set to `true`.|
|`platform_block`|[Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/)|`minecraft:obsidian`|The block to use for platform generation.|
|`platform_shape`|[String](https://origins.readthedocs.io/en/latest/types/data_types/string/)|`square`|The [shape](https://github.com/FutureFrost/frostedlib/wiki/Platform-Shapes) of the platform.|
|`platform_size`|[Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/)|`2`|The radius of the platform in blocks.|
|`random_offset`|[Double](https://origins.readthedocs.io/en/latest/types/data_types/double/)|`0.0`|The maximum random horizontal offset to apply to the destination.|
|`show_message`|[Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/)|`false`|If `true`, sends feedback messages to the player or logs information about the operation.|
|`error_message`|[String](https://origins.readthedocs.io/en/latest/types/data_types/string/)|_Optional_|Custom error message for when teleportation fails.|
|`on_error`|[Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/)|_Optional_|The action to execute if teleportation fails.|

## Basic Example

Teleports the entity to a plains village in the Overworld.

```json
"entity_action": {
    "type": "frostedlib:structure_teleport",
    "structure_id": "minecraft:village_plains",
    "target_dimension": "minecraft:overworld"
}
```

## Advanced Implementation

Teleports the entity directly to a Nether fortress, making sure that they are actually placed inside the structure. Notably, the action has more attempts, increasing the chance of successfully finding a valid position.

```json
{
    "type": "origins:active_self",
    "entity_action": {
        "type": "frostedlib:structure_teleport",
        "structure_id": "minecraft:fortress",
        "strict_structure": true,
        "target_dimension": "minecraft:the_nether",
        "search_radius": 64,
        "max_search_attempts": 256,
        "random_offset": 16
    },
    "cooldown": 20,
    "key": {
        "key": "key.origins.primary_active"
    }
}
```

#

[**← Back to Entity Action Types**](https://github.com/FutureFrost/frostedlib/wiki/Entity-Action-Types)
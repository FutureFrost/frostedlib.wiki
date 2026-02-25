# Biome Teleport

[Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/)

Type ID: `frostedlib:biome_teleport`

## What does this action type do?

This action teleports the entity to a specified biome within the target dimension. It searches for the requested biome within a configurable radius and teleports the entity to a safe position within that biome.

## What variables does this action type have?

|Field|Type|Default|Description|
|-----|----|-------|-----------|
|`biome_id`|[Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/)|_Required_|The ID of the biome to teleport to (e.g., `minecraft:plains`, `minecraft:jungle`).|
|`target_dimension`|[Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/)|_Optional_|The dimension to search for the biome in. If not specified, uses the current dimension.|
|`chunk_search_radius`|[Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/)|`6400`|The radius (in chunks) to search for the biome.|
|`scale_factor`|[Float](https://origins.readthedocs.io/en/latest/types/data_types/float/)|`1.0`|Scales the starting search position based on current coordinates. Useful for cross-dimensional travel.|
|`search_radius`|[Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/)|`32`|Radius (in blocks) to search for a safe landing spot.|
|`max_search_attempts`|[Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/)|`50`|The maximum number of attempts to find a safe position.|
|`target_height`|[String](https://origins.readthedocs.io/en/latest/types/data_types/string/)|`exposed`|The [height-finding strategy](https://github.com/FutureFrost/frostedlib/wiki/Target-Height-Strategies) used.|
|`target_y`|[Float](https://origins.readthedocs.io/en/latest/types/data_types/float/)|_Optional_|Used if `target_height` is set to `fixed`. If not specified, uses the current entity y-level instead.|
|`strict_height`|[Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/)|`false`|If `true`, the action fails when exact height requirements aren't met.|
|`liquids_safe`|[Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/)|`false`|If `true`, only liquids set by `liquid_condition` are considered safe. If `false`, only liquids set by `liquid_condition` are considered unsafe.|
|`liquid_condition`|[Fluid Condition Type](https://origins.readthedocs.io/en/latest/types/fluid_condition_types/)|_Optional_|The specific liquids that are considered safe or unsafe. Defaults to all liquids.|
|`generate_platform`|[Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/)|`false`|Whether to create a safe position via a platform when one cannot be found (when over liquids or in a void).|
|`force_platform`|[Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/)|`false`|If `true`, it will force a platform to be spawned even when not needed. Requires `generate_platform` to be set to `true`.|
|`platform_block`|[Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/)|`minecraft:obsidian`|The block to use for platform generation|
|`platform_shape`|[String](https://origins.readthedocs.io/en/latest/types/data_types/string/)|`square`|The [shape](https://github.com/FutureFrost/frostedlib/wiki/Platform-Shapes) of the platform.|
|`platform_size`|[Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/)|`2`|The radius of the platform in blocks.|
|`random_offset`|[Float](https://origins.readthedocs.io/en/latest/types/data_types/float/)|`0.0`|The maximum random horizontal offset to apply to the destination.|
|`show_message`|[Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/)|`false`|If `true`, sends feedback messages to the player or logs information about the operation.|
|`error_message`|[String](https://origins.readthedocs.io/en/latest/types/data_types/string/)|_Optional_|Custom error message for when teleportation fails.|
|`on_error`|[Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/)|_Optional_|The action to execute if teleportation fails.|

## Basic Example

Teleports the player to a desert biome.

```json
"entity_action": {
    "type": "frostedlib:biome_teleport",
    "biome_id": "minecraft:desert",
    "target_dimension": "minecraft:overworld"
}
```

## Advanced Implementation

When activated, if the entity is in the Overworld, they will be teleported to a basalt delta within The Nether. If a safe position cannot be found, even after attempting to place a platform, the entity will be told that a position could not be found.

```json
{
    "condition": {
        "type": "origins:dimension",
        "dimension": "minecraft:overworld"
    },
    "type": "origins:active_self",
    "entity_action": {
        "type": "frostedlib:biome_teleport",
        "biome_id": "minecraft:basalt_delta",
        "target_dimension": "minecraft:the_nether",
        "target_height": "unexposed",
        "strict_height": true,
        "generate_platform": true,
        "scale_factor": "0.125",
        "platform_shape": "safe_room",
        "on_error": {
            "type": "origins:execute_command",
            "command": "title @s actionbar [{\"text\":\"A safe position in a basalt delta could not be found.\",\"color\":\"dark_red\"}]"
        }
    },
    "cooldown": 20,
    "key": {
        "key": "key.origins.primary_active"
    }
}
```

#

[**← Back to Entity Action Types**](https://github.com/FutureFrost/frostedlib/wiki/Entity-Action-Types)
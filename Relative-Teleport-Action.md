# Relative Teleport

[Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/)

Type ID: `frostedlib:relative_teleport`

## What does this action type do?

This action teleports an entity to a position relative to its current location, optionally across dimensions. The new position is calculated by scaling the entity's current coordinates by a scale factor. This is particularly useful for cross-dimensional teleportation, where coordinates may need to be scaled.

## What variables does this action type have?

|Field|Type|Default|Description|
|-----|----|-------|-----------|
|`target_dimension`|[Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/)|_Optional_|The dimension to search for the biome in. If not specified, uses the current dimension.|
|`scale_factor`|[Double](https://origins.readthedocs.io/en/latest/types/data_types/double/)|`1.0`|Scales the starting search position based on current coordinates. Useful for cross-dimensional travel.|
|`search_radius`|[Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/)|`32`|Radius (in blocks) to search for a safe landing spot.|
|`max_search_attempts`|[Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/)|`50`|The maximum number of attempts to find a safe position.|
|`target_height`|[String](https://origins.readthedocs.io/en/latest/types/data_types/string/)|`exposed`|The [height-finding strategy](https://github.com/FutureFrost/frostedlib/wiki/Target-Height-Strategies) used.|
|`target_y`|[Double](https://origins.readthedocs.io/en/latest/types/data_types/double/)|_Optional_|Used if `target_height` is set to fixed. If not specified, uses the current entity y-level instead.|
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

Teleports the player to the Nether at the proper scaled coordinates.

```json
"entity_action": {
    "type": "frostedlib:relative_teleport",
    "target_dimension": "minecraft:the_nether",
    "scale_factor": 0.125,
    "target_height": "unexposed",
    "strict_height": true
}
```

## Advanced Implementation

Teleports the entity back and forth between The Nether and the Overworld at the proper scale.

```json
{
    "condition": {
        "type": "origins:or",
        "conditions": [
            {
                "type": "origins:dimension",
                "dimension": "minecraft:the_nether"
            },
            {
                "type": "origins:dimension",
                "dimension": "minecraft:overworld"
            }
        ]
    },
    "type": "origins:active_self",
    "entity_action": {
        "type": "origins:if_else",
        "condition": {
            "type": "origins:dimension",
            "dimension": "minecraft:the_nether"
        },
        "if_action": {
            "type": "frostedlib:relative_teleport",
            "target_dimension": "minecraft:overworld",
            "scale_factor": 8,
            "target_height": "exposed",
            "generate_platform": true,
            "platform_block": "minecraft:oak_planks",
            "platform_shape": "circle",
            "strict_height": true
        },
        "else_action": {
            "type": "frostedlib:relative_teleport",
            "target_dimension": "minecraft:the_nether",
            "scale_factor": 0.125,
            "target_height": "unexposed",
            "generate_platform": true,
            "platform_block": "minecraft:obsidian",
            "platform_shape": "circle",
            "strict_height": true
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
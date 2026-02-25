# Fixed Teleport

[Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/)

Type ID: `frostedlib:fixed_teleport`

## What does this action type do?

This action searches for the nearest safe position to a specified set of coordinates.

## What variables does this action type have?

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `target_x` | [Double](https://origins.readthedocs.io/en/latest/types/data_types/double/) | *Required* | The X-coordinate to teleport to. |
| `target_y` | [Double](https://origins.readthedocs.io/en/latest/types/data_types/double/) | `64.0` | The Y-coordinate to teleport to.|
| `target_z` | [Double](https://origins.readthedocs.io/en/latest/types/data_types/double/) | *Required* | The Z-coordinate to teleport to. |
| `target_height` | [String](https://origins.readthedocs.io/en/latest/types/data_types/string/) | `fixed` | The [height-finding strategy](https://github.com/FutureFrost/frostedlib/wiki/Target-Height-Strategies) used.|
| `target_dimension` | [Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/) | *Optional* | The dimension to teleport to. If not specified, uses the current dimension. |
| `search_radius` | [Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/) | `32` | Radius (in blocks) to search for a safe landing spot around the target coordinates. |
| `max_search_attempts` | [Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/) | `50` | The maximum number of attempts to find a safe position. |
| `strict_height` | [Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/) | `false` | If `true`, the action fails when exact height requirements aren't met. |
| `liquids_safe` | [Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/) | `false` | If `true`, only liquids set by `liquid_condition` are considered safe. If `false`, only liquids set by `liquid_condition` are considered unsafe. |
| `liquid_condition` | [Fluid Condition Type](https://origins.readthedocs.io/en/latest/types/fluid_condition_types/) | *Optional* | The specific liquids that are considered safe or unsafe. Defaults to all liquids. |
| `generate_platform` | [Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/) | `false` | Whether to create a safe position via a platform when one cannot be found (when over liquids or in a void). |
|`force_platform`|[Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/)|`false`|If `true`, it will force a platform to be spawned even when not needed. Requires `generate_platform` to be set to `true`.|
| `platform_block` | [Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/) | `minecraft:obsidian` | The block to use for platform generation. |
| `platform_shape` | [String](https://origins.readthedocs.io/en/latest/types/data_types/string/) | `square` | The [shape](https://github.com/FutureFrost/frostedlib/wiki/Platform-Shapes) of the platform. |
| `platform_size` | [Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/) | `2` | The radius of the platform in blocks. |
| `random_offset` | [Double](https://origins.readthedocs.io/en/latest/types/data_types/double/) | `0.0` | The maximum random horizontal offset to apply to the destination. |
| `show_message` | [Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/) | `false` | If `true`, sends feedback messages to the player or logs information about the operation. |
| `error_message` | [String](https://origins.readthedocs.io/en/latest/types/data_types/string/) | *Optional* | Custom error message for when teleportation fails. |
| `on_error` | [Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/) | *Optional* | The action to execute if teleportation fails. |

## Basic Example

Teleports the entity somewhere around the exit portal in The End.

```json
"entity_action": {
    "type": "frostedlib:fixed_teleport",
    "target_x": 0,
    "target_y": 64,
    "target_z": 0,
    "target_dimension": "minecraft:the_end",
    "random_offset": 16
}
```

## Advanced Implementation

I can't really think of a more advanced use case for this one, to be honest.

#

[**← Back to Entity Action Types**](https://github.com/FutureFrost/frostedlib/wiki/Entity-Action-Types)
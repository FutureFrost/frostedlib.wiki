# Action At Position

[Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/)

Type ID: `frostedlib:action_at_pos`

## What does this action type do?

References a position ID, then executes a specified action at that location. This allows you to perform actions as if the entity were at a saved location.

## Use with caution!

This action type is pretty experimental. Most actions will break under it. The specific way the action works is that the entity is technically teleported to the location, performs the action they were told to do, and then is placed back where they were, as they were.

So if, for some unknown reason, you were to run a command at that location that teleports the player somewhere, when the player is placed back at the original location, it will overwrite that command's effect. As well as that, if you were to have the action at that position be delayed, the delay will cause the action under the delay to then be done back at the original position.

While it breaks doing things like that, it is still incredibly useful for doing something like spawning particles at a saved position. Also of note is that this action specifically does not work across dimensions, so if the saved position is in the overworld while you are in the nether, the action will incorrectly be done at the overworld coordinates, but in the nether.

It should also be used with caution from the perspective of the performance impact this may cause.

## What variables does this action type have?

|Field|Type|Default|Description|
|-----|----|-------|-----------|
|`action`|[Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/)|_Required_|The action to execute from the target position.|
|`target_id`|[String](https://origins.readthedocs.io/en/latest/types/data_types/string/)|_Required_|The identifier of the saved position you intend to run the action at.|
|`position_offset`|[Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/)|`true`|If `true`, the action will be performed at the coordinates of the saved position. If `false`, the coordinates remain unchanged.|
|`rotation_offset`|[Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/)|`true`|If `true`, the action will be performed with the rotation of the saved position. If `false`, the rotation remains unchanged.|

## Basic Example

Creates an explosion at the position saved to the ID `explode`.

```json
"entity_action": {
    "type": "frostedlib:action_at_pos",
    "action": {
        "type": "origins:explode",
        "destruction_type": "break",
        "damage_self": false
    },
    "target_id": "explode"
}
```

## Advanced Implementation

Creates particles at the saved position `particles` when in the same dimension as the saved position.

```json
{
    "condition": {
        "type": "frostedlib:has_position",
        "position_id": "particles",
        "check_dimension": true
    },
    "type": "origins:action_over_time",
    "interval": 20,
    "entity_action": {
        "type": "frostedlib:action_at_pos",
        "action": {
            "type": "origins:execute_command",
            "command": "particle enchant ~ ~ ~ 0.1 0.1 0.1 1 5"
        },
        "target_id": "particles"
    }
}
```

# 

[**← Back to Entity Action Types**](https://github.com/FutureFrost/frostedlib/wiki/Entity-Action-Types)
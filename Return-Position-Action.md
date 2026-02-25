# Return Position

[Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/)

Type ID: `frostedlib:return_pos`

## What does this action type do?

Teleports an entity to a previously saved position identified by a specific ID. If the position doesn't exist, it executes a failsafe that can be customized.

## What variables does this action type have?

|Field|Type|Default|Description|
|-----|----|-------|-----------|
|`position_id`|[String](https://origins.readthedocs.io/en/latest/types/data_types/string/)|_Required_|The identifier of the saved position to return to.|
|`failsafe`|[Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/)|`frostedlib:fake_respawn`|An optional custom action to execute when the requested position is not found.|
|`show_message`|[Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/)|`false`|If `true`, sends feedback messages to the player or logs information about the operation.|

## Basic Example

Returns the player to their saved `home` position.

```json
"entity_action": {
    "type": "frostedlib:return_pos",
    "position_id": "home"
}
```

## Advanced Implementation

Teleports the entity back to their `return_pylon` position. If the `return_pylon` is not set, the entity will be notified that their return pylon has not been placed.

```json
{
    "type": "origins:active_self",
    "entity_action": {
        "type": "frostedlib:return_pos",
        "position_id": "return_pylon",
        "failsafe": {
            "type": "origins:and",
            "actions": [
                {
                    "type": "origins:play_sound",
                    "sound": "block.dispenser.fail",
                    "volume": 0.5,
                    "pitch": 1
                },
                {
                    "type": "origins:execute_command",
                    "command": "title @s actionbar [{\"text\":\"Your return pylon has not been placed.\",\"color\":\"dark_red\"}]"
                }
            ]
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
# Save Position

[Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/)

Type ID: `frostedlib:save_pos`

## What does this action type do?

Saves the current position data of an entity under a specified ID for later reference.

## What variables does this action type have?

|Field|Type|Default|Description|
|-----|----|-------|-----------|
|`position_id`|[String](https://origins.readthedocs.io/en/latest/types/data_types/string/)|_Required_|The identifier under which to save the current position.|
|`show_message`|[Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/)|`false`|If `true`, sends feedback messages to the player or logs information about the operation.|

## Basic Example

Saves the entity's current position under the identifier `home`.

```json
"entity_action": {
    "type": "frostedlib:save_pos",
    "position_id": "home"
}
```

## Advanced Implementation

Saves the entity's position under `recall` and then teleports them back to it after ten seconds.

```json
{
    "type": "origins:active_self",
    "entity_action": {
        "type": "origins:and",
        "actions": [
            {
                "type": "frostedlib:save_pos",
                "position_id": "recall"
            },
            {
                "type": "origins:delay",
                "action": {
                    "type": "frostedlib:return_pos",
                    "position_id": "recall"
                },
                "ticks": 200
            }
        ]
    },
    "cooldown": 400,
    "key": {
        "key": "key.origins.primary_active"
    }
}
```

# 

[**← Back to Entity Action Types**](https://github.com/FutureFrost/frostedlib/wiki/Entity-Action-Types)
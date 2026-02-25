# Remove Position

[Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/)

Type ID: `frostedlib:remove_pos`

## What does this action type do? 

Removes a saved position from an entity's stored position data. This action allows you to delete previously saved positions, which, for instance, ensures an entity cannot reuse a position after teleporting to it.

## What variables does this action type have?

|Field|Type|Default|Description|
|-----|----|-------|-----------|
|`position_id`|[String](https://origins.readthedocs.io/en/latest/types/data_types/string/)|_Required_|The identifier of the saved position to remove.|
|`show_message`|[Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/)|`false`|If `true`, sends feedback messages to the player or logs information about the operation.|

## Basic Example

Removes the saved position with ID `home`.

```json
"entity_action": {
    "type": "frostedlib:remove_pos",
    "position_id": "home"
}
```

## Advanced Implementation

If the entity has the saved position `tp_back`, they will be teleported to it, and then the position will be deleted so they cannot teleport to it again without somehow setting a new `tp_back` position.

```json
{
    "condition": {
        "type": "frostedlib:has_position",
        "position_id": "tp_back"
    },
    "type": "origins:active_self",
    "entity_action": {
        "type": "origins:and",
        "actions": [
            {
                "type": "frostedlib:return_pos",
                "position_id": "tp_back"
            },
            {
                "type": "frostedlib:remove_pos",
                "position_id": "tp_back"
            }
        ]
    },
    "cooldown": 20,
    "key": {
        "key": "key.origins.primary_active"
    }
}
```

# 

[**← Back to Entity Action Types**](https://github.com/FutureFrost/frostedlib/wiki/Entity-Action-Types)
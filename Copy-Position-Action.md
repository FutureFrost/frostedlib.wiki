# Copy Position

[Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/)

Type ID: `frostedlib:copy_pos`

## What does this action type do?

Copies a saved position's data to another within an entity's stored position data. This action allows you to duplicate existing position entries, making them accessible under a different identifier. 

## What variables does this action type have?

|Field|Type|Default|Description|
|-----|----|-------|-----------|
|`source_id`|[String](https://origins.readthedocs.io/en/latest/types/data_types/string/)|_Required_|The identifier of the existing position to copy from.|
|`target_id`|[String](https://origins.readthedocs.io/en/latest/types/data_types/string/)|_Required_|The identifier to save the copied position data under.|
|`overwrite`|[Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/)|`true`|If `true`, overwrites any existing data at the target ID. If `false`, fails silently when the target ID already exists.|
|`show_message`|[Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/)|`false`|If `true`, sends feedback messages to the player or logs information about the operation.|

## Basic Example

Copies the position data from `home` to `home_backup`,

```json
"entity_action": {
    "type": "frostedlib:copy_pos",
    "source_id": "home",
    "target_id": "home_backup"
}
```

## Advanced Implementation

Stores a history of positions from the past 3 seconds.

```json
{
    "type": "origins:action_over_time",
    "interval": 20,
    "entity_action": {
        "type": "origins:and",
        "actions": [
            {
                "type": "origins:if_else",
                "condition": {
                    "type": "frostedlib:has_position",
                    "position_id": "history_2"
                },
                "if_action": {
                    "type": "frostedlib:copy_pos",
                    "source_id": "history_2",
                    "target_id": "history_3"
                },
                "else_action": {
                    "type": "origins:nothing"
                }
            },
            {
                "type": "origins:if_else",
                "condition": {
                    "type": "frostedlib:has_position",
                    "position_id": "history_1"
                },
                "if_action": {
                    "type": "frostedlib:copy_pos",
                    "source_id": "history_1",
                    "target_id": "history_2"
                },
                "else_action": {
                    "type": "origins:nothing"
                }
            },
            {
                "type": "origins:if_else",
                "condition": {
                    "type": "frostedlib:has_position",
                    "position_id": "history_0"
                },
                "if_action": {
                    "type": "frostedlib:copy_pos",
                    "source_id": "history_0",
                    "target_id": "history_1"
                },
                "else_action": {
                    "type": "origins:nothing"
                }
            },
            {
                "type": "frostedlib:save_pos",
                "position_id": "history_0"
            }
        ]
    }
}
```

# 

[**← Back to Entity Action Types**](https://github.com/FutureFrost/frostedlib/wiki/Entity-Action-Types)
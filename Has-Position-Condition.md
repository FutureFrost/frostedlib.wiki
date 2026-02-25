# Has Position

[Entity Condition Type](https://origins.readthedocs.io/en/latest/types/entity_condition_types/)

Type ID: `frostedlib:has_position`

## What does this condition do?

This condition checks if the entity has a position saved to a specified ID. If they do, it passes as true. Additionally, the developer can specify whether they want the condition to check if the dimension is valid, meaning it checks if the saved position is in the same dimension, or a specific dimension if specified.

## What variables does this condition have?

|Field|Type|Default|Description|
|-----|----|-------|-----------|
|`position_id`|[String](https://origins.readthedocs.io/en/latest/types/data_types/string/)|_Required_|The ID that is checked to determine if a position is saved to that entity.|
|`check_dimension`|[Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/)|`false`|Whether or not to check if the dimension matches the `target_dimension`.|
|`target_dimension`|[Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/)|_Optional_|The dimension to compare against the saved position. If not specified and `check_dimension` is true, compares with the entity's current dimension.|

## Basic Example

Checks if the entity has a position with the ID `nether_position`.

```json
"condition": {
        "type": "frostedlib:has_position",
        "position_id": "nether_position"
    }
```

## Advanced Implementation

Teleports the entity to their `nether_position` if they are in the nether.

```json
{
    "condition": {
        "type": "frostedlib:has_position",
        "position_id": "nether_position",
        "check_dimension": true
    },
    "type": "origins:active_self",
    "entity_action": {
        "type": "frostedlib:return_pos",
        "position_id": "nether_position"
    },
    "cooldown": 20,
    "key": {
        "key": "key.origins.primary_active"
    }
}
```

# 

[**← Back to Entity Condition Types**](https://github.com/FutureFrost/frostedlib/wiki/Entity-Condition-Types)
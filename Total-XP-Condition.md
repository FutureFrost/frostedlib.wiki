# Total XP

[Entity Condition Type](https://origins.readthedocs.io/en/latest/types/entity_condition_types/)

Type ID: `frostedlib:total_xp`

## What does this condition do?

This condition calculates the total experience points of a player. This calculated total can then be compared against a specified value in specified ways.

## What variables does this condition have?

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| comparison | [Comparison](https://origins.readthedocs.io/en/latest/types/data_types/comparison/) | _Required_ | Determines how the total experience points of the player should be compared to the specified value. |
| compare_to | [Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/) | _Required_ | The value against which the total experience points of the player will be compared. |

## Basic Example

Checks if the player has more than 100 total experience points.

```json
"condition": {
    "type": "frostedlib:total_xp",
    "comparison": ">",
    "compare_to": 100
}
```

## Advanced Implementation

Upon using the primary key, it checks if the player has at least 10 experience points. If the player has enough experience, an explosion is created and 10 experience points are deducted from the player.

```json
{
    "condition": {
        "type": "frostedlib:total_xp",
        "comparison": ">=",
        "compare_to": 10
    },
    "type": "origins:active_self",
    "entity_action": {
        "type": "origins:and",
        "actions": [
            {
                "type": "origins:explode",
                "power": 5,
                "destruction_type": "break",
                "damage_self": false
            },
            {
                "type": "origins:execute_command",
                "command": "experience add @s -10"
            }
        ]
    },
    "cooldown": 20,
    "hud_render": {
        "should_render": false
    },
    "key": {
        "key": "key.origins.primary_active"
    }
}
```

# 

**[← Back to Entity Condition Types](https://github.com/FutureFrost/frostedlib/wiki/Entity-Condition-Types)**
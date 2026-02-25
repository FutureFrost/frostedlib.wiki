# Fake Respawn

[Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/)

Type ID: `frostedlib:fake_respawn`

## What does this action type do?

Teleports an entity to a respawn location, imitating the behavior of a player respawning after death. For players, this action can prioritize their set spawn point or simply teleport them to the world spawn. For non-player entities, it always teleports to the world spawn.

## What variables does this action type have?

| Field | Type | Default | Description |
|-------|------|---------|-------------|
|`prioritize_set_spawn`|[Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/)|`true`|If `true` and the entity is a player, attempts to teleport to the player's set spawn point first. Validates that beds are intact and respawn anchors are charged before teleporting. Falls back to world spawn if the set spawn is invalid. If `false`, always teleports directly to world spawn.|
|`show_message`|[Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/)|`false`|If `true`, sends feedback messages to the player or logs information about the operation.|

## Basic Example

Teleports the entity to the world spawn.

```json
"entity_action": {
    "type": "frostedlib:fake_respawn",
    "prioritize_set_spawn": false
}
```

## Advanced Example

Upon dying, the entity is teleported to their spawn point, except they technically didn't die, so they maintain their items and levels. Essentially, this imitates keep inventory for the entity with the power.

```json
{
    "type": "origins:prevent_death",
    "entity_action": {
        "type": "origins:and",
        "actions": [
            {
                "type": "origins:heal",
                "amount": 20
            },
            {
                "type": "frostedlib:fake_respawn"
            }
        ]
    }
}
```

#

[**← Back to Entity Action Types**](https://github.com/FutureFrost/frostedlib/wiki/Entity-Action-Types)
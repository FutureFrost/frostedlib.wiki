# Provoke Entity

[Bi-entity Action Type](https://origins.readthedocs.io/en/latest/types/bientity_action_types/)

Type ID: `frostedlib:provoke_entity`

## What does this action type do?

The action operates on a pair of entities: the actor (the one running the power) and the target (the entity being acted upon). It can record the actor as the target's attacker and/or make mobs actively target the actor. For this action to have any effect, both entities must be living entities. Non-living entities (such as items, boats, or projectiles) are ignored.

## What variables does this action type have?

| Field | Type | Default | Description |
|-------|------|---------|-------------|
|`set_attacker`|[Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/)|`true`|If `true`, records the actor as the target's attacker. This is the equivalent of the target being hit by the actor, and affects things like aggro and panic.|
|`set_target`|[Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/)|`true`|If `true`, and the target is a mob, makes the mob actively pursue and attack the actor, even if the mob would not normally have detected the actor.|

## Basic Example

With both fields defaulting to `true`, this records the actor as the attacker and makes mob targets actively pursue the actor.

```json
"bientity_action": {
    "type": "frostedlib:provoke_entity"
}
```

## Advanced Example

All living entities within a 16-block radius are regularly provoked as though the actor attacked them. This will make entities like sheep panic and flee the player, but hostiles will behave relatively normally in their pursuit of the player. Notably, this would also trigger entities like zombified piglins to attack the player.

```json
{
    "type": "origins:action_over_time",
    "interval": 20,
    "entity_action": {
        "type": "origins:area_of_effect",
        "radius": 16,
        "bientity_action": {
            "type": "frostedlib:provoke_entity",
            "set_target": false
        }
    }
}
```

#

[**← Back to Bi-entity Action Types**](https://github.com/FutureFrost/frostedlib/wiki/Bi%E2%80%90entity-Action-Types)
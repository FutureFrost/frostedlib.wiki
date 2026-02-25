# What are target heights?

Target heights are used by the [teleportation entity action types](https://github.com/FutureFrost/frostedlib/wiki/Entity-Action-Types#teleportation) that this mod adds. Each target height serves a different purpose.

# What are the target heights that can be used?

- `exposed`
  - Finds a position exposed to the sky, meaning there are no opaque blocks above it.
- `unexposed`
  - Finds a position not exposed to the sky, meaning at least one opaque block is above it. Notably, this method tends to place the entity towards the bottom of the world.
- `relative`
  - Finds a position as close to the entity's current height as possible.
- `fixed`
  - Finds a position as close to a specified height as possible. The specified height can be set using `target_y`.

#

[**← Back to Home**](https://github.com/FutureFrost/frostedlib/wiki)
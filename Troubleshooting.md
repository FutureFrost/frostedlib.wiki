## So, you've encountered an error. What now?

Some errors are inevitable; others are a little more significant. Below is a more in-depth description of what the most common errors mean.

## Common errors and their meanings

- `VALIDATION_ERROR`

  - Meaning: The teleport configuration or parameters are invalid.
  - Triggered when: Required parameters are missing or invalid (like missing `structure_id` or `biome_id`), or when validation checks fail in the teleport actions.

- `BIOME_NOT_FOUND`

  - Meaning: The target biome could not be located.
  - Triggered when: The biome teleport searches for a specified biome but cannot find it within the search radius in the target dimension.

- `STRUCTURE_NOT_FOUND`

  - Meaning: The target structure could not be located.
  - Triggered when: The structure teleport searches for a specified structure but cannot find it within the search radius. This can happen if the structure doesn't exist in the dimension or hasn't generated yet.

- `NO_SAFE_POSITION`

  - Meaning: No safe location could be found to teleport the entity.
  - Triggered when: The action fails to find a valid, safe position after checking all criteria (solid ground, no unsafe liquids, etc.). This is the final fallback error after all position attempts fail.

- `DIMENSION_NOT_FOUND`

  - Meaning: The target dimension is not accessible or doesn't exist.
  - Triggered when: The specified target dimension cannot be found on the server (not loaded, doesn't exist, etc.).

- `TELEPORT_FAILED`

  - Meaning: The actual teleportation operation failed.
  - Triggered when: After finding a valid position, the game fails to move the entity to that location. This could be due to server-side issues or entity-specific restrictions.

#

[**← Back to Home**](https://github.com/FutureFrost/frostedlib/wiki)
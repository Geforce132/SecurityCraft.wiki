The portable radar will send the owner a chat message whenever a player is inside of the radar's detection radius (modifiable in the config file). You can name the portable radar by rightclicking on it with a named name-tag.

## Recipe

![Recipe](resources/portable_radar.png)

## Universal Block Modifier Options

- Search radius: The radius the radar searches in.
- Search delay: The rate at which the radar searches at. sec.
- Repeat message: Should the radar repeat the message as long as someone is in its radius?
- Disabled: Should this block be disabled, making it no longer work until it is enabled again?
- Ignore Owner: Should this block ignore its owner, meaning any functionality it has will not work for the owner?

## Accepted Modules

- Adding a redstone module to a portable radar will cause the radar to emit a redstone signal whenever a player is within range.
- Adding an allowlist module to a portable radar will remove listed players from the radar's search.

## Properties

- Ownable: This block is resistant to explosions, and can only be broken by the player who placed it down using the Universal Block Remover.

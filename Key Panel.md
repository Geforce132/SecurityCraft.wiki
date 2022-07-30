The key panel can be placed down for a smaller, waterloggable version of the keypad. It is also used in the crafting recipes of keypads, password-protected chests, and password-protected furnaces.

## Recipe

![Recipe](resources/key_panel.png)

## Universal Block Modifier Options

- Is always active: Should the key panel remain active and unlocked?
- Message: Does this key panel send a message upon activation (when using allowlist/denylist modules)?
- Signal length: How long should the redstone signal upon successful activation be? (In ticks, 20 ticks = 1 second)
- Disabled: Should this block be disabled, making it no longer work until it is enabled again?

## Accepted Modules

- Adding an allowlist module to a key panel  will allow listed players to use the block without knowing the code.
- Adding a denylist module to a key panel will ban listed players from interacting with the block.

## Properties

- Ownable: This block is resistant to explosions, and can only be broken by the player who placed it down using the Universal Block Remover.
- Password protected: This block can only be used if a password set by the owner is correctly entered.
- Lockable: This block can be locked with a Sonic Security System.

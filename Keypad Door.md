The Keypad Door acts like a Keypad combined with a Reinforced Iron Door, where a code has to be inserted in order to open the door.

## Recipe

![Recipe](resources/keypad_door.png)

## Universal Block Modifier Options

- Message: Does this keypad door send a message upon activation (when using allowlist/denylist modules)?
- Signal length: How long should the door stay open? (In Ticks, 20 ticks = 1 second. Set to 0 to have the door stay open)
- Disabled: Should this block be disabled, making it no longer work until it is enabled again?
- Cooldown: How long can players not enter a passcode after an incorrect code has been entered? (In Ticks, 20 ticks = 1 second; requires Smart Module)

## Accepted Modules

- Adding an allowlist module to a keypad door will allow listed players to use the block without knowing the code.
- Adding a denylist module to a keypad door will ban listed players from interacting with the block.
- Adding a smart module to a block that requires a passcode will result in a cooldown being applied after an incorrect code has been entered. During that time, no new code can be entered.
- Adding a harming module to a block that requires a passcode will result in the player getting damaged, if they enter an incorrect code.

## Properties

- Ownable: This block is resistant to explosions, and can only be broken by the player who placed it down using the Universal Block Remover.
- Password protected: This block can only be used if a password set by the owner is correctly entered.
- Lockable: This block can be locked with a Sonic Security System.

The Display Case can display one item, similar to a vanilla item frame, although the item cannot be rotated. Opening the case requires inserting a passcode, just like the Keypad and other similar blocks do. Once open, an item can be inserted by rightclicking the case with the item. To retrieve the item, sneak-rightclick the case. To close the case, rightclick it with an empty hand. While the case is open, anyone can interact with it. The glow variant glows in the dark, akin to vanilla's glow item frames.

## Recipe

![Recipe](resources/display_cases.gif)

## Universal Block Modifier Options

- Does this block send a message upon activation when the player is added to the allowlist? (Default of No)
- Does this block send a message upon activation when the player is added to the denylist? (Default of Yes)
- Should this block be disabled, making it no longer work until it is enabled again? (Default of No)
- How long can players not enter a passcode after an incorrect code has been entered? (In Ticks, 20 ticks = 1 second; requires Smart Module) (Default of 100, with a range from 20 to 400)

## Accepted Modules

- Adding an allowlist module to a display case will allow listed players to open it without knowing the code.
- Adding a denylist module to a display case will ban listed players from interacting with the block.
- Adding a smart module to a block that requires a passcode will result in a cooldown being applied after an incorrect code has been entered. During that time, no new code can be entered.
- Adding a harming module to a block that requires a passcode will result in the player getting damaged, if they enter an incorrect code.

## Properties

- Ownable: This block is resistant to explosions, and can only be broken by the player who placed it down using the Universal Block Remover.
- Passcode protected: This block can only be used if a passcode set by the owner is correctly entered.
- Lockable: This block can be locked with a Sonic Security System.

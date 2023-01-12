The password-protected chest is equipped with a password locking system. Whenever the password is entered correctly, the chest's inventory will open.

## Recipe

Place down a Chest and rightclick it with a Key Panel.

## Universal Block Modifier Options

- Message: Does this chest send a message upon activation (when using allowlist/denylist modules)?
- Cooldown: How long can players not enter a passcode after an incorrect code has been entered? (In Ticks, 20 ticks = 1 second; requires Smart Module)

## Accepted Modules

- Adding an allowlist module to a Password-protected Chest will allow players to open it without knowing the code. Additionally, Reinforced Hoppers owned by listed players can extract items from the chest.
- Adding a denylist module to a Password-protected Chest will ban listed players from interacting with the block.
- Adding a redstone module to a Password-protected Chest will make the chest output a redstone signal while being open, with a strength depending on how many players are simultaneously looking into the chest.
- Adding a smart module to a block that requires a passcode will result in a cooldown being applied after an incorrect code has been entered. During that time, no new code can be entered.
- Adding a harming module to a block that requires a passcode will result in the player getting damaged, if they enter an incorrect code.

## Properties

- Ownable: This block is resistant to explosions, and can only be broken by the player who placed it down using the Universal Block Remover.
- Password protected: This block can only be used if a password set by the owner is correctly entered.
- Lockable: This block can be locked with a Sonic Security System.

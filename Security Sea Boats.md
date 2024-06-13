The security sea boat is a chest boat with a Passcode-protected Chest. Anyone who has the correct code can open the chest, but only the owner can break the boat. The boat is immune to any damage, even lava. While it is able to swim on lava, it is very slow and the passenger will take damage.

## Recipe

![Recipe](resources/security_sea_boats.gif)

## Universal Block Modifier Options

- Does a message get sent upon activation when the player is added to the allowlist? (Default of No)
- Does a message get sent upon activation when the player is added to the denylist? (Default of Yes)
- How long can players not enter a passcode after an incorrect code has been entered? (In Ticks, 20 ticks = 1 second; requires Smart Module) (Default of 100, with a range from 20 to 400)

## Accepted Modules

- Adding an allowlist module to a Security Sea Boat will allow players to get into the boat, as well as open the chest without knowing the code. Additionally, Reinforced Hoppers owned by listed players can extract items from the chest.
- Adding a denylist module to a Security Sea Boat will ban listed players from interacting with the boat.
- Adding a smart module to a Security Sea Boat will result in a cooldown being applied after an incorrect code has been entered. During that time, no new code can be entered.
- Adding a harming module to a Security Sea Boat will result in the player getting damaged, if they enter an incorrect code.

## Properties

- Ownable: This is resistant to explosions, and can only be broken by the player who placed it down using the Universal Block Remover.
- Passcode protected: This can only be used if a passcode set by the owner is correctly entered.

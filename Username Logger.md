The username logger will log any player's name within 3 blocks when it is powered by redstone.

## Recipe

![Recipe](resources/username_logger.png)

## Universal Block Modifier Options

- The range in blocks in which the username logger searches for players. (Default of 3, with a range from 1 to 20)
- Should this block be disabled, making it no longer work until it is enabled again? (Default of No)
- Should this block ignore its owner, meaning any functionality it has will not work for the owner? (Default of Yes)
- Should this block ignore players and entities that are invisible? (Default of No)
- How many seconds have to pass until the same player can be logged again. (Default of 1, with a range from 1 to 120)

## Accepted Modules

- Adding a disguise module to a block will cause the texture & model of it to change to the texture & model of the block that is added to the disguise module.
- Adding an allowlist module to a Username Logger will prevent the listed players from being logged, as well as allow them to access the list of logged players.
- Adding a smart module to a Username Logger will prevent the block from creating multiple entries for the same player by updating existing entries instead.

## Properties

- Ownable: This is resistant to explosions, and can only be broken by the player who placed it down.
- Lockable: This block can be locked with a Sonic Security System.

The Secure Redstone Interface provides a way to wirelessly transmit redstone signals across up to 64 blocks. The interface can be in either sender or receiver mode. The sender will send out the highest redstone signal it finds to all the receivers in its range. The receiver will output the highest signal it gets from all senders. Senders and receivers which have different frequencies or are owned by different players cannot communicate with each other. If a signal is supposed to be transmitted further than 64 blocks, a sender with a different frequency can be placed next to the receiver.

## Recipe

![Recipe](resources/secure_redstone_interface.png)

## Universal Block Modifier Options

- Should this block be disabled, making it no longer work until it is enabled again? (Default of No)

## Accepted Modules

- Adding a disguise module to a block will cause the texture & model of it to change to the texture & model of the block that is added to the disguise module.

## Properties

- Ownable: This is resistant to explosions, and can only be broken by the player who placed it down using the Universal Block Remover.

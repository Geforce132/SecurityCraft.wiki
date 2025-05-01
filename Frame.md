The frame is used to display a live feed of connected cameras. To add camera positions from a camera monitor to a frame, rightclick the frame with the monitor. After that, you can select the camera to display the feed of by interacting with the frame.

## Recipe

![Recipe](resources/frame.png)

## Universal Block Modifier Options

- Should this block be disabled, making it no longer work until it is enabled again? (Default of No)
- In what radius should chunks viewed by a frame camera be loaded? If this value exceeds the server's "view-distance" property or your "Render Distance" option, those values will be used instead. (Default of 16, with a range from 2 to 32)

## Accepted Modules

- Adding an allowlist module to a frame will allow listed players to see the frame's current camera feed, as well as to select the camera that should be displayed in the frame.
- Adding a redstone module to a frame will allow players to control whether the frame's camera feed should be displayed using a redstone signal.

## Properties

- Ownable: This is resistant to explosions, and can only be broken by the player who placed it down.

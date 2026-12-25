# Sprite source and preparation

The project owner supplied:
- A Boyfriend Week 6 reference sheet.
- A custom 2D IShowSpeed concept sheet.

These source images are not yet committed as binary assets. They must be sliced into individual frames, background-cleaned, and exported as transparent atlases before the game can load them.

## Required animations

Both characters should eventually have:
- idle
- singLEFT
- singDOWN
- singUP
- singRIGHT

Boyfriend should also retain his standard miss/hey animations where appropriate. Keep frame ordering, offsets, and animation prefixes documented in the final XML/character data.

## Asset rules

- Preserve the artist credits embedded in the Boyfriend reference.
- Do not upscale pixel art with smoothing.
- Use transparent PNG output.
- Do not claim the sheet is game-ready until the atlas and frame metadata validate.

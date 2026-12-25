# Sprite atlas contract — Part 2

The official FNF character loader reads JSON files from `data/characters`. For a Sparrow character, `assetPath` points to a matching PNG/XML pair under `images/`, without the extension.

## IShowSpeed

Character data: `data/characters/ishowspeed.json`

Required future files:
- `images/characters/ishowspeed.png`
- `images/characters/ishowspeed.xml`

The XML frame names must begin with the exact prefixes used in the JSON:
- `Speed Idle`
- `Speed Left`
- `Speed Down`
- `Speed Up`
- `Speed Right`

## Boyfriend

Use the built-in `bf` character and its official base-game animations for the first playable prototype. The Week 6 sheet supplied in the conversation is a visual reference for the intended look; do not replace the base-game Boyfriend atlas until the Week 6 frames have been extracted and the asset license/credits are clear.

## Important

The current Speed concept sheet is a multi-pose reference image, not a finished Sparrow atlas. Do not rename it to `ishowspeed.png`: it must first be sliced, cleaned to transparency, packed, and paired with valid XML frame coordinates.

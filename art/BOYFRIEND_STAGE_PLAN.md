# Part 3 — Boyfriend and Speed Arena

## Boyfriend decision

For the first Android-compatible prototype, use the official built-in character ID `bf`. This keeps Boyfriend functional without replacing or redistributing the original game's art.

The Week 6 sheet supplied in the conversation remains the visual target/reference. It is not copied into this repository and is not yet sliced into a custom atlas. A custom Boyfriend reskin can be added later only after the frame layout, offsets, and redistribution permissions are checked.

## Stage added

File: `data/stages/speedArena.json`

The stage uses the official Stage JSON schema (version 1.0.1) and defines:
- dark purple arena sky,
- crowd band,
- dark floor,
- red ring stripe,
- standard BF / opponent / GF character anchor positions.

The props currently use solid-color assets, which the official stage format supports. They are layout placeholders, not final illustrated stadium artwork.

## Character placement

- `bf`: player side, right.
- `dad`: opponent side, left. The song metadata must select `ishowspeed` as the opponent when the chart is added.
- `gf`: center background position.

## Validation still needed

- Confirm the stage JSON loads in the exact official Android build.
- Adjust positions and camera offsets after seeing the stage in-game.
- Replace solid-color props with original stadium artwork.
- Add song metadata/chart that references `speedArena` and uses `bf` + `ishowspeed`.

No audio or chart is included in this stage.

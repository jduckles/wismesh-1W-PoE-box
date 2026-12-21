Removed note 1382 from the design; the design now has no notes. Here is the GitHub README text:

```markdown
# Wismesh 1W PoE Enclosure

A compact, tidy enclosure for a 1 W RAK19007 radio with an Ethernet PoE splitter.
It is intended for a dry, sheltered location where weather is not a concern — this
is **not** a sealed or weatherproof enclosure. Only the antenna feed goes outdoors.

## Design intent

- Keep the RAK19007 and the PoE splitter/Ethernet adapter together in one printable box,
  with tidy cable exits and everything accessible for assembly and servicing.
- Feed the antenna outdoors through the N bulkhead on the +X cover (`Cover_N`).
  An alternative SMA cover (`Cover_SMA`) is included for SMA antennas.
- Leave the actual weather protection to the outdoor antenna installation: coax,
  grounding and a drip loop stay outside the enclosure.

## Layout

- **−Y bay:** RAK19007 on four standoffs; USB-C exits low on the −X wall.
- **+Y bay:** PoE splitter / Ethernet adapter. The board is held between the RJ45
  connector at the front cover and a horizontal slot at its rear edge. The back-stop
  is shortened and set back to leave a clear lane for the 5 V lead from the bottom
  of the PoE board to the RAK board.
- **+X cover:** RJ45 window low on the panel; N bulkhead centred on the new panel
  height (the SMA cover has the matching SMA hole). Covers slide into the side
  grooves and are held by the moulded snaps.
- **Lid:** slides in from the +X side and is retained by spring detents on both
  side edges.
- **Side mounting:** two M4 heat-set insert bosses on the +Y (Ethernet-side) wall,
  flush outside, on one horizontal axis 80 mm apart, with filleted square
  reinforcement pads inside.

## Files in this repository

- STEP files for each printed component: `Box`, `Lid`, `Cover_N`, `Cover_SMA`.
- `InsertModifier1` and `InsertModifier2` are **slicer modifier meshes** for the two
  M4 insert bosses, not printed parts. Add them as Modifier objects over the bosses
  in the slicer and set high infill / extra perimeters around the inserts.
- Vendor/imported models for the RAK19007, PoE splitter board, RJ45, N/SMA
  connectors and fixings.

## Printing notes

- Print the box floor-down in PLA or PETG. The horizontal M4 insert holes are
  45° teardrops (apex up) so they print without supports; no supports inside them.
- Print the lid flat and solid (or with 5+ perimeters) so the spring strips and
  detents work as intended.
- Use M4 heat-set threaded inserts in the side bosses; tune the insert hole and
  the lid detents with a small test print if your printer runs tight or loose.
```

```
```

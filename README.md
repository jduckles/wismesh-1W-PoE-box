# Wismesh 1W PoE Enclosure

![alt text](3dview.jpg)
```markdown

A compact, tidy enclosure for a 1 W RAK19007 radio and an Ethernet PoE splitter.
It is intended for a dry, sheltered location where weather is not a concern —
this is **not** a sealed or weatherproof enclosure. Only the antenna feed goes outdoors.

## Design intent

- Keep the RAK19007 and the PoE splitter/Ethernet adapter together in one printable
  box, with tidy cable exits and easy access for assembly and servicing.
- Feed the antenna outdoors through the N bulkhead on the +X cover (`Cover_N`).
  An alternative SMA cover (`Cover_SMA`) is included for SMA antennas.
- Leave weather protection to the outdoor antenna installation: the antenna,
  coax, grounding and drip loop stay outside the enclosure.

## Layout

- **−Y bay:** RAK19007 on four standoffs; USB-C exits low on the −X wall.
- **+Y bay:** PoE splitter / Ethernet adapter. The board is held between the RJ45
  connector at the front cover and a horizontal slot at its rear edge. The back-stop
  is shortened and set back to leave a clear lane for the 5 V lead from the bottom
  of the PoE board to the RAK board.
- **+X cover:** RJ45 window low on the panel; N bulkhead centred on the panel
  height. The alternative SMA cover carries the matching SMA opening. Covers slide
  into the side grooves and are retained by the moulded snaps.
- **Lid:** slides in from the +X side and is held by spring detents on both side
  edges, giving a definite click when fitted.

## Files in this repository

- STEP files for each printed component: `Box`, `Lid`, `Cover_N`, `Cover_SMA`
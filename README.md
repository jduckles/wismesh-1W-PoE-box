## Enclosure for RAK19007 + PoE/Ethernet splitter (parametric FDM box)

### What it is
A printable enclosure for a RAK19007 board and a PoE/Ethernet splitter board, with a slide-in lid and a choice of two +X connector panels:

| Body | Purpose |
|---|---|
| `Box` | Main shell, 4 mm walls, 3 mm floor, opened at +X for the connector panel |
| `Lid` | 3 mm slide-in lid with two spring latches and a finger groove |
| `Cover_N` | +X panel with RJ45 window and double-D Ø16.3 N-bulkhead opening |
| `Cover_SMA` | Alternative +X panel with RJ45 window and SMA hole (parked beside the box) |
| `Wall_Bracket` | Separate 64 × 48 × 3 wall-mount plate that slides onto two dovetail slots in the back |
| RAK19007 / PoE board | Imported STEP models; not edited by the box parameters |

Current size: **119.2 × 77.5 × 33.8 mm** (X × Y × Z), interior height 26 mm above the floor.

### Design intent
- **Modules stay attached to their faces.** The RAK19007 sits on floor standoffs against the −X (USB-C) wall and stays fixed when the box is resized in X. The PoE/Ethernet board and RJ45 sit on rails/pegs anchored to the +X cover plate, so they move with the cover.
- **Size in X** is controlled by `x_shift` (`box_len = 104.2 mm + 2·x_shift`): the +X face moves 2·`x_shift`, the −X wall stays at X = −52.1, and the cover, lid, latches, PoE bay and back slots follow.
- **Height** is controlled by `int_h` (`H = floor_t + int_h`): walls, cover plates, lid, lid track and latches follow; the N hole stays vertically centred in the visible part of the +X panel (`n_axis_z = (floor_t + H − 0.1)/2`).
- **Back mount:** two 60 mm dovetail slots (mouth 4 mm, base 5.6 mm, depth 1.4 mm, 1.6 mm web) open at the −X back edge, with Ø1.2 × 0.3 detent pockets in the stop walls at Y = ±9.5. They take the matching ribs on `Wall_Bracket`; slide in from the −X side until the Ø1.0 dome nibs click.
- **Lid and lid track:** the pocket lip and the lid's top edges share a **45° / 1.5 mm bevel**, so the overhanging track lip prints without support or stringing and the lid nests parallel to it. The lid slides in from +X.
- **Spring latches:** two Ø2 mm bumps on 0.8 × 22 mm relieved strips (1.2 mm from each side edge) snap into Ø2.4 mm dimples in the track walls. Bump height is 1.1 mm, kept below the lid bevel; `latch_x = x_shift + box_len/2 − det_x` keeps the latch 8 mm behind the +X face.
- **Covers:** both connector panels sit recessed 1.5 mm in wall/floor grooves, with 6 mm × 0.6 mm side bumps in wall dimples and a top pry notch. Both use the same countersunk N/SMA pattern centred in the visible panel.

### Main parameters
| Parameter | Current | What it changes |
|---|---|---|
| `x_shift` | 7.5 mm | **X size knob** — +X face moves 2·`x_shift`; −X wall fixed |
| `box_len` | 104.2 + 2·`x_shift` | Box length (119.2 mm) |
| `int_h` | 26 mm | **Height knob** — interior height above the floor |
| `H` / `wall_top` | 29 / 33.8 mm | Cavity height / overall wall height (derived) |
| `wall`, `floor_t` | 4 / 3 mm | Wall and floor thickness |
| `lid_t`, `lid_clr`, `lid_skin`, `lid_taper` | 3 / 0.15 / 1.5 / 1.5 mm | Lid and 45° lid-track joint |
| `cover_t`, `plate_rec`, `wall_groove_d`, `floor_groove_d` | 3 / 1.5 / 2 / 1 mm | Cover panel and grooves |
| `board_l`, `board_w`, `poe_l`, `poe_w`, `poe_lift`, `stand_h` | 60 / 30 / 71 / 22 / 4 / 4 mm | Module and bay dimensions |
| `n_hole_d`, `n_axis_z`, `rj_w`, `rj_h` | 16.3, 15.95, 16.8, 13.8 mm | Connector cut-outs |

> Note: `L` and `n_room` are fixed anchor values used only by the imported RAK19007 placement — edit `x_shift`, not those. `Wall_Bracket` is parked at Y = 180 (move it −180 in Y to mount on the box back).

### Printing
- `Box`: print floor down. The 45° lid-track lip, 60° dovetail slots and all cut-outs need no supports.
- `Lid`: print flat; the 45° edge bevels are self-supporting.
- `Cover_N` / `Cover_SMA`: print flat, 3 mm thick, no supports.
- `Wall_Bracket`: print plate flat with ribs up; M4 countersinks print cleanly.
- Suggested: 0.4 mm nozzle, 0.2 mm layers, 3 perimeters, PETG or PLA. Test the lid latch fit and the wall-bracket rib fit by adjusting `det_pro` / rib clearance ±0.05 mm for your printer.

### Assembly
1. Screw `Wall_Bracket` to the wall (4 × M4 countersunk, flush on the box side) or use the box free-standing.
2. Slide the box onto the bracket ribs from the −X side until the dome nibs click into the stop-wall pockets.
3. Fit the RAK19007 on the floor standoffs (USB-C to the −X wall slot) and the PoE board on the +X rails.
4. Slide the chosen connector panel (`Cover_N` or `Cover_SMA`) into its +X grooves until the side bumps click.
5. Slide the lid into the 45° track from +X until the two latches click into the wall dimples; lift it out with the finger groove.

## Slide in rail interface 

SLIDE-IN DOVETAIL CLICK BRACKET INTERFACE (back face Z=0)
Slots in Box (2x, dovetail, open at -X back edge, closed stop): centres Y=+/-9.5 (pitch 19), run X=-52.1..+7.9 (L=60), mouth 4.0 at Z=0, floor Z=1.4, base 5.6 (0.8 undercut per side, flank 60.3 deg from the back face), 1.6 floor web left. Detent pocket dia 1.2 x 0.3 deep in each stop wall at Y=+/-9.5, Z=0.70 (X 7.9..8.2).
Mating bracket (to add later): 2 dovetail ribs on a ~2.4 thick plate at Y=+/-9.5: root 3.9, tip 5.44, height 1.35 (0.05 clearance all round, same 60.3 deg flank), length 59.4, leading +X end chamfered 0.3x45. Slide in from the -X edge: the undercut lips hold it against pull-off, side-wall friction holds it in place; rib leading end seats 0.05 off the stop with its dia 1.0 x 0.35 dome nib at mid-height (Z=0.70) clicked into the 1.2 x 0.3 pocket. Print ribs up: 30 deg flanks, no supports; PETG/PLA; tune root/tip +0.05 to printer.

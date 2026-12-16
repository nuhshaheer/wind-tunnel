# Dimension sheet: heights, feet, fan stand, probe stand and small parts (items 6–8, 50–51, 88–91, 99–100)

**Status: Proposed (agent, 2026-11-26)**, except the fan (S6, D-025) and the probe route (through the open exit,
D-030), which are Accepted. All dimensions in mm.

## Heights

The lowest parts set the height: the load-cell box reaches **145 below the tunnel's axis** and the settling chamber's
flanges 140. With the axis 175 above the bench:

| Item | Height |
|---|---|
| **Tunnel axis above the bench** | **175** |
| Bottom of the chamber's flanges | 35 |
| Bottom of the load-cell box (hangs free) | 30 |
| Bottom of the contraction's exit and test section's flanges (65 below the axis) | 110 |
| S6 fan's outlet axis | 175. **Measured (owner, 2026-12-15): the axis is 110.5 above the bottom of the fan's base**, so the stand's top is 64.5 above the bench, bumper feet included (the first guess, the middle of the 212 tall body, gave a lift of about 69) |

The box hangs freely, clear of the bench, so the balance never carries the tunnel's weight.

## Feet (items 99, 100)

Printed PLA cradles the tunnel rests in, each with two stick-on bumper feet (on hand). They are not bolted, so a section
can come off without touching them.

| Foot | Under | Height to the flange's bottom |
|---|---|---|
| F1 | diffuser → chamber joint (x = 0 of the chamber) | 35 |
| F2 | chamber → contraction joint | 35 |
| F3 | contraction → test section joint | 110 |
| F4 | under the extension, near the exit (test section x ≈ 290; the load-cell box occupies x 156–256) | 118 to the extension's bottom wall |

Each cradle cups the flange's lower edge over about 60 of its width, with a 2 lip on each side so the tunnel can't slide
sideways.

## Fan stand (items 6, 7) and inlet guard (item 8)

- A printed platform under the S6's base, raising its outlet axis to 175, with four bumper feet. **Measured (owner,
  2026-12-15):** the base is 130 × 141 (141 along the flow) with mounting holes; the axis is 110.5 above the base's
  bottom. So the platform's top is 64.5 above the bench, bumper feet included. It holds the base with **four pegs in
  the base's large holes: Accepted (owner, 2026-12-15: "i think we just go with the simplest option")**; sizes below
  are Proposed. Also weighed: the owner's sketch of bolts up from below through the small holes, with nuts on top
  reached from the open sides (it works, but needs hardware, tipping the fan over, and nuts about 70 in under the
  body). The fan touches the tunnel only through the neoprene-wrapped collar in the inlet ring (owner's design,
  2026-11-08; slotted socket and clamp, D-035).
- **The S6's base plate, measured (owner, calipers, 2026-12-15;** photos `docs/images/2026-12-15_s6-base-*.jpg`, each
  named for its reading). The readings are the agent's from the photos' displays; the hole centres are the agent's
  arithmetic (reading + half the hole):

  | Feature | Measured | Centre (derived) |
  |---|---|---|
  | Plate | 129.52 across the flow × 140.92 along it | |
  | 4 large holes | Ø11.49 | 6.55 + 5.75 = **12.30** from the side edge; 24.53 + 5.75 = **30.28** from the end edge |
  | 4 small holes, slightly oval | 4.55 along the flow × 5.90 across it | 32.40 + 2.95 = **35.35** from the side edge; 28.07 + 2.28 = **30.35** from the end edge |

  - **The pattern is the same at all four corners** (owner, 2026-12-15, a marked-up photo,
    `docs/images/2026-12-15_s6-base-symmetry-marked.jpg`: each of the four distances above is the same at every
    corner). So, from the plate's centre, x along the flow and y across it:

    | Holes | x | y | Apart, along × across |
    |---|---|---|---|
    | 4 large, Ø11.49 | ±40.18 | ±52.47 | 80.37 × 104.93 |
    | 4 small, 4.55 × 5.90 oval (long across the flow) | ±40.11 | ±29.41 | 80.23 × 58.82 |

    The large and small holes of a row lie on one line to within 0.07, so use **80.3** between the rows for both.
    Cross-checks: hole centres found in the width photo give small/large spacing across the flow 0.572 (calipers
    0.561), and rows about 78–81 apart (rough). The end edges are scalloped; the jaw sat on their outermost part.
  - **The fan does not rock on a flat table** (owner, 2026-12-15), so a flat platform top holds it as the table does
    and the 110.5 axis height stays true. **It stands on the flat plate; the two ribs are indents** (owner,
    2026-12-15), so the platform's top can be flat everywhere.
  - **The base is riveted to the fan** (owner, 2026-12-15, from a picture of the bracket: a U-shaped sheet bracket
    whose two upturned ends cradle the body, held by rivets), so it does not come off. Screws through its holes
    would have their heads between the plate and the fan body, out of reach, so the stand uses pegs.
  - The plate is about 2 thick (owner's estimate, 2026-12-15; not measured).
- **The platform (sizes Proposed, agent, 2026-12-15; pegs chosen by the owner):**
  - A flat-topped block about 150 across the flow × 160 along it (the base plus about 10 each way), printed in PLA
    with sparse infill, so the CAD can be a solid block. Four stick-on bumper feet near the corners underneath.
  - Height: top 64.5 above the bench with the feet on. The feet are listed as 0.38 in (about 9.7); **measure one**,
    then the printed block is 64.5 − that (about 55).
  - Four pegs on top, **Ø11.0, 6 tall (owner, 2026-12-15) with a 1 × 45° chamfer**, at x = ±40.18 (along the flow)
    and y = ±52.47 (across) from the top's centre. Ø11.0 leaves about 0.5 of play in the Ø11.49 holes; 6 tall pokes
    about 4 above a 2 plate, so a knock has to lift the fan that far before it comes off (chosen over 4 for that).
    The room above the large holes is about 21 (estimate, from the body's Ø200).
    Through the large holes there is open space (the owner's hand shows through one in the width photo).
  - The block's centre sits under the base's centre; the fan's axis is taken to be over that centre across the flow
    (the bracket looks symmetric; not measured).
- Inlet guard: a printed open grille over the fan's inlet. Later.

## Probe stand (items 50, 51; D-030)

| Item | Value |
|---|---|
| Probe | K&S 1/8 in brass tube, about 290 long (one whole 12 in tube; the other tube gives the 12 tap stubs). Straight; the tip cut square with the tube cutter, its outside edge chamfered, burr-free (2026-11-22 proposal #5) |
| Tip position | At the ball's station (test section x = 206) for the S − E calibration; anywhere across the section for the flow map |
| Stand | On the bench behind the open exit: a slotted upright for height (z) and a slotted cross-bar for side position (y), marked every 10 mm, so the tip can be set within about ±40 of the centre. Two clamps 80 apart hold the probe parallel to the axis (check with a square); its holder stays at least 100 behind the exit plane |
| Alignment | Within a few degrees of the flow (Barlow1999: errors from about 8°). Check by turning it slightly each way and setting it where the reading stays highest |
| Tube | Silicone tube from the probe's back end to the SDP810's High side (calibration days) |

## Small parts

| Item | Value |
|---|---|
| **BME280 holder** (item 89) | An open, vented printed box with slots on every side, the sensor chip facing one slot. Screwed or snapped onto the fan stand's side, about 100 from the fan's motor body, in room air, out of lamp or sun light (2026-11-19). Measure the board (outline, holes, connector side) before drawing |
| **SDP810 bracket** (item 88) | Two Ø2.9 holes 24 apart (datasheet), holding the sensor above its tubes so condensation drains away. On the test section's black wall near x = 0, so the S, E and probe lines stay under about 0.5 m and equal in pairs |
| **Arduino box** (item 91) | Holds the Mega with the shield on its standoffs (101.6 × 53.34 board), with openings for USB and the cables. On the bench beside the contraction, so every I²C run stays under about 1 m |

Sources: D-025, D-030 in [DECISIONS.md](../../DECISIONS.md); [buy list](../../docs/buy_list.md) §1, §5, §7, §8;
[Barlow1999 notes](../../resources/notes/Barlow1999.md) ch. 4; PROJECT_STATUS open question 15.

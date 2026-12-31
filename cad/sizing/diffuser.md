# Dimension sheet: fan inlet ring and wide-angle diffuser (drawing items 10–13)

**Status:** three screens and 175 mm length are **Accepted** ([D-026](../../DECISIONS.md), 2026-11-26); the S6 fan is
**Accepted** (D-025); the four-corner-piece split of the 250 mm end is **Accepted** (D-023). The rest is **Proposed**
(agent, 2026-11-26). **The inlet is Ø142, matched to the S6's measured collar ([D-034](../../DECISIONS.md), owner,
2026-12-15; it was Ø152, the nominal 6 in).** Joints follow the [flange sheet](flanges.md). All dimensions in mm; x runs
along the flow from the diffuser's inlet face.

## What it does

The diffuser widens the flow from the fan's round outlet (the collar, 141 inside at its tip) to the 250 mm square
settling chamber in a short length. From the Ø142 inlet its area ratio is 3.95 (3.44 from the Ø152 of 2026-11-26), more
than an unaided diffuser can manage, so three screens hold the flow attached: Mehta1977's rule A < 1.14 K_sum + 1 needs
K_sum ≥ 2.6 (2.1 before), and three window screens give about 3.2. Mehta's diffuser angle 2θ (straight lines from the
inlet's edge to the outlet's, across the flats) is 34.3° (31.3° before); his Fig. 5 allows about 48° at A ≈ 4.0 with
three screens and about 43° with two (agent's reading of the page image, 2026-12-15, ±1°; owner check pending).

## Shape

| Item | Value | Status |
|---|---|---|
| Inlet | Round, inside **Ø142**: 1 over the collar's 141 inside, so a small error leaves a small step down, never a lip facing the air. The collar measured 141 inside and 144.5–145 outside at its tip (owner, calipers, 2026-12-15). Was Ø152 (the nominal 6 in) | Accepted (D-034, owner, 2026-12-15) |
| Exit | 250 × 250 square, sharp corners (matches the settling chamber) | Accepted (D-022) |
| Length | 175 | Accepted (D-026) |
| Wall growth | Smooth S-curve, zero slope at both ends: half-width h = h0 + (h1 − h0)(3u² − 2u³), u = x/175. Across the flats 71 → 125; along the diagonal 71 → 176.8 | Proposed |
| Steepest wall | At mid-length (x = 87.5): 24.8° each side across the flats, 42.2° along the diagonal (22.8° and 40.8° with the Ø152 inlet). Mehta's 2θ is measured between straight lines from edge to edge (34.3°, see above); the steepest local angle, 2 × 24.8 = 49.7°, is about at his three-screen limit, the stricter comparison this sheet used at first | computed |
| Loft rails | **Each rail is exactly a degree-3 control point spline** with four control points, evenly spaced along the flow: (0, h0), (175/3, h0), (2 × 175/3, h1), (175, h1). In parameters: x every `dif_len/3`, h0 = `fan_in_d/2`, h1 = `sc_in/2` across the flats and `sc_in/2 * sqrt(2)` along the diagonal ([README.md](README.md)). Numbers (Ø142 inlet, 2026-12-15): flats (0, 71), (58.333, 71), (116.667, 125), (175, 125); diagonal the same with 176.777. `python cad/sizing/profiles.py` prints them and checks them against the equation (identical to 10⁻¹³ mm). Check in Fusion: at x = 43.75 the flats rail is at 79.438 and the diagonal rail at 87.528; at x = 87.5, 98.000 and 123.888. With parameters, setting `fan_in_d` to 142 moves both rails. Or import [`diffuser_rail_flats_cm.csv`](diffuser_rail_flats_cm.csv) and [`diffuser_rail_diagonal_cm.csv`](diffuser_rail_diagonal_cm.csv) (cm, for ImportSplineCSV; mm values in `profiles_mm.csv`). Loft from the Ø142 circle to the 250 square through both rails, mirrored to all four flats and corners | Proposed |
| Walls | 3, PLA | Proposed |

**Drawing the curved loft in Fusion (no equation needed; agent, 2026-11-26).** A plain loft from the circle to the
square gives straight walls. That breaks two Mehta1977 rules ([notes](../../resources/notes/Mehta1977.md)): curved walls
when 2θ > 10 (A − 1) ≈ 30° (straight walls here give 34° across the flats), and no sharp corners at the inlet and
outlet. Use rails instead:
1. **Top rail:** a sketch on a plane through the axis and the middle of the square's top edge. Control Point Spline,
   **degree 3**, four points (along the axis from the round end, height from the axis): (0, 71), (58.333, 71),
   (116.667, 125), (175, 125). Points 1–2 and 3–4 each lie on a line parallel to the axis. Mirror it about the axis
   for the bottom rail.
2. **Side rails:** the same on the plane at 90°.
3. **Corner rails:** Construct → Plane at Angle, the axis, 45°: the same spline with heights 71, 71, 176.777, 176.777, so
   it ends at the square's corner. Mirror it, then repeat at −45°.
4. **Loft:** profiles are the Ø142 circle and the 250 square; rails are all eight splines. Then the 3 mm wall: loft
   only the inside (air) shape as a solid, then Modify → Shell with both end faces selected, 3 thick, direction
   **Outside**. The inside stays exactly 142 and 250 and the wall is 3 everywhere. (A loft between two thin rings,
   e.g. Ø142/Ø145, gives the wrong thickness: Ø145 is a 1.5 wall.)

**Simpler alternative (try first):** in the Loft dialog, set **both** profiles' end condition to **Direction**,
takeoff angle 0°. The walls then leave the circle and arrive at the square parallel to the axis: curved, with no
sharp corners. The shape is close to the S-curve but not exact. Check the side view looks like an S (sheet WT-02,
section A–A), not straight lines. Use the rails if Fusion doesn't offer Direction, or if the shape looks wrong.
5. **Check:** at 43.75 along the axis, a flat rail is 79.438 from the axis and a corner rail 87.528.

**In Fusion:** make the whole diffuser as one loft, then split it at x = 87.5. Both halves then share exactly the same
section at the joint. The corners expand about twice as steeply as the flats (Mehta1977 notes). Screen 12b sits at the
steepest point, where it helps most. Corner fillets (Mehta1977's advice) were weighed and left out: they would have to
fade out through the settling chamber, and the third screen already gives about 50 % K margin. (With the Ø142 inlet
the margin is about 20 %: 3.2 against the 2.6 needed.)

## Parts and joints

| Part | x | Print | Joints |
|---|---|---|---|
| **Fan inlet ring** (item 10) | −40 to 0 | One piece | Upstream: a socket for the fan collar, inside Ø = collar Ø + 2 × 1.6 (neoprene) + about 0.5, **27 deep as drawn** (owner, 2026-11-26; 28 proposed, see "As drawn" below). Size it from the measured collar; print a 10 mm test ring first (coupon C7). **To redraw (2026-12-15, D-034):** the collar is 144.5–145 outside at its tip and widens toward the fan, so the socket's floor must step in to the Ø142 bore as a ledge for the collar's tip (the drawn step to Ø152 would let it slide through). It grips the collar with a **slotted socket held by one of the S6's own clamps** ([D-035](../../DECISIONS.md), owner, 2026-12-15), printed in PETG-CF; sizes in the [README](README.md) (Proposed; **straight since 2026-12-16:** Ø150.5 inside, Ø156.5 outside, 27 deep, the outside straight down to the flange). Downstream: a round screw flange, 6 thick, **Ø178 with 6 bolts on Ø166** (owner, 2026-12-16, note on D-034; Ø172 and Ø160 on 2026-12-15 left the screw heads blocked by the socket) |
| **Screen 12a** | 0 | Round frame | Clamped between the ring and the diffuser's front half |
| **Diffuser, front half** (D1) | 0 to 87.5 | **One piece, standing on its mid-section screw flange** (226 across the flats with the Ø142 inlet; 231 before), so the screw-head face is flat on the bed like every other part. The round insert flange is on top, with the 45° chamfer under it. The walls narrow going up, at most 42.2° from vertical (along the diagonal; 40.8° before), so the inside needs no supports. (Corrected 2026-11-26. The first version stood D1 on its inlet end, which put the screw-head face underneath, where it would need supports or a chamfer under the heads) | Upstream: round insert flange (Ø142 inside, **Ø178 outside, 6 bolts on a Ø166 circle**, owner, 2026-12-16, so the ring's screws clear its socket; note on D-034. The 45° chamfer under it is then 15 out and 15 down. It was Ø172 and Ø160 on 2026-12-15, and Ø152, Ø182 and Ø170 before). Downstream: screw flange around the mid-section, 12 beyond the wall |
| **Screen 12b** | 87.5 | Frame of the mid-section's shape | Clamped in the mid joint |
| **Diffuser, back half** (D2) | 87.5 to 175 | **Four corner pieces** (D-023), seams mid-wall | Upstream: insert flange around the mid-section. Downstream: J250 screw flange |
| **Screen 12c** | 175 | J250 frame | Clamped between the diffuser and the settling chamber |

| Joint | Bolts |
|---|---|
| Ring → D1 (round, with 12a) | 6 on a **Ø166** circle (owner, 2026-12-16; Ø160 on 2026-12-15, Ø170 before), 60° apart, none at the top or bottom centre. The heads (Ø5.5) then clear the ring's socket (Ø156.5) by 2.0 and its lip (Ø158.5) by 1.0 |
| D1 → D2 (mid-section, with 12b) | 12: four on the diagonals and two each side of every flat, ±45 from its middle, all on the curve 9 out from the inside face (D2's seams stay clear) |
| D2 → chamber (J250, with 12c) | 12, the J250 pattern |

**Screw lengths:** joints with a screen frame use **M3 × 16** (6 flange + 2 tape + 4 frame + about 4 into the insert);
see the screen frame below.

## Screens and frames (items 12, 13)

| Item | Value | Status |
|---|---|---|
| Screens 12a, 12b, 12c | Aluminium window screen (Saint-Gobain ADFORS FCS9222-M, 18 × 16 mesh, 0.011 in wire, 66 % open, on hand); K about 0.75–1.3 each depending on the local speed (buy list §3) | Accepted (D-026) |
| Frame | Two printed layers, each **2 thick**, the joint's own outline (inside = the duct's inside, outside = the flange's outside, bolt holes Ø3.4 on the bolt line). Stretch the screen over one layer, glue it with super glue along the band, press the second layer on and trim the screen at the outer edge and the bolt holes. 250 frames are made of four corner pieces glued flat (D-023) | Proposed |
| Seal at a frame joint | Foam tape on the screw-flange side only; the frame's other face meets the insert flange directly | Proposed |
| Lands | Each frame meets flat, parallel walls on both sides: the walls at every joint run parallel to the axis for at least 5 before they start to grow (2026-11-22 proposal #7, Bradshaw1964). **Corrected 2026-11-26: this holds at 12a and 12c,** where the S-curve starts and ends parallel to the axis: within 5 of either end the wall rises less than 0.1. **At 12b (x = 87.5) the walls are at their steepest** (24.8° across the flats, 42.2° along the diagonal, with the Ø142 inlet), so a land there would mean changing the curve. Its frame meets the walls at that angle | Proposed |

## As drawn (2026-11-26)

The owner drew the ring and the whole diffuser in Fusion and exported them to `cad/main cad files/` as 3MF. The agent
checked the exports by cutting sections through the meshes (millimetres, closed solids):

| Part | As drawn | Status |
|---|---|---|
| Fan inlet ring | 40 long. Socket Ø156.2 inside (the sheet's 156.1; read from the mesh's vertices on 2026-11-27, where the 2026-11-26 area-based reading gave 156.12), Ø162.1 outside, a straight bore **27 deep**, ending in a flat step to Ø152 (the outside is 28 long, so the socket has a 1 mm floor). Then a Ø152/Ø158 section to 34, then the Ø182 screw flange, 6 thick, with 6 × Ø3.4 on Ø170, matching the diffuser's holes | 27 deep: owner, 2026-11-26 ("keep 27"). The 1 mm floor is what joins the socket's wall to the narrower Ø158 section; with the step at 28 the joint would be under 1 mm wide |
| Diffuser, whole | **189 long overall:** the round insert flange (8, x −8 to 0), the 175 curve (x 0 to 175), then the J250 screw flange (6, x 175 to 181). The curve is within 0.07 of the S-curve at every station checked, most within 0.04 (the Direction 0° loft; at x = 43.75 the flats are at 83.62 against 83.66 and the diagonal at 91.75 exactly). All 18 holes on their patterns, the round ones 6 deep | 189: owner, 2026-11-26 ("keep the diffuser at 189"), note on [D-026](../../DECISIONS.md) |
| Chamfer under the round flange | Straight, from the flange's Ø182 edge to the wall about 12 down, about 43° from the print direction | Drawn |
| Wall | 3 measured across the axis. The outside was lofted, not shelled, so measured square to the wall it is about 2.8 where the wall is steepest. Fine as is | Drawn |

**Changed 2026-12-15 ([D-034](../../DECISIONS.md)):** the inlet is now Ø142, so the ring, the whole diffuser and screen
12a's frame are redrawn from the new numbers above before the cut.

**As drawn (2026-12-16, `scripts/check_mesh.py`):**

| Part | As drawn | Status |
|---|---|---|
| Diffuser, whole (export 13:17) | One closed body, 189 overall. Inlet Ø142; round insert flange Ø172, 8 thick, 6 × Ø4.000 holes 6 deep on Ø160; a straight chamfer from the Ø172 edge to the wall, 11.98 down. Inside within 0.05 of the S-curve at x = 10, 21.875, 43.75, 87.5, 131.25, 153.125 and 170 across the flats (79.397 at 43.75 against 79.438; 97.974 at 87.5 against 98.000) and within 0.015 along the diagonal (87.528 and 123.888, exact). Wall 3.00–3.03 across the flats. Square end as before (12 × Ø3.4 on the J250 pattern, no chamfer). Volume 572.2 cm³ | Matches the sheet as it stood. **The round flange is to redraw at Ø178 with holes on Ø166 and a 15 chamfer** (decided after this export, 2026-12-16) |
| Fan inlet ring (export 14:06) | One closed body, 40 long. Socket Ø150.5 inside, Ø156.5 outside, 27 deep; the Ø142 bore from the socket's floor through; flange Ø178, 6 thick, 6 × Ø3.4 on Ø166; volume 120.2 cm³ | In progress: the outside from the socket's floor to the flange is Ø158.5 (should be Ø156.5), and the lip at the mouth and the four slots are not drawn yet |

Three diffuser rounds that day: the outside loft still started at the old Ø158, which left the wall 8 thick at the
inlet (5.5 at mid-length); then the chamfer under the round flange kept its fixed 7, which left a flat 5 wide ring
under the flange (it would sag when D1 prints with that flange on top); then it passed.

## As drawn (2026-12-29)

Both parts of the fan joint are finished and replace the 2026-12-16 exports (`scripts/check_mesh.py`; CAD geometry only,
nothing printed):

| Part | As drawn | Status |
|---|---|---|
| Fan inlet ring (export 15:53) | One closed body, 40 long, 116.99 cm³. Socket Ø150.5 inside, Ø156.5 outside, 27 deep; lip Ø158.5 over the first 2; four slots 3.0 wide and 22 long from the mouth, 90° apart, leaving 5 of whole socket below; the outside straight at Ø156.5 from the lip to the flange; Ø142 bore; flange Ø178, 6 thick, 6 × Ø3.4 on Ø166 | Matches the sheet |
| Diffuser, whole (export 17:32) | One closed body, 189 overall, 606.7 cm³. Round flange Ø178, 8 thick, 6 × Ø4.0 × 6 deep on Ø166; one straight chamfer 14.96 down to the wall, no flat ring. The inside, wall (3.00) and square end are as on 2026-12-16 | Matches the sheet |
| The two together | `match` of the ring's holes (z = 37) and the diffuser's (z = −5): 6 of 6, largest centre offset 0.000 | Line up |

**2026-12-31 (CAD only):**
- The round flange's six insert holes changed from Ø4.0 to **Ø4.1**, 6 deep (Test 1); nothing else changed (606.68 cm³).
- **Screen 12a's frame drawn and checked**, `Frame 1.3mf`: one closed body, Ø142.0 inside, Ø178.0 outside, 2.0 thick,
  6 × Ø3.4 on Ø166, 17.98 cm³. Its holes match the ring's (z = 37) and the diffuser's (z = −5), 6 of 6 each, offset 0.000.
  Print two; the screen is glued between them.

Still to draw: the cut at the middle of the curve, **x = 87.5 from where the curve starts (95.5 from the round flange's
face)**. There the flanges go around the wall, with no straight length added, because the wall is at its steepest. D1
gets the 6 mm screw flange (no chamfer: it stands on it), D2 the 8 mm insert flange (with the 45° chamfer under it). Then
D2 is cut into four corner pieces.

## Still open

1. The fan's collar: **measured 2026-12-15 (owner, calipers, several times):** 141 inside and 144.5–145 outside at
   its tip (a tape wrap gave 143.5 outside), widening toward the fan to about 147 over about 42 (owner's estimate).
   ~~Still to measure: the outside 27 in from the tip, where the socket's mouth sits.~~ **Not needed (2026-12-16):** the
   "about 147 over about 42" came from a caliper reading (owner), and the straight Ø150.5 socket fits anything from 145
   to 147 there (note on [D-035](../../DECISIONS.md)). Coupon C7 tests the fit.
2. ~~Whether the inlet Ø152 matches the collar's inside~~ **Answered 2026-12-15 (D-034):** the inlet is Ø142.

Sources: D-023, D-025, D-026, D-034 in [DECISIONS.md](../../DECISIONS.md); [Mehta1977](../../resources/notes/Mehta1977.md) and
[Mehta1979](../../resources/notes/Mehta1979.md) notes; [buy list](../../docs/buy_list.md) §1, §3; drawing sheet WT-02.

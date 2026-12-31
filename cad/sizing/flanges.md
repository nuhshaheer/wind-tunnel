# Dimension sheet: flanges, bolted joints and the glued corner pieces (drawing items 95–98)

**Status: Proposed (agent, 2026-11-26)** unless marked otherwise. **The corner pieces' joining method is Accepted
(D-033, 2026-11-30): a printed tongue and groove, glued with epoxy (J-B Weld ClearWeld, bought by the owner); its
sizes are Proposed.** These build on decisions that are already Accepted:
bolted flanges with M3 screws into brass heat-set inserts and foam tape between the faces (D-013), the 250 mm settling
chamber (D-022), and the four-corner-piece split (D-023). The insert hole is settled
(Ø4.1, Test 1, owner, 2026-12-31); the tongue and groove wait on Test 5 ([test coupons](coupons.md)). All dimensions are in mm.

**Inserts** (seller's table, owner's photo, 2026-11-26; one is still to be checked with calipers): Kadrick M3, 0.5 mm
pitch, Ø4.5 top (d1), Ø3.9 bottom (d2), 5 mm long. The kit has 230 M3 inserts: 50 each of 3, 4 and 5 mm, and 40 each
of 6 and 8 mm.

## The standard flange (every joint)

The joint is drawn to scale in the last section of the owner's private page "Splitting the 250 mm Sections"
(https://claude.ai/artifact/UFEmwtqjkPqvZEFhCvpwqZ).

| Item | Value | Why |
|---|---|---|
| Flange width | 12 beyond the outside of the 3 mm wall (15 from the inside face) | room for the Ø4.5 insert and a screw head |
| Bolt line | 6 beyond the wall's outside (9 from the inside face) | about 3.75 of plastic on each side of the insert; a head up to Ø7 (with washer) clears the wall |
| **Insert flange** (each section's upstream end) | 8 thick. M3 × 5 inserts pressed in from the joint face, flush. Hole **Ø4.1** × 6 deep (Test 1, owner, 2026-12-31: at 4.0 and below the plastic pushed up) | the extra 1 mm of depth takes melted plastic; 2 mm of floor stays behind the hole |
| **Screw flange** (each section's downstream end) | 6 thick. Clearance holes Ø3.4 (Test 2, 2026-12-31: 3.3 works for one screw; 3.4 kept for slack with 12 per joint, Proposed, agent). Its back face must be flat: the screw heads sit on it | |
| Screws | **M3 × 12 stainless** (on hand: the assortment has M3 × 6, 8, 10, 12, 16, 20, 25 and 30; owner, 2026-11-26): 6 flange + about 2 squeezed tape leaves about 4 of thread in the insert (about 2.8 if the tape hardly squeezes), and the tip cannot reach the bottom of the 6 deep hole. Where a screen frame is clamped in the joint, add its thickness and take the next length up (16 or 20) | D-013 |
| Seal | Foam weatherstrip tape, **1/4 in (6.4) wide** (owner, 2026-11-26), on the screw flange's face, **inside the bolt line**: from about 0.3 to 6.7 out from the inside edge (the clearance holes start at 7.3). If it touches a hole, the screw simply goes through it. It must never stick out into the duct | |

Every section has an insert flange at its upstream end and a screw flange at its downstream end. So every joint is
the same, and the screws always go in from upstream.

## Bolt patterns

Positions are measured from the section's centre line, across the flow.

| Joint | Where | Inside | Flange outside | Bolt square (centres) | Bolts | Spacing |
|---|---|---|---|---|---|---|
| **J250** | diffuser exit → settling chamber, between chamber sections, chamber → contraction | 250 | 280 | 268 | **12:** four corners (±134, ±134), and two per side at ±45 from the middle: (±45, ±134), (±134, ±45) | 89–90 |
| **J220** | contraction inlet ring → one-piece contraction, at x = 82 | 219.7 | 249.7 | none | **Glued, no bolts ([D-032](../../DECISIONS.md), owner, 2026-11-27):** both flanges 6 thick, 4 filament pins in Ø2.0 × 5 holes at the corners (±118.85, ±118.85), slow two-part epoxy (D-033). The bolted pattern first proposed here (12 on a 237.7 square) could not be assembled; see "Screw room" below | — |
| **J100** | contraction exit → test section | 100 | 130 | 118 | **8:** four corners (±59, ±59) and the middle of each side (0, ±59), (±59, 0) | 59 |

- **No bolt in the middle of a side on a split section:** that is where the glued seam is. With bolts at ±45 the seam
  stays clear, and the four corner pieces stay identical: each carries one corner bolt and one bolt on each arm, at
  each flange.
- **Why so few bolts** (estimate): at 13 m/s the inside is only about 100 Pa above the room, which is about 6 N on a whole
  250 mm wall. Between bolts 90 mm apart, a 6 mm PLA flange bends about 0.03 mm under the foam's push (assuming
  20 kPa on a 6.4 mm tape and E = 2.5 GPa). That is far less than the foam squeezes, so the seal stays even.
- **Joints, inserts and screws** (counted from the sheets, 2026-11-26; replaces the first estimate of 5–7 J250 joints and
  90–110 inserts): **8 bolted joints and 1 glued (J220, D-032, 2026-11-27).** Every part has an insert flange upstream and a screw flange
  downstream, except the fan inlet ring (socket upstream) and the test-section extension (open exit).

  | Joint | Bolts | Screen | Screws |
  |---|---|---|---|
  | Fan inlet ring → diffuser D1 (round) | 6 | 12a | M3 × 16 |
  | D1 → D2 (mid-diffuser) | 12 | 12b | M3 × 16 |
  | D2 → chamber C1, C1 → C2, C2 → C3 (J250) | 12 each | 12c, 12d, 12e | M3 × 16 |
  | C3 → contraction inlet ring (J250) | 12 | none | M3 × 12 |
  | Inlet ring → one-piece contraction (J220) | glued (D-032): 4 filament pins | none | none |
  | Contraction → test section (J100) | 8, plus 2 pins | none | M3 × 12 |
  | Front body → extension (J100) | 8 | none | M3 × 12 |

  **82 inserts and 82 screws: 54 × M3 × 16 and 28 × M3 × 12** (94 and 40 before J220 was glued, 2026-11-27). Use the
  5 mm (50) and 4 mm (50) inserts in the flanges, since a 6 mm deep hole takes both. That leaves 18 spare. If more are needed, a 6 mm insert fits a 7
  deep hole: at the bolt line the chamfer under the insert flange adds about 6 to its 8. Keep the 6 and 8 mm ones for
  the balance and the panel frames. How many M3 × 12 and × 16 the screw assortment holds is not recorded yet.
- **Why the flange runs all the way round, not as corner tabs** (owner asked, 2026-11-26):
  - The foam tape needs a continuous face to seal against; the chamber runs about 100 Pa above the room at 13 m/s.
  - The screen frames must be clamped all round, or air slips around the screens' edges.
  - With bolts only at the corners (268 apart instead of about 90), the flange would bend about 80 times as much
    between bolts. That is about 2 mm, as much as the foam squeezes (estimate, scaled from the figure above).

## Lining up the inside walls at a joint

- **Slow joints (J250):** the screws in Ø3.4 holes locate each section to within about ±0.2. Before tightening,
  lay a straightedge across the joint inside and push the walls flush, then tighten in a cross pattern.
- **J100, where the air is fastest:**
  - Add two Ø3.2 holes for pins, diagonally opposite on the bolt line, halfway between a corner bolt and a mid-side
    bolt: (−59, −29.5) and (59, 29.5). The pins can be 10 mm pieces cut from the leftover 1/8 in brass rod (3.18).
  - Make the test section's opening about 0.3 bigger than the contraction's exit (100.3 against 100.0). Any mismatch
    that is left is then a small step down, away from the flow, never a step up into it.
  - Settled in the test-section sheet.

## Screw room behind a sloping wall (found 2026-11-27)

A screw goes in from upstream and needs about **18 mm of straight, empty room** behind its screw flange (an M3 × 12 is
15 long with its Ø5.5 × 3 head). The bolt line 6 beyond the wall gives that only where the wall behind the flange is
straight or leans away from the bolt line. Measured on the owner's exported contraction (agent, 2026-11-27):

| Joint | Wall behind the screw flange | Room behind the screws | Result |
|---|---|---|---|
| J250, C3 → contraction | C3's wall, straight at 128; bolt line 134 | unlimited | works |
| J220, at x = 82 | the inlet ring's wall leans outward toward the inlet: it reaches the head's edge (116.1) 1.4 behind the flange and the bolt line (118.85) 9 behind it | 9 mm | **cannot be assembled**; glued instead (D-032) |
| J100, contraction exit | the wall flares outward upstream, crossing the bolt line (59) about 51 behind the exit flange | about 50 mm | works (an L-key or a short driver) |
| Round joint, fan ring → diffuser (found 2026-12-16) | the ring's socket, straight at Ø156.5 (78.25 from the axis), with its lip at Ø158.5, runs 34 upstream of the screw flange | with bolts on Ø160 the heads (77.25–82.75 from the axis) overlap the socket by 1.0: none | **could not be assembled on Ø160** (the 2026-12-15 sizing); bolts moved to Ø166 and the flanges to Ø178 (owner, note on [D-034](../../DECISIONS.md)): the heads clear the socket by 2.0 and the lip by 1.0 |

The bolts at J220 cannot move outward either: the one-piece part prints whole on the 256 bed, which caps its flange at
249.7, and screws far enough out to clear the wall (about 126 from the centre) need a flange about 264 wide. **Check this
room for every new screw flange next to a sloping wall.** The diffuser's mid joint (12b) is fine: the diffuser widens
downstream, so behind D1's screw flange the wall narrows away from the bolt line.

## The corner pieces (D-023)

- **Four identical L pieces per section.** Each is two half-walls (3 thick) with its quarter of both flanges. The seams
  sit in the middle of the walls and run along the flow. The contraction inlet ring (x = 0 to 82) is made the same way,
  with its walls curved by the [points file](contraction.md).
- **Printing:** stand each piece on its screw flange, joint face down on the bed. That leaves the screw-head face flat and
  the clearance holes vertical. The insert flange is then on top, with its joint face up. Give its underside a 45°
  chamfer, from the wall out to the flange edge (12 out, 12 down), so it prints without supports. Nothing sits on that
  underside.
- **Length:** a piece can be up to about 250 long (the bed height is 256).
- **Joining: a printed tongue and groove, glued with epoxy ([D-033](../../DECISIONS.md), owner, 2026-11-30; glue
  bought 2026-11-30).**
  - **Tongue on one seam face, groove on the other, at the same end of every piece.** The four pieces stay identical
    (one model, printed four times), every seam gets one tongue and one groove, and a piece put in the wrong way
    meets tongue against tongue and won't close.
  - **Sizes (Proposed, agent, 2026-11-30; tested by [Test 5](coupons.md#test-5-the-seam-strip-2026-12-31), printing 2026-12-31):** tongue `tongue_w` 1.0 wide, standing `tongue_out` 1.5 out of
    the face, from 1.0 to 2.0 out from the inside face. Groove `groove_w` 1.3 wide and `groove_depth` 1.8 deep, from
    0.85 to 2.15. That leaves 0.15 each side and 0.3 at the tip for the epoxy, and 0.85 of plastic beside the groove:
    two lines from a 0.4 mm nozzle, the joint's weak point. Both run the full length of the seam, through the flanges,
    from the bed to the top as printed, so they need no supports and no drilling.
  - **Drawing it in Fusion:** on one seam face, sketch a rectangle 1.0 wide, 1.0 out from the inside edge, bottom to
    top; extrude it 1.5 outward (Join). On the other seam face, a rectangle 1.3 wide, 0.85 out from the inside edge;
    extrude it 1.8 into the piece (Cut). On the curved pieces (inlet ring, D2), project the face's inside edge and offset
    it (1.0 and 2.0 for the tongue, 0.85 and 2.15 for the groove), joining the ends with short lines. C3's mist-port
    piece is its own model: give it the tongue on the same end as the other three.
  - **Glue: J-B Weld ClearWeld 5 Minute Epoxy** (owner, bought 2026-11-30: 50112-2, two 25 ml syringes). The package
    gives: sets in 5 minutes, cures in 1 hour, 3900 psi, dries clear, gap filling, most plastics. About 10–15 ml for
    every seam and the joint at 82, with mixing waste (estimate), so the two syringes are plenty.
    - **Five minutes is the limit, so first (Proposed, agent):** rehearse the halves step dry with a stopwatch: coat four
      faces, close, tape, check both diagonals. Under about 4 minutes is fine. Rehearse the joint at 82 the same way.
      Then glue the two Test 5 strips with ClearWeld as the real test (the owner will
      probably try them dry only, 2026-12-31, so do this before the first real chamber).
    - **If a rehearsal is too slow,** use a slow epoxy for that step, for example J-B Weld Original (sets in 4–6 h; a
      thick paste, so check on the Test 5 strips that the tongue still goes fully in). Devcon 2 Ton (working time 8–12 min, ITW data
      sheet) was the first suggestion but was hard to find on Amazon (2026-11-30).
    - **Not:** foaming polyurethane glue (Gorilla Glue's original), super glue, or J-B Weld 50133 Plastic Bonder (a
      two-part urethane; the owner chose epoxy).
  - **Gluing, in order (Proposed, agent, 2026-11-30):**
    1. Dry-fit the four pieces with tape on a flat surface: flanges flat, inside seams flush to a fingernail. Shave off
       any lip along the bottom edge, where the first layers spread.
    2. Wipe the seam faces with 99 % isopropyl alcohol and let them dry; no acetone, and don't touch them after
       ([Parodo2025 notes](../../resources/notes/Parodo2025.md)).
    3. Cover the flat surface with packing tape or baking paper so squeeze-out can't stick the part down. Gloves on
       (epoxy can cause a skin allergy), window open.
    4. **Glue two pairs first, then the two halves.** The last piece can't be added to the other three, because its two
       seams would close in two directions at once and the tongues block that. Mix a fresh small batch for each step.
       Thin coat on both faces, then push the tongues fully home first, within about 2 minutes of mixing: that part
       can't wait. Screw-flange faces down on the surface so they end up in one plane, tape across the outside, and
       wipe the squeeze-out off the inside with an alcohol-damp paper towel while it is still soft.
    5. After step 2, the two inside diagonals should match (353.6 for the 250 square). Leave it 24 hours before bolting or
       sanding.
    6. Check the insert-flange face with a straightedge, then sand the inside seam flush (220 → 400 grit).
  - **Replaced (2026-11-26 plan, Proposed, superseded by D-033):** two Ø1.9–2.0 holes 6 deep in each flange of each
    seam face, at 130 and 136 from the centre line, holding 1.75 mm filament pins (four per seam), glued with 5-minute
    epoxy. This stays the fallback if Test 5 fails, with the pins glued into one face first so it is the male face.
- **The S-tap section:** each piece carries one tap about 20 from its seam, at the S station's position along the
  chamber. The boss and the drilling are as tested on coupon C4.

## Still open

1. **The tongue-and-groove fit** from Test 5, and whether a 4.1 insert holds a firmly tightened screw. The hole sizes are
   settled (2026-12-31), except the owner's word on keeping the bolt holes at 3.4.
2. **The settling chamber's sections and the screen joints** (settling-chamber sheet, next), with the S ring's position:
   after the last screen (Barlow1999 notes) and at least about 70 before the contraction (Morel1975 notes). So the last
   screen sits at least about 100 before the contraction (Proposed).

Sources: D-005, D-013, D-022 and D-023 in [DECISIONS.md](../../DECISIONS.md);
[Barlow1999 notes](../../resources/notes/Barlow1999.md); [Morel1975 notes](../../resources/notes/Morel1975.md);
[buy list](../../docs/buy_list.md) §2 and §5.

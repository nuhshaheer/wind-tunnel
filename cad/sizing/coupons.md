# Test coupons: print these before any big part

**Status: C1–C4 printed and tried by the owner (2026-12-31; [results](#results-of-test-1-to-test-4-owner-2026-12-31)). C5 is now a small wall strip, `Test 5`: drawn, checked and printing ([below](#test-5-the-seam-strip-2026-12-31)). C6 and C7 not drawn. Sizes Proposed (agent, 2026-11-26) unless a result below settles them.** These are small, quick prints that settle hole sizes and techniques before kilograms
of PLA go into the tunnel (TODO P1, D-017). Print them in the same PLA, with the same settings (layer height, wall
count, infill, temperature) as the real parts, and **write the settings down**: a hole size only holds for the settings it
was printed with. The results replace the starting values in the [flange sheet](flanges.md). All dimensions are in mm.

Mark each hole's size beside it (for example "3.9") so the pieces can't get mixed up. Cut the text in, not raised: C2 has
to sit flat on C1 (2026-12-29). Marking only the smallest hole is enough, because the sizes go up in order from it.

**Names (2026-12-29):** the files and the owner call C1–C4 **Test 1 to Test 4**. "C1–C4" was mistaken for the
contraction, and C1–C3 are also the settling chamber's sections. Use "Test 1" to "Test 4" with the owner.

| Coupon | What it settles | Shape | Holes / features to try | Pass test |
|---|---|---|---|---|
| **C1: insert holes** | the hole for the M3 × 5 heat-set inserts | block 60 × 16 × 8, holes vertical (opening up) | Ø3.8, 3.9, 4.0, 4.1, each 6 deep, centres 14 apart | Press each insert in with the T18 insert tip (start about 200–220 °C for PLA and adjust), straight down until flush; let it cool. **Pass:** it went in straight and flush, the plastic didn't bulge around it, and an M3 screw tightened firmly doesn't spin it. Too small a hole tilts or bulges; too big a hole lets the insert spin. Pick the best |
| **C2: screw holes and the joint stack** | the clearance hole, the screw length, the tape | plate 60 × 16 × 6 | Ø3.3, 3.4, 3.5, centres 14 apart | **Pass:** an M3 screw drops through by hand without much wobble (3.4 expected). Then stack C2 on C1 with a strip of the foam tape between them and screw the chosen M3 into an insert: about 4 mm of thread should engage, and the screw must not bottom out in the hole |
| **C3: magnet pockets** | the pocket for the 8 × 2 mm magnets (panels, D-014) | plate 50 × 16 × 4 | pockets Ø8.2, 8.3, 8.4, each 2.2 deep | **Pass:** a magnet presses in snugly and sits flush or just below the surface. A drop of super glue is fine if it's loose. Mark the poles (one flipped magnet repels) |
| **C4: pressure tap** | the tap boss, the stub fit and the drilling | plate 40 × 40 × 3 (the wall), with three bosses about Ø8 × 8 on one face; **print it standing on an edge** (agent, 2026-11-27), so the bosses stick out sideways as they do on C3, whose corner pieces print standing on their back flange | sockets for the 1/8 in (3.18) brass tube: Ø3.2, 3.3, 3.4, each stopping 1.5–2 short of the other face (the duct's inside), with a small pilot dimple on the inside face at each tap | From the inside face, drill through with a 0.8–1.0 bit in the pin vise, square to the face. Flatten the inside edge with 400–600 wet/dry on a flat block. Push in a 20 mm brass stub (cut with the tube cutter) and seal it with a drop of glue. **Pass:** under a magnifier the hole is round and has no burr or rounded edge; the stub is square and doesn't leak (cover the hole with a finger and suck gently on the tube) |
| **C5: corner-piece slice** (replaced 2026-12-31 by [Test 5](#test-5-the-seam-strip-2026-12-31) and the first two real C2 corners) | the real corner piece from your CAD, before a full-length print | your settling-chamber L piece, cut to about 30 long (screw flange, a short wall, insert flange with its chamfer); print **two** | everything in the flange sheet: the chamfer, the tongue and groove (D-033), insert and clearance holes, the bolt pattern. For the joint at 82 (D-032), add one Ø2.0 × 5 hole in the screw-flange face and try a 1.75 filament pin in it | **Pass:** the chamfer prints cleanly without supports. One copy's tongue slides into the other's groove with light hand pressure, with no forcing and no rattle (too tight: sand the tongue, or make the groove 1.4; loose: 1.2). Glued with the ClearWeld epoxy (D-033; rehearse the halves step with a stopwatch first), the two sit square on a flat surface. After a day's cure, try to snap them at the seam: the plastic should break beside the glue line, not along it. Bolted face to face with foam tape, the inside walls line up within about 0.2 (feel with a fingernail; check with a straightedge) |

## As drawn (2026-12-29)

Drawn by the owner, exported to `cad/main cad files/` and measured with `scripts/check_mesh.py`. Each is one closed body
and matches the table above. Printed 2026-12-31 (results below).

| File | Body | Holes, centres 14 apart (C4: 12) | Mark |
|---|---|---|---|
| `Test 1.3mf` (C1) | 60 × 16 × 8 | Ø3.8, 3.9, 4.0, 4.1, each 6 deep, 2 left below | "3.8", beside its hole |
| `Test 2.3mf` (C2) | 60 × 16 × 6 | Ø3.3, 3.4, 3.5, through | "3.3", beside its hole |
| `Test 3.3mf` (C3) | 50 × 16 × 4 | pockets Ø8.2, 8.3, 8.4, each 2.2 deep, 1.8 left below | "8.2", beside its pocket |
| `test 4.3mf` (C4) | plate 40 × 40 × 3, three bosses Ø8 × 8 | sockets Ø3.2, 3.3, 3.4, each 9 deep, 2 left to the other face; a dimple Ø1 × 0.5 behind each | "3.2", above its boss |

The marks are cut 1.0 deep (0.5 was asked for; fine as is).

**Printing (Proposed, agent, 2026-12-29).** C1–C3: flat, holes up, no supports. C4: standing on the edge furthest from
its mark, with a brim (the plate is only 3 thick) and supports from the build plate only, because the undersides of the
bosses hang in the air; no support inside the sockets. Settling chamber C3's bosses stick out sideways the same way, so
note how the undersides come out.

## Results of Test 1 to Test 4 (owner, 2026-12-31)

**Print settings** (the agent's proposal, taken by the owner): P1S, 0.4 nozzle, Bambu's "0.20mm Standard" with **0.2
layers, 4 walls, 15 % grid infill**, Generic PLA profile (nozzle 220 °C, textured PEI plate 55 °C). Tests 1–3 flat, holes
up, no brim or supports; Test 4 standing on its edge, 5 brim, tree supports from the plate only. Bambu Studio project:
`cad/print plates/Test pieces 1-4.3mf`. The filament's brand was not recorded. These sizes hold for PLA with these
settings only; a PETG-CF part that takes inserts needs its own check.

| Test | Owner's result | Size used now | Not done or not reported |
|---|---|---|---|
| 1, inserts | All four heated in well, but only **4.1** ended flush; 3.8, 3.9 and 4.0 "were too tight and pushed up too much material" | `ins_hole_d` **4.1** (owner) | Whether the insert holds when a screw is tightened firmly in it. 4.1 was the largest hole on the piece, so a bigger one was not tried. Which T18 tip was used |
| 2, bolt holes | "3.3 works" | `clr_d` **stays 3.4** (Proposed, agent: 12 screws through one glued joint need more slack than one screw in one hole, and nothing has to be redrawn; the owner has not answered) | The stack with the foam tape and an M3 × 12 |
| 3, magnets | "8.2 works well" | `mag_d` **8.2** (owner) | |
| 4, tap | "3.4 works the best" | `tap_sock_d` **3.4** (owner) | Drilling from the dimple, gluing a stub, the leak test. How the bosses' undersides came out |

These are fits judged by hand, not measurements. The holes were not measured with calipers.

## Test 5: the seam strip (2026-12-31)

**Replaces C5 (owner: "yes lets do the tiny test 5").** The owner asked why C5 was needed. The 30 tall slice would have
used only about 15 % less plastic than a whole C2 corner (about 86 against 101.5 cm³), so the agent proposed splitting its
job in two:
- **`Test 5.3mf`:** a plain strip of wall, 40 long × 3 thick × 30 tall, with the real tongue on one end and the real
  groove on the other. Print two, standing, so the layers run along the seam as on the corners.
- **The rest of C5** (the chamfer without supports, both flanges, the bolt pattern, the full-size fit) is checked on
  **the first two real C2 corners**, which are kept if they are good.
- **The Ø2.0 × 5 pin hole** (D-032) is no longer covered: it needs its own small test before the contraction is printed.

**As drawn (checked 2026-12-31):** one closed body, 3.575 cm³; tongue 1.0 wide, 1.5 out, centred; groove 1.3 wide, 1.8
deep, centred, leaving 0.85 each side; both full height. Matches the flange sheet. **Printing** from
`cad/print plates/Test 5 x2.3mf`: same settings as above, no supports and **no brim** (the slicer put brim lines inside the
groove); slicer estimate about 29 min and 8.6 g for two.

**Pass, dry:** pushed straight in (as the corners close, not slid along), the ends meet with no gap under light hand
pressure, nothing rattles, the seam is flush, and the 0.85 lips don't crack after a few tries. Too tight: groove 1.4;
loose: 1.2. The real seams are up to 125 long, so "a bit tight" counts as too tight.

**Glue:** the owner will probably try it dry only (2026-12-31). So the glued strength and the 5-minute working time stay
untested. Keep both strips and glue them as a practice run before the first real chamber is glued.

## Later coupons (wait on other sheets or parts)

- **C6: sting hole and sting-lock clamp:** the fit of the 1/8 in brass sting in the printed mount (D-015), and the 5.0
  bore of the sting shield, where the sting must never touch. Waits on the balance sheet. On Test 4, printed sideways in
  PLA, the 1/8 in brass tube fitted best at Ø3.4 (2026-12-31), so C6 should go up to at least 3.5.
- **C7: fan ring socket:** the socket's full depth (about 30 tall, with its floor ledge, four slots and the lip at
  the mouth), in PETG-CF, sized from the measured collar ([D-035](../../DECISIONS.md); sizes in the
  [README](README.md)). Wrap the collar in the neoprene, push the socket on with the clamp loose, then tighten.
  **Pass:** it slides on by hand with the clamp loose, sits square on the collar's tip, and holds firmly once tightened,
  with no finger cracked. ~~Waits on the collar's outside diameter 27 from its tip.~~ Since 2026-12-16 the socket is
  straight, Ø150.5 inside (note on [D-035](../../DECISIONS.md)), so C7 can be drawn and printed once the ring passes
  its check. **The ring passed on 2026-12-29, so C7 can be drawn now.**

## Record the results

For each coupon, record the printer settings, the chosen size and anything odd (photos help). The agent then updates
the flange sheet, and the drawings once they are rebuilt.

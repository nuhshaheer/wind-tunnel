# Sizing: dimension sheets and points files for the CAD

Build step 1. The owner draws every tunnel part in Fusion 360 ([D-017](../../DECISIONS.md)). This folder holds what the
agent supplies for it: one dimension sheet per printed part, the contraction's points file, and the scripts that
compute them (Python standard library; run from the repository root). Each sheet gives a status for every value:
Proposed, Tentative, Accepted or TBD. Exported models go in `cad/`, not here.

| Part | Sheet | Files | Status |
|---|---|---|---|
| Contraction (item 30) | [contraction.md](contraction.md) | `contraction.py` → `contraction_wall_fusion_cm.csv`, `contraction_wall_mm.csv` | Inside shape (D-022) and split (D-023) Accepted, 2026-11-26; flanges Proposed |
| Flanges, bolted joints, glued corner pieces (items 95–98) | [flanges.md](flanges.md) | | Split Accepted (D-023); joining Accepted (D-033, 2026-11-30: tongue and groove, epoxy; J-B Weld ClearWeld bought); flange sizes, bolt patterns and tongue-and-groove sizes Proposed |
| Fan inlet ring and diffuser (items 10–13) | [diffuser.md](diffuser.md) | `profiles.py` → `diffuser_rail_flats_cm.csv`, `diffuser_rail_diagonal_cm.csv`, `profiles_mm.csv` | Screens and length Accepted (D-026); shape Proposed |
| Settling chamber, honeycomb, S taps (items 20–24) | [settling_chamber.md](settling_chamber.md) | | Spacing Accepted (D-027); details Proposed |
| Test section (items 40–49) | [test_section.md](test_section.md) | | Layout, window and taps Accepted (D-024, 2026-11-26); details Proposed |
| Floor inserts, shield, sealed box, balance module, image sting (items 53–75) | [balance.md](balance.md) | `profiles.py` → `shield_section_cm.csv` | Box (D-028) and image sting (D-029) Accepted; sizes Proposed |
| Heights, feet, fan stand, probe stand, small parts | [supports.md](supports.md) | | Fan (D-025) and probe route (D-030) Accepted; the rest Proposed |
| Test coupons | [coupons.md](coupons.md) | | C1–C4 (Test 1–4) printed and tried 2026-12-31: insert hole 4.1, magnet pocket 8.2, tap socket 3.4; C5 replaced by the small `Test 5`, printing; C7 can be drawn; C6 later |

Every part of the tunnel now has a sheet (2026-11-26). Order to draw: coupons C1–C5 first, then the contraction, test
section, settling chamber, diffuser, balance and supports. The fan ring is finished (2026-12-29).
The owner started on 2026-11-26 from the fan end instead: the diffuser, the fan ring (on the 6 in placeholder) and
settling chamber C1. The coupons are still printed before any big part, and the sizes they settle change only the
parameters below.

## Fusion user parameters (Proposed, agent, 2026-11-26)

Enter these once in Fusion (Modify → Change Parameters → User Parameters, unit mm) and draw every coupon and part from
them. When a coupon settles a size, change the one parameter, and every hole of that kind updates. The values are the
sheets' starting values. The coupon named beside each one replaces it.

| Name | Value | What it is | Settled by |
|---|---|---|---|
| `wall` | 3 | wall thickness | Proposed ([flange sheet](flanges.md)) |
| `flange_w` | 12 | flange, beyond the wall's outside | Proposed |
| `bolt_off` | 6 | bolt line, beyond the wall's outside | Proposed |
| `ins_fl_t` | 8 | insert flange thickness (upstream end of every section) | Proposed |
| `scr_fl_t` | 6 | screw flange thickness (downstream end) | Proposed |
| `chamfer` | 12 | 45° chamfer under the insert flange (12 out, 12 down) | Proposed |
| `ins_hole_d` | **4.1** | hole for the M3 × 5 heat-set inserts. Was 4.0 | settled by Test 1 (owner, 2026-12-31; PLA, [settings](coupons.md#results-of-test-1-to-test-4-owner-2026-12-31)); a tightened screw not reported yet |
| `ins_hole_depth` | 6 | its depth | as on Test 1 |
| `clr_d` | 3.4 | M3 clearance hole | Test 2: 3.3 already works (owner, 2026-12-31); 3.4 kept for slack (Proposed, agent) |
| `pin_d` | 2.0 | holes for the 1.75 mm filament pins at the glued joint at 82 (J220, D-032) | its own small test, before the contraction is printed (Test 5 doesn't cover it) |
| `pin_depth` | 5 | their depth (J220). The corner-piece seams use the tongue and groove below instead of pins (D-033) | the same test |
| `tongue_w` | 1.0 | tongue in one seam face of each corner piece, full length (D-033) | Test 5 |
| `tongue_out` | 1.5 | how far it stands out of the face | Test 5 |
| `tongue_off` | 1.0 | from the inside face to the tongue (so it spans 1.0 to 2.0) | Test 5 |
| `groove_w` | 1.3 | groove in the other seam face (0.15 clearance each side) | Test 5 |
| `groove_depth` | 1.8 | its depth (0.3 at the tip for epoxy) | Test 5 |
| `groove_off` | 0.85 | from the inside face to the groove (so it spans 0.85 to 2.15) | Test 5 |
| `mag_d` | **8.2** | pocket for the 8 × 2 magnets. Was 8.3 | settled by Test 3 (owner, 2026-12-31) |
| `mag_depth` | 2.2 | its depth | as on Test 3 |
| `tap_sock_d` | **3.4** | socket for the 1/8 in brass tap stub. Was 3.3 | settled by Test 4 (owner, 2026-12-31) |
| `tap_sock_depth` | 9 | from the boss's outer end, leaving 2.0 to the duct's inside | as on Test 4; the leak test is still to do |
| `tap_boss_d` | 8 | pressure-tap boss | as on Test 4 |
| `sc_in` | 250 | settling chamber inside, square | D-022 (Accepted) |
| `ts_in` | 100 | test section inside at the contraction exit | D-008 (Accepted) |
| `con_len` | 250 | contraction length | D-022 (Accepted) |
| `dif_len` | 175 | diffuser length: the curve. The drawn part is 189 with its two end flanges added (owner, 2026-11-26) | D-026 (Accepted) |
| `fan_in_d` | **142** | diffuser inlet, inside diameter: 1 over the S6 collar's **inside** diameter (141 at its tip), so the air sees no step up. Was 152 | Accepted, D-034 (owner, 2026-12-15) |
| `collar_d` | **145** | the S6 collar's **outside** diameter at its tip: 144.5–145 by calipers, several times (owner, 2026-12-15; a tape wrap gave 143.5). It widens toward the fan, to about 147 over about 42 (owner's estimate from a caliper reading, 2026-12-16). Was the 152.4 placeholder | measured at the tip; the outside 27 in from the tip is no longer needed (straight socket, 2026-12-16); coupon C7 tests the fit |
| `neo_t` | 1.6 | the neoprene wrap, one layer of 1/16 in | on hand (buy list §1) |
| `ring_clear` | 0.5 | print clearance on the socket's diameter | coupon C7 |
| `side_bolt` | 45 | J250 side bolts, distance from the seam (from the middle of the side) | Proposed |

**Fan inlet ring socket** (item 10, owner's design, 2026-11-08). **Drawn and checked 2026-12-29
([diffuser sheet](diffuser.md#as-drawn-2026-12-29)).** How its sizes came about: **to redraw from the measured collar (2026-12-15,
[D-034](../../DECISIONS.md)):** the collar is 145 outside at its tip and widens toward the fan, so a plain straight socket
fits it at one depth only (a slotted one, squeezed by the clamp, takes up the difference: 2026-12-16 below). The socket's floor becomes a ledge stepping in to the Ø142 bore, so the collar's tip rests
on it (the drawn step to Ø152 would let a Ø145 collar slide through). **It is slotted and held by one of the S6's own
clamps ([D-035](../../DECISIONS.md), owner, 2026-12-15).** Proposed (agent, 2026-12-15):
- PETG-CF, so it doesn't creep under the clamp. 3 wall. Prints standing on its screw flange, socket up, slots vertical.
- **Straight since 2026-12-16 (note on [D-035](../../DECISIONS.md); the owner edited the existing socket):** Ø150.5
  inside, Ø156.5 outside, 27 deep. The collar is 145–147 wherever the socket covers it (the owner's caliper-based "about
  147 over about 42"), so with 2 × `neo_t` this leaves about 0.3–1.0 of room near the mouth and about 2.3 at the tip,
  closed by the clamp through the slots. The first proposal (2026-12-15) was tapered: 148.5 at the floor, the measured
  collar + 3.7 at the mouth (about 150–150.7).
- Four slots, 3 wide, from the mouth to 5 above the floor (22 long), 90° apart, so the floor stays a whole ring.
- A lip around the mouth, Ø158.5 (1 out) and 2 long, so the clamp can't slide off.
- The floor: a ledge stepping in to the Ø142 bore (D-034), so the collar's tip rests on it.
- Then the outside runs **straight at Ø156.5 down to the round screw flange: Ø178 with 6 × Ø3.4 on Ø166, 6 thick**
  (owner, 2026-12-16, note on D-034). Bolts on the 2026-12-15 Ø160 circle were blocked: the M3 heads (Ø5.5) overlapped
  the socket's outside by 1.0, so no screw could go in from the fan side. On Ø166 they clear the socket by 2.0 and the
  lip by 1.0.
- 40 long overall: socket 27, then 7 to the flange, then the 6 flange.
- Neoprene: one layer round the collar is about 455 long (145 × π), so two pieces of about 228 from the 12 in sheets.

The figures below are the 6 in placeholder's (2026-11-26):
- Inside Ø = `collar_d + 2*neo_t + ring_clear`, 28 deep: 156.1 with the 6 in placeholder, outside Ø 162.1.
  **Drawn 27 deep** with a 1 mm floor (owner, 2026-11-26; [diffuser sheet](diffuser.md#as-drawn-2026-11-26)).
- Outside Ø = inside Ø + `2*wall`: the wall is added outside the hole, never taken from it.
- The owner's first figure, 6.25 in (158.75), is not used. On a 150 collar it would leave about 4.4 per side against
  1.6 of neoprene, so the fan would sit loose.
- **As exported (2026-11-27, `scripts/check_mesh.py`):** the socket is drawn Ø156.2, 0.1 wider than the 156.1 above;
  the outside is Ø162.1 as sized. The 2026-11-26 check read "156.12" because it sized circles by their area, which
  reads about 0.05 % small. Harmless for now: the socket is redrawn from the S6's measured collar.

Derived positions for a 250 mm section, measured from its centre line: inside face 125, wall outside 128, bolt line 134,
flange edge 140. In Fusion: `sc_in/2`, `sc_in/2 + wall`, `sc_in/2 + wall + bolt_off`, `sc_in/2 + wall + flange_w`.

## Curves without importing points (2026-11-26)

Fusion has no built-in tool that draws a curve from an equation. Two of the three curves here don't need one, because
they are exactly Bézier curves, which Fusion's **Control Point Spline** draws natively. Their control points can be
dimensioned with the parameters above.

| Curve | Spline | Control points | Sheet |
|---|---|---|---|
| Contraction wall, 5th order (D-022) | degree 5, 6 points | x every `con_len/5`; y = `sc_in/2` for the first three, `ts_in/2` for the last three | [contraction.md](contraction.md) |
| Diffuser rails, S-curve (D-026) | degree 3, 4 points per rail | x every `dif_len/3`; y = h0, h0, h1, h1 | [diffuser.md](diffuser.md) |
| Sting-shield section, NACA 4-digit | none exact (the thickness formula has a square root) | use [`shield_section_cm.csv`](shield_section_cm.csv) (68 points, far finer than the printer) | [balance.md](balance.md) |

`contraction.py` and `profiles.py` print these control points and check them against the equations (they agree to about
10⁻¹³ mm, i.e. exactly). Always check one point in Fusion against the sheet's check value.

For a future curve with no exact form, there are two routes: import points (ImportSplineCSV, as now), or a third-party
add-in such as CodeReclaimers' free "Equation Driven Curve" (not tried). It also makes a spline through computed
points, so it is no more exact than an import.

## Checking the exports (2026-11-27)

Every export in `cad/main cad files/` is checked against its sheet by measuring the mesh, never from screenshots
(procedure: `/check-cad`, [.claude/skills/check-cad/SKILL.md](../../.claude/skills/check-cad/SKILL.md)):

```bash
python scripts/check_mesh.py info   "cad/main cad files/Settling Chamber 2.3mf"   # bodies, closed, size, bed fit
python scripts/check_mesh.py layers "cad/main cad files/Settling Chamber 2.3mf"   # flanges, holes, chamfers, curves
python scripts/check_mesh.py match  "cad/main cad files/Settling Chamber 1.3mf" -114 "cad/main cad files/Settling Chamber 2.3mf" 5
python scripts/check_mesh.py corners "cad/main cad files/Settling Chamber 2 Corner.3mf" "cad/main cad files/Settling Chamber 2.3mf" -39 -24 -5 1
```

`corners` (2026-12-31) closes a section from its four corner pieces and compares it with the whole one. Bambu Studio
projects ready to slice are in `cad/print plates/`.

It reproduces the 2026-11-26 checks of the first four exports (the honeycomb's 1,777 cells at 6.000 across the flats,
6.400 apart; C1's flanges, holes and straight chamfer; the diffuser curve at x = 43.75, 87.5 and 131.25, to 0.001), and
reads holes at their drawn size (Ø4.000 and Ø3.400) where the old area method read 3.98 and 3.38.

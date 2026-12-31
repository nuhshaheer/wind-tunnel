# 2026-12-31: First test prints, chamber corner pieces

- **Session ID:** 6ee6707d-a38c-47cc-ad71-00effdb04d1b (scratchpad folder `073996407489`)
- **Agent:** Claude Opus 5.6 (Claude Code, VS Code extension)
- **Commit:** not committed yet

## 1. Starting state and objective

`/catchup`: `UP_TO_DATE` at `d8eae4c` (the 2026-12-30 wrap, committed and pushed by the owner). No local changes.
`check_docs.py` 0 failures, 0 warnings; 35 tests passed (9.1 s).

Discrepancies found at the catch-up, corrected at this wrap:
- PROJECT_STATUS.md, SESSION_LOG.md and the 2026-12-30 log still called that session "not committed yet".
- The print settings the coupons ask for had not been recorded anywhere.

Objective (owner): "should i get those tests started?", then the CAD in order: screen 12a's frame and the settling
chamber's corner pieces.

## 2. Work completed

- **A Bambu Studio plate with Tests 1–4**, made by the agent at the owner's request with the settings it had proposed
  ("ill go with your settings, 0.2mm 4 walls 15% infill"). The owner printed it.
- **The owner tried Tests 1–4 and chose the hole sizes** (§6).
- **Screen 12a's frame** drawn by the owner (`Frame 1.3mf`) and checked. Passed first time.
- **Settling chambers C1, C2 and C3 cut into corner pieces** by the owner from the agent's steps, and checked. C3 is two
  models: one with the mist port, three without.
- **Every insert hole drawn so far changed from Ø4.0 to Ø4.1**, and C3's tap sockets to Ø3.4 and 9 deep.
- **Coupon C5 replaced by `Test 5`**, a small seam strip, after the owner asked "why do we need to make this?". Drawn,
  checked, put on a plate and printing when the session ended.
- **`corners` added to `scripts/check_mesh.py`** at the wrap (two tests), from the session's scratch scripts, so the fit
  results below can be rerun. `/check-cad` updated.
- Questions answered: why Test 4 has dimples (they start the drill) and prints on its edge (as C3's bosses will); how many
  screen frames there are (five places, three shapes, two halves each: round, middle, and square for three places); whether
  C3 could be halves (§6).

## 3. Files and equipment affected

- Owner's exports, new: `Frame 1.3mf` (11:27), `Settling Chamber 1 Corner.3mf` (11:38, then 17:03), `Settling Chamber 2
  Corner.3mf` (11:49, then 17:04), `Settling Chamber 3 Port Corner.3mf` (13:57, 16:39, 16:51), `Settling Chamber 3
  Corner.3mf` (two spaces before "Corner" in the real name; 13:59, 16:38, 16:51), `Test 5.3mf` (17:11).
- Owner's exports, changed: `Wide Angle Diffuser.3mf` and `Contraction Part 2.3mf` (17:05; insert holes only).
- Agent, new: `cad/print plates/Test pieces 1-4.3mf`, `cad/print plates/Test 5 x2.3mf`.
- Agent, code: `scripts/check_mesh.py`, `tests/test_check_mesh.py`, `.claude/skills/check-cad/SKILL.md`.
- Documents: `PROJECT_STATUS.md`, `TODO.md`, `DECISIONS.md` (notes on D-013, D-032, D-033), `README.md`, `CLAUDE.md`,
  `docs/experimental_setup.md`, `docs/shopping_list.md`, `docs/drawings/README.md`, the sheets `coupons.md`, `README.md`,
  `flanges.md`, `settling_chamber.md`, `diffuser.md` and `contraction.md` in `cad/sizing/`, `SESSION_LOG.md`, the
  2026-12-30 log (commit backfill) and this log.
- Equipment: the P1S printed Tests 1–4. The S6 was not reported as run.

## 4. Experimental procedures performed

By the owner, by hand, no instruments: M3 × 5 inserts heated into Test 1's four holes; an M3 screw tried in Test 2; an
8 × 2 magnet in Test 3; the 1/8 in brass tube in Test 4. One print, one try per hole. The agent did no physical work.

## 5. Commands and scripts executed

```bash
python scripts/sync_status.py --fetch
python scripts/check_docs.py
python -m unittest discover -s tests

# every export: info and layers; then, for example
python scripts/check_mesh.py match "cad/main cad files/Frame 1.3mf" 1 "cad/main cad files/Fan to Tunnel Joint.3mf" 37
python scripts/check_mesh.py match "cad/main cad files/Frame 1.3mf" 1 "cad/main cad files/Wide Angle Diffuser.3mf" -5
python scripts/check_mesh.py match "cad/main cad files/Settling Chamber 1 Corner.3mf" 5 "cad/main cad files/Settling Chamber 2 Corner.3mf" -39 --rotate 90
python scripts/check_mesh.py cut "cad/main cad files/Settling Chamber 3 Port Corner.3mf" -126.95 -127.05 -132.5 -138.5 --axis y --list

# four corner pieces against the whole section (run at the wrap on the final exports, about 4 s in all)
python scripts/check_mesh.py corners "cad/main cad files/Settling Chamber 1 Corner.3mf" "cad/main cad files/Settling Chamber 1.3mf" -114 -60 -14.5 -10.5 -5 1
python scripts/check_mesh.py corners "cad/main cad files/Settling Chamber 2 Corner.3mf" "cad/main cad files/Settling Chamber 2.3mf" -39 -24 -10.5 -5 1
python scripts/check_mesh.py corners "cad/main cad files/Settling Chamber 3 Port Corner.3mf" "cad/main cad files/Settling Chamber 3.3mf" -89 -70 -57.1 -45 -17.2 -10.5 -5 1 5 --rest "cad/main cad files/Settling Chamber 3  Corner.3mf"
```

**How the print plates were made** (a scratch script, not kept; make it a kept, tested script the next time a plate is
needed, since the two C2 corners will be the third):
- A 3MF project is a zip: `3D/3dmodel.model` (the exports' vertices and triangles copied unchanged, one object each, a
  build transform per copy), `Metadata/model_settings.config` (names, per-object brim and support, the plate) and
  `Metadata/project_settings.config` (JSON).
- The settings come from Bambu Studio's own profiles in `C:/Program Files/Bambu Studio/resources/profiles/BBL`, following
  each file's `inherits` and `include`: machine "Bambu Lab P1S 0.4 nozzle", process "0.20mm Standard @BBL X1C", filament
  "Generic PLA". Changed: `wall_loops` 4 (0.2 layers and 15 % infill are already the profile's).
- Transforms (3MF row form): flat, `1 0 0 0 1 0 0 0 1 x y 0`; Test 4 on its edge, `0 1 0 0 0 1 1 0 0 x y 20`; Test 5
  standing, `0 0 1 1 0 0 0 1 0 x y 0`.
- Then, in the output folder (Bambu Studio 2.7.1 crashes if it slices and saves in one go, §8):

```bash
"C:/Program Files/Bambu Studio/bambu-studio.exe" --outputdir OUT --export-3mf saved.3mf OUT/draft.3mf   # save the project
"C:/Program Files/Bambu Studio/bambu-studio.exe" --slice 0 --outputdir OUT OUT/saved.3mf                 # test-slice it
```

  The G-code was then read back: sizes, layers, brim and support positions (G-code Y is the bed's Y minus 2 on the P1S).

## 6. Measurements and results

**Test pieces 1–4** (owner, by hand; Preliminary: one print, no calipers). P1S, 0.2 layers, 4 walls, 15 % grid infill,
Generic PLA profile, 220 °C, textured PEI plate 55 °C; filament brand not recorded. Slicer estimate for the plate: about
1 h, 20.6 g.

| Test | Owner's words | Size chosen |
|---|---|---|
| 1, inserts | "id go with 4.1 … they all were able to heat well, but only 4.1ended up with a flush result. the others were too tight and pushed up too mcuh material" | Ø4.1 |
| 2, bolt holes | "3.3 works" | 3.4 kept (Proposed, agent) |
| 3, magnets | "8.2 works well" | Ø8.2 |
| 4, tap | "3.4 works the best" | Ø3.4 |

**CAD geometry** (mm, from the meshes; nothing here is printed):

| Part | Result |
|---|---|
| `Frame 1.3mf` | One closed body; Ø142.0 inside, Ø178.0 outside, 2.0 thick; 6 × Ø3.4 on Ø166; 17.98 cm³; 6 of 6 holes with the ring and with the diffuser, offset 0.000 |
| C1, C2, C3 corner pieces | One closed body each: 141.5 × 140 × 125, 50 and 100. Tongue and groove as the flange sheet, full height. 3 × Ø4.1 × 6 and 3 × Ø3.4 each. Details in the [settling-chamber sheet](../../cad/sizing/settling_chamber.md#corner-pieces-as-drawn-2026-12-31) |
| `corners`, all three sections | No overlap and no plastic outside at any height; 0.84 mm² of glue room per seam (1.3 × 1.8 less 1.0 × 1.5). The rest matches the whole sections, except C3 at z = −17.2, where the taps were deepened and widened on purpose |
| C3's straight chamfer | The outer edge is on a straight 45° line at seven heights (z −11.5 to −0.5), although `layers` calls it curved |
| Diffuser, `Contraction Part 2` | Only the insert holes changed: 6 and 12 × Ø4.1; volumes 606.707 → 606.684 and 484.021 → 483.976 cm³, exactly the wider holes |
| `Test 5.3mf` | One closed body, 40 × 3 × 30 plus the tongue, 3.575 cm³; slicer estimate for two, without a brim: 28 min 47 s, 8.6 g |

**Halves for C3 (owner's idea) don't fit:** half a section is 280 × 140 × 100. A numerical search over every tilt needs a
cube of at least 268.7 mm against the printer's 256. The bare walls without flanges (256 × 128 × 100) would just fit a
251.7 mm cube tilted, but only on supports and without the flanges the joints need.

## 7. Tests, calibration checks and validation

- Each export: `info`, `layers`, then `cut`, `match` and the four-piece fit; results in §6. Failed rounds in §8.
- Each plate: test-sliced from the saved file; Test 4 had no support inside its sockets; Test 5 has no brim.
- At the wrap: `python -m unittest discover -s tests` and `python scripts/check_docs.py`: 37 tests OK (35 before, 2 new);
  0 failures, 0 warnings.
- **Not done or not reported:** a screw tightened in the 4.1 insert (asked three times); the foam-tape stack on Tests 1
  and 2; drilling, gluing and leak-testing Test 4; the undersides of its bosses; Test 5's fit (still printing). No
  calibration and no other equipment check.

## 8. Errors, failed approaches and troubleshooting

- **C3's tap sockets were recorded wrongly on 2026-11-27** (that log and the sheet: 1.5 short of the inside face). The whole
  chamber's export measures 3.0 short. Found when the corner pieces were cut open at that depth; now 2.0, like Test 4. A
  check for this is in `/check-cad`.
- **C3's corners took three exports each.** First the old sizes; then the tap's depth was missing on both and the insert
  holes on the port corner; then a pass. In between, the owner said they were exported while the folder still held the
  13:57 and 13:59 files.
- **The agent gave steps for the 30 mm C5 slice before checking it was worth printing:** it saves only about 15 % against
  a whole C2 corner. The owner's question caught it.
- **The agent first told the owner to pick the smallest bolt hole that worked,** then recommended keeping 3.4, because 12
  screws have to line up in one glued joint.
- **`layers` calls the corner pieces' straight chamfers "curved"** (up to 3.5 off). An artefact; cause not traced.
- **Bambu Studio 2.7.1's command line crashes** (exit −1073741819) when it slices and exports a project in one run. Saving
  first and slicing the saved file separately works.
- **A brim on Test 5 put lines inside the groove,** which would have spoiled the fit test; printed without one.
- A stray `result.json` from the agent's own test of the Bambu command line was deleted from the repository root.

## 9. Decisions and reasoning

- **Hole sizes** (owner): inserts Ø4.1, magnets Ø8.2, tap sockets Ø3.4. Notes on [D-013](../../DECISIONS.md) and in the
  register.
- **Test 5 instead of coupon C5** (owner: "yes lets do the tiny test 5"); probably tried dry, without glue. Note on
  [D-033](../../DECISIONS.md). The filament-pin hole then needs its own test (note on D-032).
- **In C3 the tongue goes on the seam nearest the tap,** because the taps sit to one side of each wall's middle. The plain
  corner was made by deleting the port from the port corner, so the two can't differ.
- Proposed, not decided: bolt holes stay Ø3.4.

## 10. Open questions and blockers

- Does the 4.1 insert hold a firmly tightened screw? It was the largest hole on Test 1.
- Test 5's fit: tight, snug or loose?
- Bolt holes 3.4 or 3.3?
- How did the undersides of Test 4's bosses come out, and does the tap seal?
- Which T18 tip was used for the inserts?
- Still open from before: the S6 has not been reported as run and its return deadline is not recorded (arrived by
  2026-12-15); the corner tabs on screen 12d's frame; one stick-on foot's height; the logging sketch's name and sample
  rate; the Mehta1977 Fig. 5 check; the Adafruit library version; the SDP810's High barb; the blockage correction (P1).
- Nothing is blocked.

## 11. Remaining tasks

1. Test 5's dry fit and the screw test on Test 1; then two C2 corners printed as the first real parts.
2. Test 4's drilling and leak test, before C3's corners are printed.
3. CAD: the contraction's inlet ring into corner pieces (curved tongue and groove; steps offered, not given); the
   filament-pin test; the diffuser's cut at x = 87.5 and its back half into corner pieces; frames 12b to 12e and the
   spacers (after the corner-tab answer); the test section; the balance; the supports; coupons C6 and C7.
4. Agent: a kept script for print plates (§5) when the C2 plate is asked for.
5. The S6's run and return deadline; the logging sketch.

## 12. Recommended first task for the next agent

Ask how Test 5 fits (tight, snug or loose, pushed straight in) and whether the 4.1 insert held when a screw was tightened.
If both pass, make the plate for two `Settling Chamber 2 Corner.3mf`, standing on the thin flange (z = −42 down), with
§5's settings and method. If Test 5 is tight or loose, change the groove (1.4 or 1.2) in the four corner files first. Also ask
whether the S6 has been run: its return window may be closing.

## 13. Manual Git commands (as given to the owner)

`sync_status.py --fetch` at this wrap: `UP_TO_DATE` at `d8eae4c` (nothing to pull). Each line works in PowerShell and Git
Bash.

```bash
cd "C:/Users/nuhbm/OneDrive/Desktop/nuhs projects/2 - Wind Tunnel"
git status
git diff
git add PROJECT_STATUS.md TODO.md DECISIONS.md README.md CLAUDE.md
git add .claude/skills/check-cad/SKILL.md scripts/check_mesh.py tests/test_check_mesh.py
git add cad/sizing/README.md cad/sizing/coupons.md cad/sizing/flanges.md cad/sizing/settling_chamber.md cad/sizing/diffuser.md cad/sizing/contraction.md
git add docs/experimental_setup.md docs/shopping_list.md docs/drawings/README.md docs/sessions/SESSION_LOG.md
git add docs/sessions/2026-12-30-fan-joint-finished-and-test-pieces.md docs/sessions/2026-12-31-test-pieces-and-chamber-corners.md
git add "cad/main cad files/Frame 1.3mf" "cad/main cad files/Test 5.3mf" "cad/main cad files/Wide Angle Diffuser.3mf" "cad/main cad files/Contraction Part 2.3mf"
git add "cad/main cad files/Settling Chamber 1 Corner.3mf" "cad/main cad files/Settling Chamber 2 Corner.3mf"
git add "cad/main cad files/Settling Chamber 3 Port Corner.3mf" "cad/main cad files/Settling Chamber 3  Corner.3mf"
git add "cad/print plates/Test pieces 1-4.3mf" "cad/print plates/Test 5 x2.3mf"
git diff --cached --stat
git commit -m "Set hole sizes from test prints; cut chambers into corners" -m "Test pieces 1-4 are printed and tried: insert holes 4.1, magnet pockets 8.2, tap sockets 3.4; bolt holes stay 3.4. Settling chambers C1-C3 are cut into corner pieces with the tongue and groove and close exactly, and screen 12a's frame is drawn. The small Test 5 replaces coupon C5. check_mesh.py gains a corners command that checks four pieces against the whole section."
git push origin HEAD
```

`git diff --cached --stat` should list 30 files (21 changed, 9 new). `git push origin HEAD` sends the commit to GitHub; if
it asks for credentials, run `gh auth status` or sign in through Git Credential Manager.

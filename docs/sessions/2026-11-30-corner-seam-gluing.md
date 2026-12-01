# 2026-11-30: Corner-piece seam gluing (D-033)

Continued to 2026-12-01 after the wrap: the glue was chosen and bought (§2, "After the wrap").

- **Session ID:** 1e417588-092f-45c2-9f49-9811ca1e62ca
- **Agent:** Claude Opus 5.5 (Claude Code, VS Code extension)
- **Commit:** not committed yet

## 1. Starting state and objective

- `/catchup`: `UP_TO_DATE` at `81e1b2a`, which means the owner had pushed the 2026-11-27 session. There were no local
  changes. `check_docs.py` reported 0 failures and 0 warnings, and all 35 tests passed. Every data file is catalogued.
- Discrepancies found at catch-up and fixed at this wrap:
  1. The docs still called the 2026-11-27 work uncommitted:
     - the PROJECT_STATUS header named `163e568` as the last commit;
     - §12 said "commit and push this session";
     - §13's remote list did not include `81e1b2a`;
     - the 2026-11-27 log and its index row said "not committed yet".
  2. PROJECT_STATUS §12 listed five procedure proposals still to decide (#3, #4, #5, #9, #10). TODO and the register
     list four, because #5 went into the supports sheet.
  3. The status column of the "Fan / blower model" row in `docs/experimental_setup.md` still said "To buy (owner to
     choose on budget)", although D-025 chose the S6.
- The first task proposed at catch-up was to cut C2 into four corner pieces. The owner did not say where the CAD
  stands and asked other questions instead. The owner's requests, in order:
  1. A prompt for setting up the same GitHub and agent system in a separate new project, with the instruction "Do not
     make any changes to the current project or create the new project."
  2. "will glue be strong enough for us? any recomdations that you can find for gluing prints togehter after looking
     online? some sort of epoxy would be best i guess. and also some way to allign the peices we glue, like a
     indentaion and an extrusion that go together and lock the orientaion correclty on each side of a piece".
  3. "B and the slow epoxy, record it".

## 2. Work completed

**A prompt for a separate project (owner's request; nothing in this repository changed for it).** The agent read this
repository's workflow files (`CLAUDE.md`, the `/catchup` and `/wrap` skills, `scripts/sync_status.py`,
`scripts/check_docs.py`, the tests and `.claude/settings.json`). From them it wrote a detailed prompt for another agent
to build the same system in a new project. The prompt went to the owner as a private page on claude.ai ("New Project
Workflow Prompt"), and its source is in this session's scratchpad. No files were created or changed in the repository,
and no new project was made.

**Is glue strong enough, and which glue (owner's question).** Estimates, agent:
- **Load on a seam:**
  - the air inside at 13 m/s (about 100 Pa) puts at most about 0.5 MPa on the glue;
  - the foam tape squeezed between two bolts 90 mm apart puts at most about 1.4 MPa on it.
- **Strength of epoxy on printed PLA:** several MPa, from one paper, Parodo2025, read from the publisher's web page.
- **Glue:**
  - a slow (20–30 min) two-part epoxy;
  - a wipe with isopropyl alcohol first, never acetone;
  - no super glue, which fills no gaps and is brittle;
  - no foaming polyurethane glue, which swells and pushes the parts apart.

**Lining the pieces up (owner's idea of an indentation and an extrusion).** The agent drew two options to scale on a
private page, "Gluing the Corner Pieces" (https://claude.ai/artifact/Lmf18f5T2Bmvg5LxAz6HUX):
- **A:** the flange sheet's filament pins, glued into one face first so that face becomes the male face.
- **B:** a printed tongue on one seam face and a groove on the other, at the same end of every piece, so the four
  pieces stay identical and a piece put in the wrong way does not close.

The page has these drawings:
- a section of C2 being glued in two steps;
- the seam faces at 5:1;
- cuts through the flange (8:1) and through the wall (20:1);
- the estimates, the gluing steps, epoxy examples with prices, and the web sources.

**Finding (geometry, not a choice):** with any male and female feature, the four pieces must be glued as two pairs,
then the two halves. The last piece cannot be added to the other three, because its two seams would have to close in
two directions at once. The tongue and groove were also checked against the S taps (20 from the seam), the bolts
(±45), the chamfer under the insert flange (starts 3 out) and the corner stops; none of them is in the way.

**Decision recorded ([D-033](../../DECISIONS.md)).** The owner chose B and the slow epoxy. The sizes are Proposed (agent)
until coupon C5 is printed:
- tongue 1.0 wide and 1.5 out, from 1.0 to 2.0 out from the inside face;
- groove 1.3 wide and 1.8 deep, from 0.85 to 2.15;
- clearance 0.15 each side and 0.3 at the tip;
- 0.85 of plastic beside the groove, which is the weak point.

The tongue and groove run the full length of the seam from the bed up, so they need no supports and no drilling. The
joint at 82 keeps its four filament pins (D-032) and now also uses the slow epoxy. Changes to the docs:
- **DECISIONS.md:**
  - new entry D-033;
  - a dated note on D-023 (the gluing method is decided; the flange sizes, bolt patterns and the S ring's position
    stay Proposed);
  - a dated note on D-032 (slow epoxy; the pins stay).
- **The flange sheet's "Joining" section, rewritten:**
  - the sizes;
  - short Fusion steps;
  - a six-step gluing order: dry fit, isopropyl wipe and no acetone, protect the table, pairs then halves, check both
    diagonals at 353.6, cure 24 h, sand 220 then 400;
  - the old pin plan, kept as the fallback.
- **Coupon C5:** now tests the tongue-and-groove fit and a snap test, plus one Ø2.0 × 5 hole for the J220 pin.
- **Sizing README:** the tongue and groove parameters added; `pin_d` and `pin_depth` (6 → 5) now apply to J220 only.
  No script reads them.
- **Other docs:**
  - the settling-chamber and contraction sheets;
  - the buy and shopping lists (a slow epoxy row: 1–2 × 25 ml, about $6–12 each, to buy if none is at home);
  - TODO;
  - PROJECT_STATUS and its register;
  - a known difference in the drawings README (item 98 is still drawn with pins; the drawings were not rebuilt).
- **Parodo2025:** a notes file, a row in the resources index and an entry in PROJECT_BACKGROUND's reviewed list, all
  with an owner checklist.

The private page was republished as version 2, "Decided 2026-11-30".

**After the wrap: which glue to buy.** The owner asked about specific products, in order:
1. "shoil;d i buy jb weld or lacotite": the agent suggested Loctite Epoxy Plastic Bonder, said J-B Weld PlasticWeld
   (50132) sets in 5 min and J-B Weld Original in 4–6 h.
2. "isnt 6 min enough. jb weld is well tested on pla" (J-B Weld KwikWeld): the agent answered that 6 min is enough
   for each pair but tight for the halves step and the joint at 82, and that no measured test of KwikWeld on PLA was
   found (strength is not the issue).
3. J-B Weld 50133 Plastic Bonder: it sets in 15 min and cures in 30, but it is a two-part urethane, not an epoxy.
   The agent called it usable after a C5 test.
4. "id say we get epoxy sintead, just beucase it has a lower chance of being a risk to thin pla": the owner kept
   epoxy, as D-033 already says.

Checking the Loctite before changing the docs, the agent found that the example it had given was wrong (§8). Loctite's
data sheet for item 1360788, sold as "Epoxy Plastic" and "Plastic Bonder", gives a gel time of 4–10 minutes, so it is a
5-minute epoxy. Devcon 2 Ton (25 ml, item 14310) is the suggested glue instead, from its data sheet:
- working time 8–12 min and fixture 30–35 min at 23 °C;
- full cure 16 h;
- clear, mixed 1:1.

The flange sheet, buy list, shopping list and TODO now name Devcon and list the products not to buy, and D-033 has a
dated note. The private gluing page was republished (version 3) with the same correction.

Then, in order:
5. "i cant find th dev con on amazon. are u sue the jb weld wont work. i can be fast?": the agent found the Devcon 25 ml
   listing on Amazon marked unavailable. It answered that J-B Weld KwikWeld will work: any epoxy is several times
   stronger than needed, and the only risk is time at the halves step. Conditions: a dry rehearsal with a stopwatch,
   the C5 glue test, a fresh batch per step, tongues home first. Fallback: J-B Weld Original (sets in 4–6 h).
6. "what about goirilla": Gorilla Epoxy sets in 5 min and Epoxy Ultimate in 10 (Gorilla's site). Gorilla Glue's
   original foams and its super glue fills no gaps, so neither suits the seams.
7. The owner sent a screenshot of the Amazon order, "i bought htis": **J-B Weld ClearWeld 5 Minute Epoxy, 50112-2, two
   25 ml syringes**, $11.38 listed, purchased 2026-11-30. The package reads: strength 3900 psi, set time 5 minutes,
   cures in 1 hour, dries clear, gap filling, most plastics.

Recorded on 2026-12-01, as the agent had offered:
- the D-033 Status line, with the new wording first, and a note on D-033;
- a note on D-032;
- the flange sheet's glue bullet and gluing step 4;
- coupon C5;
- the sizing README;
- the buy and shopping lists ("Ordered");
- TODO;
- PROJECT_STATUS and its register;
- the setup doc;
- the drawings README;
- the private page (version 4).

**At this wrap:**
- the three catch-up discrepancies were fixed;
- the 2026-11-27 commit (`81e1b2a`) was backfilled;
- PROJECT_STATUS was updated: header, register date, §3 tables, §6, §9, §12, §13;
- `docs/experimental_setup.md` was updated: the CAD row, the fan row and a 2026-11-30 history row;
- PROJECT_BACKGROUND gained the Parodo2025 reference;
- TODO gained Done entries and the Parodo2025 check.

## 3. Files and equipment affected

- Changed:
  - [DECISIONS.md](../../DECISIONS.md), [PROJECT_STATUS.md](../../PROJECT_STATUS.md), [TODO.md](../../TODO.md),
    [PROJECT_BACKGROUND.md](../../PROJECT_BACKGROUND.md);
  - [cad/sizing/flanges.md](../../cad/sizing/flanges.md), [coupons.md](../../cad/sizing/coupons.md),
    [README.md](../../cad/sizing/README.md), [settling_chamber.md](../../cad/sizing/settling_chamber.md),
    [contraction.md](../../cad/sizing/contraction.md);
  - [docs/buy_list.md](../buy_list.md), [docs/shopping_list.md](../shopping_list.md),
    [docs/drawings/README.md](../drawings/README.md), [docs/experimental_setup.md](../experimental_setup.md);
  - [resources/README.md](../../resources/README.md);
  - [SESSION_LOG.md](SESSION_LOG.md), and the [2026-11-27 log](2026-11-27-cad-checker-c2-c3-contraction.md) (commit
    hash only).
- New: [resources/notes/Parodo2025.md](../../resources/notes/Parodo2025.md) and this log.
- Not changed: CAD exports, firmware, scripts, tests, data and drawings (the drawings were not rebuilt; see §10).
- Outside the repository: two private claude.ai pages, "New Project Workflow Prompt" and "Gluing the Corner Pieces"
  (versions 1 and 2). Their sources (`make_glue_page.py`, `glue_template.html`, `glue/glue.html`, and the prompt's
  Markdown and HTML) are in this session's scratchpad only and may be cleared.
- Equipment: none.

## 4. Experimental procedures performed

None. No physical work this session. Nothing was drawn, printed, glued or measured.

## 5. Commands and scripts executed

```bash
python scripts/sync_status.py --fetch              # catch-up and wrap: UP_TO_DATE at 81e1b2a
python scripts/check_docs.py                       # after the D-033 edits and after the wrap edits
python -m unittest discover -s tests -v            # 35 tests
git log --format=%h -1 -- docs/sessions/2026-11-27-cad-checker-c2-c3-contraction.md   # 81e1b2a (backfill)
```

In the session's scratchpad (not in the repository):
- `python make_glue_page.py glue/glue.html` builds the gluing page from millimetre constants. It prints: seam length
  per position 444.5, seam area 10134 mm2, J220 14082 mm2, glue 4.8 ml, air 0.52 MPa, bolt 1.44 MPa, diagonal 353.6.
- Web searches covered:
  - glue tests on printed PLA;
  - alignment pins and keys in split prints;
  - 5-minute against 30-minute epoxy;
  - studies of bonded FDM joints;
  - Devcon 2 Ton and Loctite Plastic Bonder listings.
- A web-fetch agent read the MDPI page of Parodo2025.
- After the wrap, more web searches covered:
  - J-B Weld Original, KwikWeld, PlasticWeld and 50133 Plastic Bonder;
  - Loctite Epoxy Plastic (Bonder);
  - Devcon 2 Ton;
  - Devcon 2 Ton on Amazon (2026-11-30: the 25 ml listing unavailable, a pack of 12 listed);
  - Gorilla Epoxy and Epoxy Ultimate.
- A web-fetch agent read Loctite's product page for item 1360788. Two data sheets came back only as PDF bytes, and
  their text was read locally with `python -I pdftext.py <file>` (PyMuPDF, scratchpad):
  - Loctite Epoxy Plastic TDS, revision 2018-04-26 (https://datasheets.tdx.henkel.com/LOCTITE--Epoxy-Plastic-en_US.pdf);
  - Devcon 2 Ton TDS, version 5, 07/2025 (https://assets.testequity.com/te1/Documents/pdf/devcon/Devcon_2-Ton-Epoxy_DataSheet_0925.pdf).

## 6. Measurements and results

No measurements. Every number below is an estimate from assumed values or a literature value, not a result of this
project:
- **Load on a seam (agent's estimates; simple beam models, not quantified beyond that):**
  - **Air:** about 100 Pa inside at 13 m/s, on the 250 mm wall as a simply supported plank 3 mm thick, gives at most
    about 0.52 MPa on the seam's glue.
  - **Foam tape:** 20 kPa on 6.4 mm tape between bolts 90 mm apart, on the 6 mm flange alone, gives at most about
    1.44 MPa.
  - These are upper-end figures, not measured loads.
- **Glue needed (estimate):**
  - all corner-piece seams about 10,134 mm² (4 seam positions, 444.5 mm of seam per position across C1, C2, C3, D2
    and the inlet ring, plus the flange areas);
  - J220's flange face 14,082 mm²;
  - about 4.8 ml at a 0.2 mm glue line, so 10–15 ml with mixing waste.
- **Square check:** the inside diagonal of the 250 mm square is 353.6 mm.
- **Literature (Parodo2025, pull-off, ASTM D4541, five specimens per surface, read from the web page, owner check
  pending):** epoxy on printed PLA held about 5.6 MPa untreated, above 8.5 MPa after an isopropyl wipe, about 6 MPa
  sanded with P240, and about 3.5 MPa after acetone. Caveats:
  - pull-off is not lap shear;
  - it is one small study;
  - the epoxy was post-cured at 60 °C;
  - its Conclusions contradict its own Results on acetone.
- **Epoxy prices (listings of 2026-11-30):** about $6–12 per 25 ml. At first this listed Loctite Epoxy Plastic Bonder
  as a slow epoxy that "sets in about 20 min"; that is wrong (§8).
- **Glue data, from the makers' data sheets and pages (not tested here):**

  | Product | Type | Working or set time | Cure |
  |---|---|---|---|
  | Devcon 2 Ton, item 14310 (suggested) | epoxy | working 8–12 min, fixture 30–35 min at 23 °C | full 16 h; lap shear 15.5 MPa on grit-blasted steel |
  | Loctite Epoxy Plastic / Plastic Bonder, item 1360788 | epoxy | gel 4–10 min | usable 1 h, full 24 h |
  | J-B Weld KwikWeld | epoxy | sets in 6 min | 4–6 h |
  | J-B Weld PlasticWeld 50132 | epoxy | sets in 5 min | 1 h |
  | J-B Weld Original | epoxy, steel-filled paste | sets in 4–6 h; working 25–45 min (listings disagree) | 15–24 h |
  | J-B Weld 50133 Plastic Bonder | two-part urethane | sets in 15 min | 30 min |
  | J-B Weld ClearWeld 50112 (**bought**) | epoxy, dries clear | sets in 5 min (package) | 1 h (package); 3900 psi |
  | Gorilla Epoxy / Epoxy Ultimate | epoxy | sets in 5 / 10 min | 24 h |

## 7. Tests, calibration checks and validation

- `python scripts/check_docs.py` after the D-033 edits gave 0 failures and 0 warnings (1197 links resolve, including the
  D-033 anchor). After the wrap edits it gave 0 failures and 0 warnings: 27 session logs each indexed once, 1238
  links and anchors resolve, 5 catalogued paths exist, PROJECT_STATUS dated 2026-11-30, no file over 25 MiB, no
  obvious secrets.
- `python -m unittest discover -s tests` ran 35 tests, OK (12.2 s and 19.0 s during the session; 22.6 s at the wrap with `-v`,
  Python 3.11.0).
- Not performed:
  - **coupon C5:** the tongue-and-groove fit and the snap test (owner, physical);
  - any glue or strength test;
  - the owner's check of the Parodo2025 values against the paper;
  - a rebuild of the drawing package.

## 8. Errors, failed approaches and troubleshooting

- **Parodo2025 was read only in part.** The web fetch of the MDPI page stopped at about 40,000 of 58,000 characters,
  and the rest came back as a machine summary. Table 1 (print settings) is an image and was not read. No PDF was
  downloaded, because the repository is public and the paper's PDF is publisher content (D-031). That is why the notes
  carry an owner checklist.
- **The paper contradicts itself.** Its Conclusions call the acetone samples the strongest, which disagrees with its
  Abstract, its Results and the measured 3.5 MPa. The notes use the measured values.
- **Bugs in the page script, fixed before publishing:**
  - a leftover placeholder line for the seam area;
  - two leader lines pointing at the wrong height;
  - labels that would have been clipped;
  - the template read from the output folder instead of the script's folder (FileNotFoundError).
- The conversation's context ran out twice and was summarised. The work was continued from the summaries and the
  transcript, and the facts in this log were checked against the transcript and the files.
- At the wrap, a Python script that printed the transcript stopped on a Unicode error in the Windows console (cp1252).
  It was rerun with `PYTHONIOENCODING=utf-8`.
- **Wrong glue example (agent's error).** D-033, the flange sheet, the lists and the page named "Loctite Epoxy Plastic
  Bonder" as a slow epoxy that sets in about 20 minutes. The agent had taken that from Loctite's product page, which
  says "high bond strength in just 20 to 25 minutes". The data sheet for the same item number gives a gel time of 4–10
  minutes and says to assemble within one or two minutes of mixing. The agent also recommended it to the owner after
  the wrap, before checking the data sheet. Corrected the same day, before anything was bought.
- The web fetch returned both data-sheet PDFs as raw bytes. Their text was extracted with PyMuPDF; in `python -I`,
  `PYTHONIOENCODING` is ignored, so the script sets UTF-8 output itself.

## 9. Decisions and reasoning

- **[D-033](../../DECISIONS.md) (Accepted, owner, 2026-11-30):** a printed tongue and groove in every corner-piece seam,
  and a slow (20–30 min) two-part epoxy for every glued joint, including the joint at 82.
  - The sizes are Proposed until coupon C5.
  - It supersedes, for the corner-piece seams, the flange sheet's filament pins and its 5-minute epoxy (both Proposed).
  - Notes were added on [D-023](../../DECISIONS.md) and [D-032](../../DECISIONS.md).
  - Reasoning: B needs no drilling (A needs 160 holes and 80 pins across the 20 pieces). It lines the inside faces up
    along the whole seam, prints without supports, and locks the orientation. The slow epoxy gives time to coat,
    line up and clean a seam.
- **Not decided:** the gluing procedure in the flange sheet is Proposed. Fallback A stays documented in case C5 fails.
- **Epoxy, not urethane (owner, after the wrap):** J-B Weld 50133 Plastic Bonder (a two-part urethane) and J-B Weld
  KwikWeld (6 min) were considered. The owner kept epoxy: "id say we get epoxy sintead, just beucase it has a lower
  chance of being a risk to thin pla". The agent's reasoning: the PLA bond strengths in Parodo2025 are for an epoxy,
  and no PLA test of the urethane was found. Recorded as a note on [D-033](../../DECISIONS.md).
- **J-B Weld ClearWeld, a 5-minute epoxy (owner, bought 2026-11-30; recorded 2026-12-01):** this replaces D-033's
  "slow epoxy" with a fast one. It is used on the agent's conditions (Proposed): a dry rehearsal with a stopwatch of the
  halves step and the joint at 82 (under about 4 minutes), a fresh batch per step, tongues home within about 2 minutes,
  and the C5 glue test first. If a rehearsal is too slow, a slow epoxy for that step (J-B Weld Original). The D-033
  Status line now starts with the new wording; the old wording follows it.

## 10. Open questions and blockers

- **Does the tongue slide into the groove with light pressure, and does the 0.85 mm beside the groove survive the snap
  test?** Coupon C5 settles it. If the fit is too tight or too loose, the groove changes to 1.4 or 1.2.
- **Is 5 minutes enough?** The dry rehearsal settles it, step by step. The joint at 82 is the most likely to need a
  slow epoxy.
- **Are the Parodo2025 values right?** The owner checks them against the paper using the checklist in the
  [notes](../../resources/notes/Parodo2025.md).
- **Drawings:** the drawing package still shows filament pins at item 98. Rebuild it when the sizes settle, or at the
  next drawings revision.
- Carried over and unchanged:
  - where the CAD stands since 2026-11-27 (asked at catch-up, not answered);
  - the S6 timing;
  - what the honeycomb's spacers push on;
  - the bring-up loose ends;
  - the T18 tip, still to buy.

## 11. Remaining tasks

Owner tasks:
- when the ClearWeld arrives: rehearse the halves step and the joint at 82 dry with a stopwatch, then glue the two C5
  slices with it;
- draw C2's corner-piece cut with the tongue and groove (flange sheet, "The corner pieces"), export it, then the agent
  runs `/check-cad`;
- print two C5 slices and report the fit and the snap test;
- check the Parodo2025 values;
- commit and push this session.

Everything else is unchanged in [TODO.md](../../TODO.md) P0.

## 12. Recommended first task for the next agent

Ask the owner where the CAD stands. If C2's corner-piece cut is exported, run `/check-cad` on it:
- four identical pieces;
- the tongue (1.0 × 1.5) and groove (1.3 × 1.8) at the sizes in the flange sheet, on the same end of every piece;
- the seams at mid-wall;
- nothing clashing with the bolts or the chamfer.

If it is not exported yet, give short numbered Fusion steps for the cut, tied to the flange sheet.

## 13. Manual Git commands (as given to the owner)

State at the wrap: `UP_TO_DATE` at `81e1b2a`. Nothing is staged or committed.

```bash
cd "C:/Users/nuhbm/OneDrive/Desktop/nuhs projects/2 - Wind Tunnel"
python scripts/sync_status.py --fetch
# Expect UP_TO_DATE. If BEHIND: run  git pull --ff-only  first.
git status
git diff
git add DECISIONS.md PROJECT_STATUS.md TODO.md PROJECT_BACKGROUND.md
git add cad/sizing/README.md cad/sizing/flanges.md cad/sizing/coupons.md cad/sizing/settling_chamber.md cad/sizing/contraction.md
git add docs/buy_list.md docs/shopping_list.md docs/drawings/README.md docs/experimental_setup.md
git add resources/README.md resources/notes/Parodo2025.md
git add docs/sessions/SESSION_LOG.md docs/sessions/2026-11-27-cad-checker-c2-c3-contraction.md docs/sessions/2026-11-30-corner-seam-gluing.md
git status
git diff --cached --stat
git commit -m "Glue corner-piece seams with a tongue and groove (D-033)" -m "The owner asked whether glue is strong enough for the corner pieces and for a male and female feature that locks each piece's orientation. Estimated seam stresses (at most about 0.5 MPa from the air, 1.4 MPa from the foam tape) are well below epoxy's strength on printed PLA (Parodo2025, several MPa). The owner chose a printed tongue and groove in every seam instead of drilled filament pins, and bought J-B Weld ClearWeld, a 5-minute epoxy, to be rehearsed with a stopwatch and tested on coupon C5 first; sizes stay Proposed until C5. Sheets, coupon C5, buy lists and notes updated; the 2026-11-27 commit backfilled."
git push origin HEAD
python scripts/sync_status.py --fetch
```

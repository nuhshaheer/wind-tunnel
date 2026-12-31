# Project Status

**Last updated:** 2026-12-31
**Last commit:** `d8eae4c` (2026-12-30, the fan joint finished and test pieces 1–4 drawn), pushed by the owner to
`origin/main` (`UP_TO_DATE` at the 2026-12-31 catch-up and wrap).
- The repo is https://github.com/nuhshaheer/wind-tunnel, **public since 2026-11-26** ([D-031](DECISIONS.md); account
  renamed from `nuhshaheer-2007` on 2026-11-02; the old URL redirects).
- **Not committed yet (session of 2026-12-31, [log](docs/sessions/2026-12-31-test-pieces-and-chamber-corners.md)):** test pieces 1–4 printed and
  tried (hole sizes chosen); screen 12a's frame; settling chambers C1–C3 cut into corner pieces; every insert hole at
  Ø4.1; Test 5 drawn; two Bambu Studio plates; a `corners` command in `scripts/check_mesh.py`.

**Current stage:** pre-build, **sized (build step 1 done 2026-11-26), CAD in progress (owner, started 2026-11-26; the settling chamber cut into corner pieces 2026-12-31), the first test pieces printed (2026-12-31),
sensor shield built and working (2026-12-12).** Every printed part has a dimension sheet in [cad/sizing/](cad/sizing/README.md) (decisions D-022 to D-031), with points files for Fusion 360, and the [drawing package](docs/drawings/README.md) is at revision F. The owner draws the CAD (D-017). **Exported and checked (2026-11-26/27, `cad/main cad files/`, 3MF):** the honeycomb, settling chambers C1, C2 and C3 (whole, and **since 2026-12-31 as corner pieces with the tongue and groove**; C3 with its four S taps and the mist port), screen 12a's frame (2026-12-31), the whole diffuser (at the Ø142 inlet, D-034, its round flange finished 2026-12-29;
still to cut at its mid joint), the fan inlet ring (a straight slotted socket, D-035, finished 2026-12-29), and the contraction in two parts (inlet ring 0–82, still to split; one-piece part 82–250), glued at 82 ([D-032](DECISIONS.md)). Each export is checked with `scripts/check_mesh.py` (`/check-cad`): all match the sheets, with the owner's kept changes. **Coupons C1–C4 (`Test 1` to `Test 4`) are printed and tried (owner, 2026-12-31): insert hole 4.1, magnet pocket 8.2, tap socket 3.4; bolt holes stay 3.4** ([results](cad/sizing/coupons.md#results-of-test-1-to-test-4-owner-2026-12-31)). C5 is now a small strip, `Test 5`, printing on 2026-12-31; it comes before the first real corner pieces. Next to draw: the contraction's inlet ring cut into corner pieces. The layout is decided and **a full buy list exists
([docs/buy_list.md](docs/buy_list.md), about $315–505 before tax and shipping). Everything ordered on 2026-11-09/10 has
arrived (owner, 2026-11-17): all the sensors and boards, the screen, tubing and fittings, brass, balls, acrylic,
fasteners, tools, 4 kg of black PLA. Most arrival checks are not done yet. **The S6 fan is bought and has arrived
(owner, 2026-12-15; note on D-025)**; its collar is 141 inside and 144.5–145 outside at the tip, so the diffuser's inlet
is now Ø142 ([D-034](DECISIONS.md)). Still to buy: any "check house" items not at home.** The owner tracks orders in
[docs/shopping_list.md](docs/shopping_list.md). **A preliminary drawing package** of the whole tunnel (10 mechanical
sheets, parts list, TBD register; pre-sizing, not for manufacture) is in [docs/drawings/](docs/drawings/README.md)
(2026-11-09; revision C 2026-11-10). **Revision D (2026-11-17) adds the sensor circuit:** a system block diagram
(sheet 11) and an interface schematic (sheet 12) with its parts and net lists ([D-018](DECISIONS.md), Accepted 2026-11-26),
explained for a beginner in [docs/electronics_walkthrough.md](docs/electronics_walkthrough.md). **The breadboard carried
the whole sensor circuit, and every sensor read (2026-11-23):** the I²C scan finds the SDP810 and the BME280, a penny
moves the load cell's reading, the SDP810 zeroes within 0.03 Pa with the right sign, and the BME280 reads room values
([as built](docs/experimental_setup.md#breadboard-as-built)). From 2026-11-26 the breadboard matched the shield
(C1 the 0.1 µF film, R1 and R2 removed) and passed. **The shield PCB is built and works (2026-12-12, [D-020](DECISIONS.md)):**
the owner drew it in KiCad 10 (`PCB/arduino_shield/`), ordered 5 boards from JLCPCB (2026-11-26) and soldered one
(female sockets on J1–J3, male pins to the Mega). No bridge, 5 V at 4.947 V, and the SDP810, BME280 and HX711 each
read through it as on the breadboard ([tests](docs/experimental_setup.md#assembly-and-tests-2026-12-12)); the breadboard is out of the circuit. **The load cell is characterised on the bench
(2026-11-26, [EXP-002](docs/data_catalog.md#exp-002-load-cell-on-the-printed-bench-scale), Preliminary):** on the printed
TAL221 bench scale it gives 13,727.5 counts/g, straight within 0.025 g from 2 to 79 g; **its zero (wander and lag of
0.005–0.025 g) is what limits the drag measurement**, 2–8 % of the smallest drag. The tunnel's own calibration is still
to come, on the balance module. **The calibration weights are weighed (2026-11-19, [EXP-001](docs/data_catalog.md#exp-001-calibration-mass-weighing)):** on the school's
0.01 g balance they are −2.5 % to +1.1 % off their stamped values, so the measured masses are used.
**The owner draws all the CAD from the sizing's dimension sheets (D-017, 2026-11-15), in Fusion 360 (owner,
2026-11-17).** Planning estimate (not a result): about 70–155 h of the owner's time to the sphere validation, roughly
mid-January to mid-May 2027 at 6–8 h a week; the owner has school and other commitments
([estimates](docs/sessions/2026-11-17-time-estimates-and-cad.md#6-measurements-and-results)).
- **What is decided and what is not:** one list, in
  [Decisions: what is decided and what is not](#decisions-what-is-decided-and-what-is-not) below. Every D-entry is
  Accepted or Superseded; the open items are listed there too.
- **Fan chosen 2026-11-26: the AC Infinity CLOUDLINE S6 ($99; about 13.0–13.4 m/s, estimate) (D-025).** Bought and
  arrived by 2026-12-15 (owner), before the airspeed readout works, not last as planned.
- Parts chosen in the buy list (owner, 2026-11-08/09), **all arrived by 2026-11-17** (owner):
  - one Sensirion SDP810-125Pa (**ordered 2026-11-09** from Mouser) with a home-made brass total-pressure probe and
    wall taps;
  - two TAL221 100 g load cells and a SparkFun HX711 board (**ordered 2026-11-09** from SparkFun), and a **Waveshare
    BME280** (ordered 2026-11-09, instead of the Adafruit 2652);
  - 3/4 in and 1 in Delrin balls (**ordered**, a pack of 10 of each, reported 2026-11-10);
  - aluminium window screen (**ordered 2026-11-09**: Saint-Gobain ADFORS FCS9222-M) and a printed honeycomb.
- Twenty-two references reviewed:
  - tunnel design and testing: Abdelhamed2014, Bell1988, Mehta1979, Mehta1977; **Barlow1999 (chapters 4, 6, 7, 9, 10
    and §§12.1–12.3), Bradshaw1964 and Morel1975 (2026-11-22)**;
  - flow conditioning: Scheiman1981, Wieghardt1953;
  - blockage: Maskell1963, Cooper1998; **Anthoine2004 (cylinders, 2026-11-22)**;
  - sphere C_D: Morrison2013, Roos1971, Brown2003;
  - the balance paper Weakly2024;
  - datasheets and notes: HX711, **SDP8xx, TAL221, and Sensirion2024**, an app note on correcting the SDP810 for
    ambient pressure (2026-11-08); **WaveshareBME280**, the ambient board's schematic (2026-11-17);
  - gluing printed PLA: **Parodo2025** (2026-11-30, from the publisher's web page; owner check pending).

  One more is filed in `resources/` but not yet read: Ewald1998, the full AGARD-AG-336 (its chapter 6 is Cooper1998).
- On hand:
  - the ECE kit (from its packing list) and the Elegoo Mega 2560 (**working**: Blink upload Verified 2026-11-02, §3);
  - 43 magnets (8 × 2 mm);
  - tools: a soldering station (Hakko FX-888DX with T18 tips, owner 2026-11-26), a bench power supply, 6 in digital
    calipers, a hand drill and a spirit level. **Bought by 2026-12-12 (owner):** an AstroAI 6000-count meter of the
    owner's own, flush cutters and more T18 tips (which ones not recorded; whether one is an M3 heat-set insert tip is
    to confirm). The bench readings from 2026-11-18 to 2026-11-26 were taken on a friend's FNIRSI DST-201; the meter for
    the 2026-12-12 readings was not stated. A heat gun is optional, not bought ([shopping list](docs/shopping_list.md));
  - M3 brass heat-set inserts: a Kadrick M2–M5 kit, M3 in 3, 4, 5, 6 and 8 mm lengths (230 pieces), Ø4.5 top and Ø3.9
    bottom by the seller's table (owner, 2026-11-26); 1/4 in foam tape; stainless M3 screws 6–30 mm;
  - for printing: PLA and PETG-CF (amounts unknown) and a hardened-steel nozzle;
  - access to a school lab balance (CGOLDENWALL HZ50002B, 5000 g, d = 0.01 g; used 2026-11-19);
  - a calibration weight set: 50, 2 × 20, 6 × 10, 2 × 5 and 3 × 2 g, plus a 10 g hanging rod (owner, 2026-11-19; the
    only set bought, not the 17-piece set the buy list planned);
  - since 2026-11-17, every part ordered on 2026-11-09/10 (owner: "all of the packages i bought have arrived"; arrival
    checks pending).
- Ordered 2026-11-30 (owner, Amazon): J-B Weld ClearWeld 5 Minute Epoxy, 2 × 25 ml, for the glued seams (D-033).
- The tunnel is not built. The firmware is four bring-up sketches ([firmware/README.md](firmware/README.md),
  2026-11-23); the only analysis code is `analysis/exp002_bench_scale.py` (2026-11-26). Built so far: the sensor
  shield on the Mega with every sensor (2026-12-12, [tests](docs/experimental_setup.md#assembly-and-tests-2026-12-12)), which replaced the bench breadboard
  ([as built](docs/experimental_setup.md#breadboard-as-built)), and the printed TAL221 bench scale. Data: the calibration weights' masses
  ([EXP-001](docs/data_catalog.md#exp-001-calibration-mass-weighing), 2026-11-19) and the load cell on the bench scale
  ([EXP-002](docs/data_catalog.md#exp-002-load-cell-on-the-printed-bench-scale), 2026-11-26).

This is the authoritative snapshot of the project. Status labels used below:
**Verified**, **Implemented, unverified**, **Preliminary result**, **In progress**, **Planned**,
**Blocked**, **Tentative**. Session-by-session history is in [docs/sessions/SESSION_LOG.md](docs/sessions/SESSION_LOG.md).

## Decisions: what is decided and what is not

**Read this before treating anything as settled.** Checked against every Status line in [DECISIONS.md](DECISIONS.md) on
2026-12-31. Older text elsewhere in this file (the history tables in §2, the open questions in §10, session logs) may
quote an earlier status. Where it disagrees with this section, this section and DECISIONS.md win.

Rules for agents:
- **Only the owner decides.** Something is decided only when the owner has said so, and DECISIONS.md or a document
  records it with the date. An agent's recommendation, a value in a dimension sheet, or the absence of an objection
  is not a decision.
- Words used here: **Accepted** (the owner decided), **Superseded** (replaced; the entry names its replacement),
  **Proposed** (an agent's suggestion waiting for the owner; this includes every value marked Proposed in
  [cad/sizing/](cad/sizing/README.md)), **Open** (nothing proposed or chosen yet), **Deferred** (the owner chose to
  decide later).
- When a decision is made or changes:
  - add or supersede the entry in DECISIONS.md, with the new status first on its Status line;
  - update this section;
  - correct every document that quotes the old status, all in the same session.

### Decided: every DECISIONS.md entry (none is Tentative as of 2026-12-31)

| ID | Decision | Status |
|---|---|---|
| D-001 | Validate the tunnel with a sphere before trusting other results | Accepted; its "about 0.47" is superseded by D-009 |
| D-002 | Pitot tube with a differential pressure sensor for airspeed; load cell with an HX711 for drag | Accepted; the parts were chosen 2026-11-08 (below) |
| D-003 | GitHub repository, documentation system, agent workflow | Accepted; private visibility superseded by D-031 |
| D-004 | Raw data never edited; videos kept out of Git; no Git LFS yet | Accepted 2026-11-26 |
| D-005 | Print the tunnel in segments on the P1S | Accepted; glued joints superseded by D-013, the size by D-008 |
| D-006 | PDFs over 25 MB kept local, ignored by Git | Accepted 2026-11-26 |
| D-007 | Open-circuit blower, fan at the front, open exit | Accepted (open exit 2026-11-26) |
| D-008 | 100 × 100 mm test section | Accepted; contraction ratio and lengths settled by D-022 and D-024 |
| D-009 | Reference: Brown and Lawler Eq. (19) at each run's Re, ±10 %, plus a trend check | Accepted 2026-11-02 |
| D-010 | 13 m/s target top speed, validation runs from about 6.5 m/s | Accepted 2026-11-08 |
| D-011 | Fan open between the S6 and the VEVOR | Superseded by D-025 |
| D-012 | No display or knob; all output on the laptop | Accepted 2026-11-08 |
| D-013 | Bolted flanges, M3 screws into heat-set inserts, foam tape, screens clamped in the joints | Accepted 2026-11-09; insert hole Ø4.1 (owner, 2026-12-31, Test 1), other sizes Proposed; the contraction's joint at 82 glued instead (D-032) |
| D-014 | Top panel lifts off on magnets; replaceable floor inserts; the shield on the sphere insert | Accepted 2026-11-09; magnet pockets Ø8.2 (owner, 2026-12-31, Test 3), other details Proposed |
| D-015 | Printed sting mount, thumb-screw sting lock, sting lifted out to change balls, overload stops | Accepted 2026-11-09 as the concept; sizes Proposed |
| D-016 | One full-length 1/8 in brass sting per ball, no sleeve | Accepted 2026-11-26 |
| D-017 | The owner draws all the CAD (Fusion 360); the agent supplies numbers and checks | Accepted 2026-11-15 |
| D-018 | Sensor circuit on the Mega 2560: laptop USB power, I²C on pins 20/21, HX711 on pins 2/3, then a shield PCB | Accepted 2026-11-26 |
| D-019 | Bring-up firmware: one plain sketch per sensor, raw output | Accepted 2026-11-26, with `AVERAGE_OVER = 1` |
| D-020 | Shield PCB in KiCad: 2.54 mm headers in each part's pin order, five-pin J3, C1 on the shield | Accepted 2026-11-23; footprints Accepted and boards ordered 2026-11-26; built with female J1–J3 and tested 2026-12-12 (note) |
| D-021 | Serial data to CSV with `scripts/serial_capture.ps1`, stamped with the PC's time | Accepted 2026-11-26 |
| D-022 | 250 mm settling chamber (ratio 6.25); 250 mm contraction with the 5th-order wall | Accepted 2026-11-26 |
| D-023 | Each 250 mm section as four corner pieces glued at mid-wall seams; S taps 20 mm beside the seams; contraction split at x = 82 | Accepted 2026-11-26; flange sizes and bolt patterns Proposed; gluing decided by D-033 |
| D-024 | 310 mm test section (245 + 65); one window, a black wall; E taps at 56, M taps at 206 in the side walls | Accepted 2026-11-26; details Proposed |
| D-025 | Fan: AC Infinity CLOUDLINE S6, bought last | Accepted 2026-11-26; bought and arrived by 2026-12-15, before the airspeed readout works (note) |
| D-026 | Diffuser: three screens, 175 mm long | Accepted 2026-11-26; shape Proposed. Drawn 189 mm overall (the 175 mm curve plus its end flanges), kept by the owner 2026-11-26 |
| D-027 | Compact settling-chamber spacing, about 275 mm | Accepted 2026-11-26; details Proposed |
| D-028 | Sealed load-cell box with a gasketed door | Accepted 2026-11-26; door details Proposed |
| D-029 | Image sting for the sting's tare and interference | Accepted 2026-11-26; sizes Proposed |
| D-030 | Calibration probe through the open exit, on a stand | Accepted 2026-11-26; the stand Proposed ([supports sheet](cad/sizing/supports.md)) |
| D-031 | Public repository; copyrighted PDFs local only (option (a)) | Accepted 2026-11-26 |
| D-032 | The contraction's joint at x = 82 glued with 4 filament pins, not bolted (screws cannot go in behind its sloping wall) | Accepted 2026-11-27; pin and hole sizes Proposed; glue: J-B Weld ClearWeld, a 5-minute epoxy (notes, 2026-12-01) |
| D-033 | Corner-piece seams: a printed tongue and groove (tongue on one seam face, groove on the other); epoxy for every glued joint: J-B Weld ClearWeld, a 5-minute epoxy (bought by the owner 2026-11-30), after a timed dry rehearsal and a practice run on the Test 5 strips | Accepted 2026-11-30 (the glue changed from a slow epoxy, note 2026-12-01; C5 became the small Test 5, note 2026-12-31); tongue and groove sizes Proposed (Test 5) |
| D-034 | Diffuser inlet Ø142, matched to the S6's measured collar (141 inside); the fan ring redrawn with a ledge for the collar's tip | Accepted 2026-12-15; round flanges Ø178 with 6 bolts on Ø166 (owner, 2026-12-16: on Ø160 the fan socket blocked the screw heads); other flange details Proposed |
| D-035 | Fan inlet ring: a slotted socket in PETG-CF, held by one of the S6's own clamps, over the neoprene-wrapped collar; duct tape over the joint. Note the same day: the fan stand holds the fan's riveted base with four pegs in its large holes | Accepted 2026-12-15; sizes Proposed (since 2026-12-16 a straight socket, Ø150.5 inside, Ø156.5 outside; no further collar measurement needed) |

### Decided by the owner, recorded outside DECISIONS.md

These are owner's choices with a date and a source. Treat them as decided:
- **Instruments** (2026-11-08/09; [buy list](docs/buy_list.md)): one SDP810-125Pa, two TAL221 100 g load cells, a
  SparkFun HX711 and a Waveshare BME280, all on hand.
- **Spheres** (2026-11-08): 3/4 in and 1 in Delrin balls, run at matched Re.
- **Flow conditioning** (2026-11-08/09): aluminium window screen (Saint-Gobain ADFORS FCS9222-M) and a printed
  honeycomb.
- **Airspeed method** (2026-11-08): a home-made brass total-pressure probe and wall-tap rings S, E and M. S − E gives
  the speed during force runs, calibrated against probe − M (§10, question 10). The SDP810's gain is checked against a
  home-made water manometer ([buy list](docs/buy_list.md) §9; tubing ordered).
- **Base** (2026-11-09): printed feet under each section, no plywood board.
- **Fan purchase** (2026-11-10): bought last, once the airspeed readout works. **Overtaken 2026-12-15:** the owner bought
  the S6 and it has arrived (note on D-025).
- **Later tests:**
  - airfoils at preset angles of attack, not on a servo (2026-11-01);
  - mist visualization optional and last (2026-10-31);
  - the coarse-grid check at the end, after the main validation runs (2026-11-22; its form is Proposed).
- **Mist port** (2026-11-27; [settling-chamber sheet](cad/sizing/settling_chamber.md)): one port only, on the
  camera-side corner piece of C3, 20 beside the seam; that piece is its own model. The port's design (Ø8 boss, Ø4.5
  stub, Ø3.4 hole (3.3 until Test 4), silicone sleeve, straight brass tube, brass plug) is Proposed; the owner drew the
  boss, stub and hole.
- **Hole sizes from the test pieces** (2026-12-31; [results](cad/sizing/coupons.md#results-of-test-1-to-test-4-owner-2026-12-31)):
  M3 insert holes Ø4.1 × 6, magnet pockets Ø8.2, tap sockets Ø3.4 for the 1/8 in brass. In PLA at 0.2 mm layers, 4 walls
  and 15 % infill, the agent's proposed settings, which the owner took ("ill go with your settings").
- **Test 5 instead of coupon C5** (2026-12-31): the small seam strip, then two real C2 corners (note on D-033).

### Not decided yet

| Item | State | What settles it | Where |
|---|---|---|---|
| Blockage correction for the sphere | Proposed: Maskell's wake term plus a solid-blockage term | The owner chooses; record a D-entry with the correction and its uncertainty | [TODO.md](TODO.md) P1; [Barlow1999 notes](resources/notes/Barlow1999.md) ch. 10 |
| Procedures from the 2026-11-22 reading: #3 calibration details, #4 calibrating S − E with the insert and shield at every fan setting, #9 the empty tunnel's pressure gradient, #10 the uncertainty method | Proposed | The owner accepts, changes or rejects each one | [TODO.md](TODO.md) P1 |
| Every value marked Proposed in the dimension sheets | Proposed (agent, 2026-11-26). Examples: wall thickness, flange sizes and bolt patterns, the tongue-and-groove sizes (the gluing method itself is decided, D-033), the 175 mm axis height, window and top-panel mounting, floor inserts, shield section, sting length, mount, stops, box and door, cradles, stands, the BME280 holder, screen lands (#7), the coarse grid's form (#8), PLA shells with PETG-CF for loaded parts | The owner confirms or changes them while drawing. The insert, magnet and tap holes are settled (2026-12-31); the sting's come from C6, the seam's from Test 5, the filament pins' from a small test still to draw, and the fan ring from the S6's measured collar (C7) | [cad/sizing/](cad/sizing/README.md) |
| Bolt holes: Ø3.4 or Ø3.3 | Proposed: keep 3.4 (agent, 2026-12-31). Test 2 showed 3.3 passes a screw (owner), but 12 screws per glued joint need slack, and every part is drawn at 3.4 | The owner (asked twice, not answered) | [coupons.md](cad/sizing/coupons.md#results-of-test-1-to-test-4-owner-2026-12-31) |
| The logging firmware | Its columns are set in [TODO.md](TODO.md) P0, under D-019's conventions. Open: the folder name (`firmware/logger/`, to confirm) and the sample rate | Agent and owner at the bench | [TODO.md](TODO.md) P0 |
| A second, vertical load cell (lift, model-car downforce) | Open: an idea (owner, 2026-11-02). Lift may never be measured (2026-11-09). The balance sheet does not provide for one | The owner, after validation | §10 question 14 |
| The airfoil mount | Open: only "preset angles" is decided | After validation | [TODO.md](TODO.md) P3 |
| The long sensor cables and the BME280 holder's place | Proposed (agent, 2026-12-12): TUOFENG wire spliced onto each part's own cable, ending in male pins for the shield's female J1–J3; SDA twisted with GND and SCL with +5V; R1 and R2 fitted only if the bus fails. The holder on the fan stand as the supports sheet has it, or nearer the Arduino box (an option the agent raised) | The owner, when the Arduino box and the holder are drawn | [TODO.md](TODO.md) P2 |
| What the honeycomb's corner spacers push on | Proposed (agent, 2026-11-26): four small corner tabs on the upstream layer of screen 12d's frame; spacers 50 long, about 2 mm of play. Found while checking: the frame's inside is 250, so as sized the spacers press on the mesh or nothing | The owner, before drawing the spacers and 12d's frame | [settling_chamber.md](cad/sizing/settling_chamber.md#found-while-preparing-the-cad-2026-11-26) |
| Uses for the spare neoprene | Proposed (agent, 2026-11-27): a patch with a punched hole as the load-cell box's cable seal (instead of silicone, so the cable can slide out with the module); strips where the fan rests on its stand; not between flanges (foam tape, D-013) or under the load cell | The owner, when the box and the fan stand are drawn | [2026-11-27 log](docs/sessions/2026-11-27-cad-checker-c2-c3-contraction.md) |
| The mist or smoke generator | Deferred to the end (owner, 2026-11-01); the agent's first choice is an ultrasonic mist maker | The owner, at the end | [TODO.md](TODO.md) P2 |
| Purging the copyrighted PDFs from the Git history (D-031 option (b)) | Not chosen; the owner can revisit it | The owner | [D-031](DECISIONS.md) |
| Housekeeping | Open: republish the drawings' private claude.ai copy (it shows revision B); shorten this file | The owner | [TODO.md](TODO.md) P0; §12 |

## 1. Objectives

Build a small wind tunnel with my own instrumentation, measure drag, and prove the tunnel reads true. The validation
is the drag coefficient of a sphere, compared against a published value. Source: the original project README
(2026-10-25), which named "about 0.47". Long-term context is in [PROJECT_BACKGROUND.md](PROJECT_BACKGROUND.md).

**Since 2026-11-02 the comparison is Reynolds-number matched ([D-009](DECISIONS.md)):** Brown and Lawler (2003) Eq. (19)
at each run's Re, about 0.42–0.445 for the planned runs. The band is about ±10 %, because the published data at this Re
scatter that much. Runs at several speeds must also show C_D rising with Re, about 12 % from 5 to 15 m/s
([Brown2003 notes](resources/notes/Brown2003.md)).

| Objective | Status |
|---|---|
| Tunnel built with flow conditioning | Planned. **Sized 2026-11-26** (D-022 to D-030; [cad/sizing/](cad/sizing/README.md)); the owner draws the CAD next |
| Airspeed measured with pitot tube + differential pressure sensor | Planned. The SDP810 reads on the bench: zeros −0.022 to −0.075 Pa (2026-11-23 and 2026-11-26, inside its ±0.08 Pa), correct sign |
| Drag force measured with load cell + HX711 | Planned. On the printed bench scale (2026-11-26, [EXP-002](docs/data_catalog.md#exp-002-load-cell-on-the-printed-bench-scale), Preliminary): 13,727.5 counts/g, straight within 0.025 g to 79 g; zero wander and lag 0.005–0.025 g |
| Load cell calibrated against known weights | Planned on the balance module. Bench practice done (EXP-002) with the masses weighed on 2026-11-19 ([EXP-001](docs/data_catalog.md#exp-001-calibration-mass-weighing)) |
| Sphere Cd validation run (deliverable) | Planned. Reference and pass criterion: [D-009](DECISIONS.md) (Accepted 2026-11-02) |
| Sensor interface circuit, designed by the owner: circuit → breadboard test → PCB | **Done 2026-12-12, Verified for function: the shield works** ([tests](docs/experimental_setup.md#assembly-and-tests-2026-12-12)). History: circuit drawn on paper 2026-11-17 (sheets 11–12, [D-018](DECISIONS.md), Accepted 2026-11-26; the agent drew it at the owner's request, and the owner, a beginner in electronics, learns it from [the walk-through](docs/electronics_walkthrough.md) and will draw it in the PCB program). Breadboard started 2026-11-18 (power wiring Verified by meter) and **completed 2026-11-23: every sensor connected and reading** ([as built](docs/experimental_setup.md#breadboard-as-built)). **Shield PCB designed by the owner in KiCad, 2026-11-23** ([D-020](DECISIONS.md), `PCB/arduino_shield/`): checks pass; **ordered 2026-11-26** (JLCPCB, 5 boards), after the breadboard was brought to the same configuration and passed. Planned 2026-11-01 ([TODO.md](TODO.md) P2) |
| On-tunnel display with a knob and menu, like the Ender 3's | **Dropped (owner, 2026-11-08; [D-012](DECISIONS.md)):** "this isnt a device", so all output goes to the laptop. Planned 2026-11-01 |
| Airfoil tests at set angles of attack | Planned (after validation). Owner, 2026-11-01: **preset angles** instead of the 2026-10-31 dial-and-servo idea, because a pivot would ruin the force measurement ([TODO.md](TODO.md) P3) |
| Flow visualization with a water-mist generator | Planned, optional, **last** (owner, 2026-10-31). Only a capped injection port and a test-section window are planned now ([TODO.md](TODO.md) P2) |
| Model-car downforce with a second, vertical load cell | Tentative: the owner's idea (2026-11-02, "just an idea"), after validation. The same vertical cell would measure airfoil lift ([TODO.md](TODO.md) P3). **2026-11-09:** lift may never be measured. If not, the owner will plug the sting hole, set a model car on the floor and study it with mist only (no force measurement) |

## 2. Wind tunnel configuration

**Nothing built. Sized 2026-11-26 (build step 1).** The sized layout is summarised below. Every number and its status
is in the dimension sheets in [cad/sizing/](cad/sizing/README.md), and the drawings are at revision F. The longer
table after it is **history only**: it keeps the earlier proposals with the status they had then. Where it
differs, the sized layout and [the register](#decisions-what-is-decided-and-what-is-not) win.

| Section (in flow order) | Sized layout, 2026-11-26 | Decision |
|---|---|---|
| Fan | AC Infinity CLOUDLINE S6 (arrived 2026-12-15) on a printed block with four pegs in its base's large holes, the block's top 64.5 above the bench; tunnel axis 175 above the bench; a separate printed inlet ring: a slotted socket over the neoprene-wrapped collar, held by one of the fan's own clamps | D-025, D-035 |
| Diffuser | Ø142 round (2026-12-15, matched to the S6's collar; Ø152 at sizing) → 250 square, 175 long (drawn 189 overall: the curve plus its end flanges, owner 2026-11-26), smooth S-curve loft, sharp corners; screens 12a, 12b (mid joint) and 12c; front half one print, back half four corner pieces | D-026, D-023, D-034 |
| Settling chamber | 250 × 250, 275 long: honeycomb (6 mm cells, 50 long) 25 after 12c, then 50 to 12d, 50 to 12e, 100 to the contraction; S taps 25 after 12e; three sections of four corner pieces | D-022, D-027, D-023 |
| Contraction | 250 → 100 square, 250 long, 5th-order wall; inlet ring (x 0–82) of four corner pieces, one-piece part 82–250 | D-022, D-023 |
| Test section | Inside 100.3 square, 310 long: front body 245 + extension 65. E taps 56 in (four walls), ball at 206, M taps in the side walls 12 above the floor; lift-off top panel 80–235, one window, black wall; floor inserts 60 × 70 | D-024 |
| Balance | Sealed load-cell box (door on the camera side) 145 below the axis; sting 85; shield 5 below the ball; image sting with a spare top panel | D-028, D-029 |
| Joints | Flanges 12 beyond 3 mm walls, M3 × 5 inserts, M3 × 12 (× 16 at screen joints), 1/4 in foam tape; J250 12 bolts, J220 12, J100 8 plus 2 pins | flange sheet (Proposed) |
| Overall | About 1.40 m from the fan inlet to the open exit (estimate: the diffuser drawn 189 long, plus about 38 mm of frames and tape in the joints; 1.34 m at sizing left the joints out); four printed cradles | supports sheet; note on D-027 |

Details and unknowns are in [docs/experimental_setup.md](docs/experimental_setup.md). The owner's sketches are in
[docs/sketches/](docs/sketches/README.md); a preliminary drawing package (pre-sizing, layout values for every TBD) is
in [docs/drawings/](docs/drawings/README.md).

| Item | State | Source |
|---|---|---|
| Construction | 3D-printed segments on the owner's Bambu Lab P1S, with alignment holes. Still segmented at 100 mm: the 250 mm settling chamber leaves no room for walls on the 256 mm bed. **Joints, Accepted 2026-11-09 (owner's sketch, [D-013](DECISIONS.md)):** bolted flanges, M3 screws into brass heat-set inserts, foam tape between the faces, screens clamped between the flanges in printed frames, so they can come out; sizes TBD. Proposed: PLA shells (black for the contraction and test section) and PETG-CF for clamped or loaded parts; **printed feet under each section instead of a plywood base (owner)** | [D-005](DECISIONS.md) (Accepted), [D-013](DECISIONS.md), [buy list](docs/buy_list.md) §2 |
| Tunnel type | **Accepted (owner, 2026-11-01): open-circuit blower, fan at the front.** Proposed order: fan → flexible coupling → wide-angle diffuser with screens → settling chamber → contraction → test section → **open exit** (no exit diffuser; Accepted 2026-11-26) | [D-007](DECISIONS.md) |
| Test section size | **Accepted (owner, 2026-11-01): 100 mm × 100 mm.** Proposed length 270–290 mm. Estimated total length 1.15–1.3 m with a 6-inch fan (owner's first target was about 1 m; more is allowed) | [D-008](DECISIONS.md), [length budget](PROJECT_BACKGROUND.md#tunnel-length-budget) |
| Fan type | A 6-inch inline duct fan with its own speed controller, on its own stand. **Model: the AC Infinity CLOUDLINE S6 (D-025, 2026-11-26)**; earlier open between it and the VEVOR VV-GDFJ-AC6 (D-011) (§3). Fan-to-tunnel joint (owner's design, 2026-11-08): the fan collar, wrapped in one layer of neoprene, slides snugly into a printed inlet sized from the measured collar; duct tape seals it | [D-011](DECISIONS.md), [buy list](docs/buy_list.md) §1 |
| Fan-to-chamber diffuser | Proposed (2026-11-02): area ratio 3.44 (152 mm round → 250 mm square), so the screens need K_sum ≥ 2.1. **Two screens (K ≈ 1.1–1.5 each) allow about 150–200 mm**; the minimum is about 115 mm with two screens, 195 mm with one and 335 mm with none. Below about 220 mm use curved walls or radiused inlet and outlet corners. Fillet the corners. **No flow straightener at the fan outlet**: the fan's swirl helps keep the diffuser attached. **2026-11-09:** with aluminium window screen (K about 0.75–0.85 at the fan outlet), plan **three** diffuser screens if the delivered wire is 0.010 in. **The ordered roll is 0.011 in (maker's spec,
2026-11-09):** two diffuser screens give K_sum 2.15, just enough; three are planned for margin. The first screen at the fan outlet costs about 24–28 Pa at 13 m/s, so consider placing it slightly into the diffuser | [Mehta1977](resources/notes/Mehta1977.md) (Figs. 5 and 7, §6.1; owner-checked), [buy list](docs/buy_list.md) §3 |
| Contraction | Proposed: contraction ratio 6.25 (250 mm → 100 mm square), 5th-order-polynomial wall, about 250 mm long (1.0 × inlet) | [Bell1988](resources/notes/Bell1988.md), [Abdelhamed2014](resources/notes/Abdelhamed2014.md), [Mehta1979](resources/notes/Mehta1979.md) |
| Settling chamber | Proposed: 250 mm square. A honeycomb (cell length 7–10 diameters, cells of about 2–3 mm, thin walls), then one or two screens at least 58 % open, then about 50 mm (0.2 D) to the contraction. Add a capped port after the last screen for optional mist injection. **Length 150–200 mm** with Mehta1979's 0.2 D spacing; **about 230–300 mm** if spaced for full turbulence decay: at least 500 wire diameters between screens (about 75–125 mm) and about 50 cell diameters from the honeycomb to the first screen (2026-11-02). Decide at sizing. **2026-11-09:** two settling-chamber screens (four or five screens in all, per Mehta1977/1979); a **printed honeycomb** (owner; for example 6 mm hexagons, 0.4 mm walls, about 50 mm long), with straws as the upgrade; wall pressure taps (S) for the airspeed reference. **Found while drawing (2026-11-09; open question 15):** with the chosen window screen and 6 mm cells, full-decay spacing gives about 380–390 mm plus frames, not 230–300 mm (our arithmetic) | [Mehta1979](resources/notes/Mehta1979.md), [Mehta1977](resources/notes/Mehta1977.md), [Scheiman1981](resources/notes/Scheiman1981.md) |
| Test section | Proposed: **closed** section with clear panels. Sphere at least about 0.5 D downstream of the contraction exit; sphere blockage about 3 % (at most 5 %); reference pressure reading at least 1.5√C upstream of the sphere; sphere at least 4√S from the test-section end. Together 2.7–2.9 h, i.e. 270–290 mm (estimate). **2026-11-08:** wall pressure taps at the entrance (E) and at the model station (M); a printed probe guide; a streamlined **sting shield** about 7.5 mm wide (5 mm hole for the 1/8 in sting) up to about 5 mm below the ball, because a bare sting would have about 115 % of the ball's drag. **2026-11-09 ([D-014](DECISIONS.md)):** the shield is fixed to a replaceable floor insert under the model | [Mehta1979](resources/notes/Mehta1979.md), [Cooper1998](resources/notes/Cooper1998.md), [PROJECT_BACKGROUND.md](PROJECT_BACKGROUND.md#blockage-correction-proposed) |
| Model access | **Accepted 2026-11-09 ([D-014](DECISIONS.md), owner): the top clear acrylic panel lifts off, held by magnets** (design later); whether a side panel also comes off is open. **The floor under the model is a replaceable insert:** a sphere insert carrying the sting hole and the shield, and a plain insert for model cars (replaces the floor plug). Agent's design points (Proposed): pins or lips locate each panel and insert; inner faces flush with the walls (the insert's front edge is just upstream of the ball); a foam gasket seals each panel; the pitot goes through a fixed wall; **no magnets near ferrous parts on the measured side of the balance**, and a non-magnetic sting. Owner's concept since 2026-11-01; the owner's 43 magnets (8 × 2 mm) suffice; 1/8 in acrylic | [D-014](DECISIONS.md), [session log](docs/sessions/2026-11-01-parts-review-and-kit-inventory.md), [buy list](docs/buy_list.md) §4 |
| Balance and controls layout | Proposed (2026-11-01): only the load cell and HX711 in a closed box under the floor (the sketch's "electronics house"). The Arduino in a separate box on a cable (no display or knob since D-012). **2026-11-09 ([D-015](DECISIONS.md), owner):** a printed sting mount screwed to the cell's top end; the owner's sting lock, a hand screw from the side, clamps the sting in the mount without glue; the sting is lifted out to change balls; overload stops at about 120 g; no separate hold-still pin. Optional (2026-11-02): leave room for a second, vertical load cell for airfoil lift or model-car downforce (P3). **2026-11-08:** the cell stands upright directly under the ball, the sting clamped only to its top end, its screw holes along the wind ([owner's sketch](docs/sketches/README.md)); the balance is a removable module so it can be laid on its side for calibration; each ball is press-fit (Delrin cannot be glued) onto its own full-length 1/8 in brass sting, so balls are changed by swapping the whole sting; the 5/32 in sleeve of 2026-11-08 is dropped ([D-016](DECISIONS.md), Tentative 2026-11-09, Accepted 2026-11-26; the owner found the tube would arrive only by 2026-11-19) | [PROJECT_BACKGROUND.md](PROJECT_BACKGROUND.md#measurement-and-analysis-approach-proposed) |

## 3. Hardware and instrumentation

Parts on hand are recorded from the owner's statements and the ECE kit's packing list (2026-11-01). The full kit list
is in [docs/experimental_setup.md](docs/experimental_setup.md#parts-on-hand). Prices below were seen on retailer
listings on 2026-11-01 unless marked otherwise; they are guides, not quotes.

| Item | Availability | Notes |
|---|---|---|
| Bambu Lab P1S 3D printer | On hand (owner has access, stated 2026-10-30) | Build volume 256 × 256 × 256 mm (manufacturer spec). **2026-11-09 (owner):** PLA and PETG-CF on hand (amounts unknown) and a hardened-steel nozzle, so PETG-CF can be printed |
| ECE2010 lab kit (WPI) | On hand, per its packing list (owner, 2026-11-01). Quantities are the packed ones, not counted | Includes LM741, LM348 and LMC6484 op-amps, LM311, 555, LM317T and LM7805CT regulators, transistors, MOSFETs, potentiometers (1 × 10 kΩ, 2 × 1 kΩ, 1 × 100 kΩ, 1 × 1 MΩ), resistors, capacitors, breadboard and jumper wires. No multimeter, soldering iron or power supply in the list (the owner has them separately) |
| Tools | On hand (owner): multimeter, soldering station, bench power supply, access to a workbench (2026-11-01); **6 in (150 mm) digital calipers** (battery thought dead; LR44/SR44 size), a **hand drill** and a **spirit level** (2026-11-08); access to a **school lab balance** (2026-11-08; a CGOLDENWALL HZ50002B, 5000 g, d = 0.01 g, owner 2026-11-19) | Models unknown. The bench supply's maximum voltage and current are unknown; they matter only if a 12 V DC fan is chosen. **Arrived by 2026-11-17 (ordered 2026-11-09/10):** tube cutter, a 0.7–3.0 mm drill-bit set, a pin vise, an LR44 for the calipers, an acrylic scoring knife ([buy list](docs/buy_list.md) §10). **Bought by 2026-12-12 (owner):** an AstroAI 6000-count meter, flush cutters, T18 tips (which ones not recorded) |
| Other electronics | Unknown | The owner thinks more is on hand (2026-11-01); not listed yet |
| Microcontroller | **On hand, working: Elegoo Mega 2560.** Blink upload **Verified** 2026-11-02 (owner's test) | Evidence, 2026-11-02:<br>• The owner read ATMEGA2560 on the main chip. The owner's 2026-11-18 photos show the R3 header layout: IOREF on the power header and pins marked SDA1 and SCL1 beside AREF. Whether those two pins join pins 20/21 is not measured.<br>• Windows listed it on COM3 with USB ID 2341:0042, which the Arduino AVR core (1.8.8, `boards.txt`) lists under "Arduino Mega or Mega 2560". USB serial number `13448474939351C0E828` identifies this board.<br>• The owner uploaded Blink with both delays changed from 1000 to 200 ms (Arduino IDE 2.3.10, board "Arduino Mega or Mega 2560", processor ATmega2560), and the "L" LED blinked faster. A faster blink proves the upload, because a blinking LED alone could be a factory-loaded sketch.<br>From the Mega 2560 Rev3 documentation (retailer pages; not checked on this board): 5 V logic; I²C on pins 20 (SDA) and 21 (SCL), also brought out next to AREF on R3 boards; ATmega16U2 USB-serial. Covers every planned sensor (no display or knob since D-012). **Wired to the breadboard 2026-11-18 (sheet 12, D-018; [as built](docs/experimental_setup.md#breadboard-as-built)):** SDA 20, SCL 21, HX711 DAT 2 and CLK 3, powered from the laptop's USB. **Reads all three sensors with the bring-up sketches (2026-11-23; [as built](docs/experimental_setup.md#breadboard-as-built))** |
| USB A-to-B cable for the board | On hand, carries data: the board enumerated on COM3 through it (2026-11-02) | The board's original cable was lost. The owner was ordering a UGREEN 5 ft cable (2026-11-01); which cable was used on 2026-11-02 is not recorded |
| Blower / fan | **On hand: the AC Infinity CLOUDLINE S6 (D-025, chosen 2026-11-26), bought and arrived 2026-12-15 (owner), before the airspeed readout works; not yet run.** Measured (owner, 2026-12-15): collar 141 inside, 144.5–145 outside at its tip ([D-034](DECISIONS.md)); axis 110.5 above the bottom of its base; base plate 129.52 × 140.92, riveted to the fan, four Ø11.49 and four oval holes ([supports sheet](cad/sizing/supports.md)). It came with its own circular duct clamps (one holds the fan socket, [D-035](DECISIONS.md)). Order date, seller, price paid and return deadline not recorded. History: open between two (D-011, 2026-11-09); the agent recommended the S6 | • **Why the S6 (agent, 2026-11-09; [buy list](docs/buy_list.md) §1):** about 2.0–2.1 m/s faster whatever the tunnel's true loss factor; maker's figures, where the VEVOR's 300 Pa is a seller's (at 250 Pa it would reach about 10.75 m/s, at 200 Pa about 10.0); an EC motor, likely steadier at low speed; a wider matched-Re range for the two-ball check.<br>• **AC Infinity CLOUDLINE S6, model AI-CLS6**: $99.00; maker's page (read 2026-11-08): 425 CFM, 503 Pa, PWM-controlled EC motor, 10 speed levels, 32.0 cm long. Retailers list 402 CFM. About 13.0–13.4 m/s with five window screens (straight-line estimate; 12.3–12.7 at 90 % of the curve).<br>• **VEVOR 6-inch inline duct fan, model VV-GDFJ-AC6**: $53.90 (owner, 2026-11-09); seller's figures 400 CFM, 300 Pa, AC motor with a speed controller, 60 W. About 11.3 m/s (10.8). Its "34 dB" claim is unlikely, so its 300 Pa may be optimistic.<br>Both validate; the VEVOR gives about 73 % of the S6's force at top speed. Earlier candidates and the unsuitable fans: [2026-11-07 log](docs/sessions/2026-11-07-top-speed-and-fan-search.md). Estimates: [buy list](docs/buy_list.md) §1 |
| Fan-to-tunnel joint | Owner's design (2026-11-08); **since 2026-12-15 a slotted PETG-CF socket squeezed onto the wrapped collar by one of the S6's own clamps ([D-035](DECISIONS.md); sizes Proposed)**; drawn straight 2026-12-16 (Ø150.5 inside, Ø156.5 outside, 27 deep; bolts to the diffuser on Ø166, flange Ø178, note on [D-034](DECISIONS.md)) | The fan's collar, wrapped in one layer of 1/16 in 40A neoprene (on hand: 2 sheets of 12 × 12 in, arrived by 2026-11-17; no single 480 mm strip fits, so two ~240 mm pieces butted end to end), slides snugly into a printed inlet sized from the measured collar (paper strip ÷ π); duct tape seals it. The fan stands on its own feet and never touches the print. [Buy list](docs/buy_list.md) §1 |
| Honeycomb + screens | **Screens on hand** (ordered 2026-11-09; arrived by 2026-11-17, owner; wire count not checked yet); honeycomb printed | **Screens: aluminium window insect screen, Saint-Gobain ADFORS FCS9222-M, Bright, 36 × 84 in roll from Home Depot, ordered 2026-11-09.** The maker's spec gives 18 × 16 mesh and 0.011 in wire, so 66.1 % open (computed); price paid not recorded; wire count and diameter to be checked on arrival. Also checked 2026-11-09: a 35 × 35 × 0.011 in mesh (37.9 % open) rejected; McNichols' and New York Wire's 18 × 16 × 0.011 in screens suitable ([buy list](docs/buy_list.md) §3). Four or five screens (two or three in the diffuser, two in the settling chamber; Mehta1977/1979, Scheiman1981). Rejected: McMaster 30 × 30 filter mesh (0.012–0.013 in wire, 37–41 % open: about 11.8 m/s top speed and patchy flow), Online Metals 24 × 24 × 0.014 in (44 %), McNichols perforated sheet, a TWP quote of about $200, Zoro's $65.59 sheet (too expensive). **Honeycomb: printed (owner, 2026-11-08)**, for example 6 mm hexagons with 0.4 mm walls, about 50 mm long; straws as the upgrade. Details: [buy list](docs/buy_list.md) §3 |
| Pitot tube | **Made in-house (owner, 2026-11-08)** | A 1/8 in brass total-pressure tube facing upstream, with wall static taps (four per station) at three stations: S (settling chamber), E (test-section entrance), M (model station). Probe − M gives q at the model position (flow map, calibration); S − E gives the airspeed during force runs, calibrated once against the probe (open question 10). Brass tube, 1/8 in silicone tubing and barbed tees **on hand** (ordered, reported 2026-11-10; arrived by 2026-11-17; [buy list](docs/buy_list.md) §5). The Dwyer 166-6 ($140–167) was not chosen |
| Differential pressure sensor | **On hand, arrived by 2026-11-17** (owner). The owner's photo shows `SDP810 - 125Pa`, `PN:1-101597-01`, the datasheet's order number. **On the breadboard, 2026-11-23: it reports scale factor 240 (the ±125 Pa part), zeroes at −0.022 Pa with the ports looped and reads + on High, − on Low (Verified for function; span not calibrated).** **2026-11-26, with the 0.1 µF film as C1 and no R1/R2: zero −0.042 Pa, later −0.075 Pa (chip 2 °C warmer), correct sign, 0 bad reads.** Connected by a PH 2.0 cable spliced to jumpers. Ordered 2026-11-09 from Mouser (owner; price paid not recorded; **order confirmed 2026-11-10: Mouser 403-SDP810-125PA, maker's part SDP810-125PA**, the ±125 Pa part): **one Sensirion SDP810-125Pa** (owner chose one, 2026-11-08), $29–35 (DigiKey 1649-1073-ND, Mouser 403-SDP810-125PA) | Datasheet reviewed 2026-11-08 ([notes](resources/notes/SDP8xx.md)): 0.08 Pa + 3 % of reading; 2.7–5.5 V; I²C address 0x25 on every 125 Pa part (a second sensor would need a multiplexer); four solder pins at 2 mm pitch; Ø3.5/5.2 mm barbs. **Every reading must be multiplied by 966 mbar / p_amb** (×0.95 at sea level; [Sensirion2024 notes](resources/notes/Sensirion2024.md)). Tubes are swapped between probe/M and S/E at two couplers on short pigtails |
| Load cell + HX711 | **On hand, arrived by 2026-11-17** (owner). Photo, 2026-11-17: the HX711 board's pads are RED, BLK, WHT, GRN, YLW and VDD, VCC, DAT, CLK, GND; the load cell's wires are red, black, white and green. **2026-11-23:** one TAL221 soldered straight to the HX711's pads after a resistance check at its free wire ends ("about" 1090 and 1000 Ω), and a female header on the HX711's Arduino side. RATE at 10 samples/s (from the 95.5 ms reading interval). A penny moves the reading about 33,300 counts (Verified response). **2026-11-26, on the printed bench scale ([EXP-002](docs/data_catalog.md#exp-002-load-cell-on-the-printed-bench-scale), Preliminary): 13,727.5 counts/g (0.639 mV/V), straight within 0.025 g from 2 to 79 g, hysteresis up to 0.022 g, creep +0.008 g in 6 min at 50 g, zero wander and lag 0.005–0.025 g, reading noise 0.003 g; the penny was 2.5 g.** **Excitation voltage 4.244 V** (2026-12-12, RED to BLK, through the shield; [tests](docs/experimental_setup.md#assembly-and-tests-2026-12-12)). Ordered 2026-11-09 from SparkFun (owner; price paid not recorded): **two TAL221 100 g** (SparkFun SEN-14727, about $16 each; one spare/possible lift cell; owner, 2026-11-08) and **one SparkFun HX711** (SEN-13879, $11.50) | Datasheet reviewed 2026-11-08 ([notes](resources/notes/TAL221.md)): 0.6 ± 0.15 mV/V, safe overload 150 % (150 g), errors ±0.05 % FS each, zero tempco ±0.1 % FS/10 °C. At gram loads the %FS figures are unspecified, so build step 5 must measure them. Drag 0.30–1.27 gf (3/4 in ball) and 0.54–2.31 gf (1 in) at 6.5–13 m/s (estimate) |
| Ambient pressure / temperature sensor | **On hand, arrived by 2026-11-17** (owner; cable resistance check 2026-11-18. **2026-11-23: SDA and SCL 4.81 V, chip ID 0x60, reads 99.6 kPa, 23.3 °C and 44.5 %, and responds to breath and touch. It reset once when its Dupont wiring was handled; the sketch detects that and sets it up again**): **Waveshare BME280 Environmental Sensor**, ordered 2026-11-09 instead of the Adafruit BME280 (2652, $14.95); seller and price paid not recorded | An RT9193-33 regulator and, per Waveshare's product page, an onboard 3.3/5 V level translator for the 5 V Mega. Gives air density and the SDP810's ambient-pressure correction. **Placement (agent, 2026-11-19):** in room air near the fan inlet, in its own open, vented printed holder, not inside the tunnel and not in the Arduino box. Inside, the air differs from the room by at most about 0.15 % in pressure and under about 0.4 °C (fan heating; estimate assuming ≤ 60 W into 0.156 kg/s), which moves the reference C_D by about 0.02 %, while a board in the flow would disturb it. The fan heating is to be checked once with the fan running (TODO P2). On arrival: SDA and SCL read about 5 V with only power connected, then the chip ID reads 0x60 (not a BMP280's 0x58) ([buy list](docs/buy_list.md) §7). **Waveshare's schematic** (filed 2026-11-17, [notes](resources/notes/WaveshareBME280.md)): header 1 VCC, 2 GND, 3 SDA, 4 SCL, 5 ADDR, 6 CS; 4.7 kΩ pull-ups to VCC on SDA, SCL, ADDR and CS, so the I²C address is 0x77 with ADDR left open and no extra pull-ups are needed. **Delivered cable (photo):** a 6-pin plug to six female Dupont sockets; red, black, blue, yellow, orange, green are taken as VCC, GND, SDA, SCL, ADDR, CS (inferred from the wire order). **Measured 2026-11-18, unpowered:** red to blue, yellow, orange and green 4.605, 4.617, 4.597 and 4.617 kΩ; black to blue 145.3 kΩ |
| Interface circuit | **Designed 2026-11-17 ([D-018](DECISIONS.md), Accepted 2026-11-26). Breadboard complete 2026-11-23: every sensor reads. Shield built and working 2026-12-12** | Sheet 12 of the [drawing package](docs/drawings/README.md): SDP810 and BME280 on I²C pins 20/21, HX711 DAT/CLK on pins 2/3; C1 0.1 µF at the SDP810, C2 10 µF at the 5 V entry, R1/R2 5.1 kΩ pull-ups drawn but not fitted, connectors J1–J3. All from the ECE kit and parts on hand: nothing to buy. **Laptop USB is the only supply** (about 100 mA in all against 500 mA, estimate). Breadboard first, then a shield PCB (KiCad recommended, or EasyEDA; owner to choose). Explained in the [walk-through](docs/electronics_walkthrough.md). **Bench result 2026-11-18:** 4.962 V at both pairs of rails and across C2, with USB from the laptop (meter model Unknown; [as built](docs/experimental_setup.md#breadboard-as-built)). **2026-11-23, every sensor connected:** 4.947 V on the rails, SDA and SCL 4.81 V; the I²C scan finds 0x25 and 0x77. **2026-11-26: the breadboard matches the shield.** The old C1 was a 1 µF electrolytic (marking read by the owner), now the kit's 0.1 µF film (108.9 nF); R1, R2 and their +5 V wires are removed; the scan, the SDP810's zero and its sign still pass, so the BME280 board's pull-ups alone carry the bus. **Shield PCB designed 2026-11-23 ([D-020](DECISIONS.md)):** J1–J3 are 2.54 mm headers for jumper wires in each part's pin order (J1 SCL, +5V, GND, SDA; J2 +5V, GND, SDA, SCL; J3 +5V, +5V, DAT, CLK, GND); C1 0.1 µF beside J1, C2 at the 5 V entry, R1/R2 unfitted pads; 101.6 × 53.34 mm, 2 layers; Gerbers in `PCB/arduino_shield/gerbers/`. **Ordered 2026-11-26** (owner; JLCPCB order Y6-12005915A, 5 boards, OSP finish, flying-probe test; price not recorded; received by 2026-12-12) after both capacitors were found to fit; schematic title block filled in (revision 1). **Built and tested 2026-12-12** (owner): female sockets on J1–J3, male pins to the Mega, R1 and R2 empty; no bridge by continuity; 5 V 4.947 V; the scan finds 0x25 and 0x77 through it, and every sensor reads as on the breadboard ([tests](docs/experimental_setup.md#assembly-and-tests-2026-12-12)) |
| Ribbon cable and connector kit | **On hand** (owner's photo, 2026-11-17) | elechawk kit: 24 AWG 20-wire ribbon cable, PH2.0 "male" connectors 2P–8P, PH2.0 male crimp pins, heat-shrink. No crimp tool is shown. The parts look male, so they would not mate with the SDP810's male pins (open question 19) |
| Display and knob | **Not needed (D-012, owner, 2026-11-08)** | All output goes to the laptop (the Arduino IDE's Serial Plotter for a live view) |
| Servo (airfoil pitch) | Probably not needed | The owner switched to preset angles of attack (2026-11-01). The 2026-10-31 dial-and-servo idea is kept in [TODO.md](TODO.md) P3 for reference |
| Magnets | **On hand: 43, round, 8 mm × 2 mm** (owner, 2026-11-09; probably neodymium, not confirmed) | Enough for the removable top panel (about 8 per panel; D-014) and a side panel if one is made removable |
| Acrylic sheet | **On hand** (ordered, reported 2026-11-10; arrived by 2026-11-17): clear cast acrylic, 1/8 in (3.2 mm), **four 8 × 12 in sheets** (owner, 2026-11-10) | For the window panels; cut by scoring and snapping. Each sheet (203 × 305 mm) gives one panel of about 300 × 120 mm plus a strip about 80 mm wide, so a window can be up to about 305 mm long (our arithmetic) |
| TAL221 bench scale (printed fixture) | **Printed and in use (owner, 2026-11-26)**: PLA, 20 % infill; the soldered TAL221 mounted on it | "TAL221 Load Cell Scale" by Thingiverse user bwilless (thing:4665143, CC BY), in `cad/third-party/tal221-scale-bwilless/` ([setup](docs/experimental_setup.md#bench-load-cell-scale-printed)). A horseshoe base holds the cell's fixed end; a Ø60 mm pan sits on the free end. The STLs match the TAL221 notes (Ø3.2 mm holes 6 mm apart, 39.9 mm span, a 6 mm gap for the cell). Pan about 9.34 g (slicer estimate). The designer specifies M3 × 10 screws at the base and M3 × 20 with nuts at the pan. No overload stop: keep at most about 80 g on the pan, never press it. Used for [EXP-002](docs/data_catalog.md#exp-002-load-cell-on-the-printed-bench-scale) |
| Calibration weights | **On hand** (owner, 2026-11-19) | The only set bought, from Amazon (listing and price not recorded): 50, 2 × 20, 6 × 10, 2 × 5 and 3 × 2 g, plus a 10 g hanging rod (10 g from the listing); the multiples labelled #1, #2, ... on tape. Not the 17-piece 10 mg–100 g set planned in the [buy list](docs/buy_list.md) §9. **Weighed 2026-11-19** ([EXP-001](docs/data_catalog.md#exp-001-calibration-mass-weighing)): −2.5 % to +1.1 % off nominal; together 165.5 g, 175.3 g with the rod, more than the TAL221's 150 g safe overload. Used on the bench scale in EXP-002 (2026-11-26; up to 79.44 g at once) |
| Mist or smoke generator (optional visualization) | Not decided; deferred to the end | The owner asked (2026-11-01) for one that makes thick smoke. Options compared in [TODO.md](TODO.md) P2; the agent's first choice is an ultrasonic mist maker |

Budget: no fixed budget (owner, 2026-11-01), but price-conscious. **The full buy list,
[docs/buy_list.md](docs/buy_list.md), totals about $315–505 before tax and shipping** (2026-11-09; the low end
with the VEVOR fan), plus up to about $100 for items that may already be in the house. Everything ordered on
2026-11-09/10 has arrived (owner, 2026-11-17). The owner's tracker, [docs/shopping_list.md](docs/shopping_list.md) (2026-11-10), lists what is
still to buy. The fan is bought (S6, arrived 2026-12-15; price paid not recorded). Left: up to about
$65–100 of "check house" items if none are at home (our sums of the listed prices; many are typical prices, not
checked).

## 4. Software and tooling

| Component | Status |
|---|---|
| Data acquisition firmware | **Bring-up sketches Implemented and run on the bench, 2026-11-23** ([firmware/README.md](firmware/README.md), [D-019](DECISIONS.md), Accepted 2026-11-26): `i2c_scan`, `hx711_raw_counts`, `sdp810_read`, `bme280_read`, each passing its walk-through test. `hx711_raw_counts` set to `AVERAGE_OVER = 1` (every raw reading) for EXP-002 on 2026-11-26 (D-019 note; the owner may set 10 again). **The logging firmware (one CSV line with every sensor, walk-through step 4) is Planned, not started.** Since D-012 (2026-11-08): log raw counts over USB to the laptop, which is also the live view (the Arduino IDE's Serial Plotter to start); no display or knob code. SDP810 commands and scale factor are in the [SDP8xx notes](resources/notes/SDP8xx.md). Pins and buses: sheet 12 ([D-018](DECISIONS.md)). Bring-up sketches proposed 2026-11-17, written 2026-11-23 |
| Analysis scripts (`analysis/`) | **`analysis/exp002_bench_scale.py` Implemented 2026-11-26** (standard library only): finds the load states in an HX711 log, fits counts against mass, and reports hysteresis, zero return, creep, drift and noise; run on EXP-002 (`python analysis/exp002_bench_scale.py`). The tunnel's analysis (C_D, blockage, airspeed) is Planned, not started |
| Serial capture (`scripts/serial_capture.ps1`) | **Implemented 2026-11-26 and used once** ([D-021](DECISIONS.md), Accepted 2026-11-26): records every line from the Mega to a new CSV with the PC's time in front; refuses to overwrite; Windows PowerShell 5.1, nothing to install. EXP-002 run02: 20,180 lines over 32 min, steady 95 ms interval. No automated test. Close the Arduino IDE first (it holds COM3) |
| Drawing package ([docs/drawings/](docs/drawings/README.md)) | Implemented 2026-11-09; a preliminary, pre-sizing design, not checked against anything built. **Revision C, 2026-11-10:** one full-length sting per ball, no sleeve or separate stems (D-016); stainless short M3 screws at the balance; the shield attached to the sphere floor insert; every parts-list status as ordered; the unused draft sheet code deleted (the page rebuilt byte-identical before the content changes). `python docs/drawings/page.py` rebuilds the page (standard library only). Checked: every callout has a parts-list row and every part is drawn (`parts never drawn: []`). The owner's private published copy on claude.ai matched revision B and has not been republished as C or D (owner's call; TODO P0). **Revision D, 2026-11-17:** electrical sheets 11 (system block diagram) and 12 (interface schematic, electrical parts list, net list); sheet 9's wiring note and HX711 pins point to sheet 12; parts-list statuses Ordered → On hand. `wtlib.py` gained an electrical key and title-block fields, refactored first with byte-identical output. **Sheet 12 revision E, 2026-11-23:** the connectors in each part's pin order (straight cables), a five-pin J3, C1 on the shield, the HX711 in board order with its pad names (D-020); sheets 1–11 unchanged; the last text-only edits could not be previewed (Edge stopped writing screenshots). **Revision F, 2026-11-26: sized** from D-022 to D-031 (stations, joints, bolt patterns, seams, taps, window and black wall, sealed box, image run as view H, cradles; parts list with items 55–57; TBD register cut to measurements and test prints; findings resolved). Every changed sheet previewed and the overlaps fixed; `parts never drawn: []`. **Not rebuilt for D-033 (2026-11-30):** item 98 still shows filament pins in the corner-piece seams, not the tongue and groove; listed as a known difference in the [drawings README](docs/drawings/README.md) |
| Sizing sheets ([cad/sizing/](cad/sizing/README.md)) | **Implemented 2026-11-26** (documentation): one dimension sheet per part (contraction, flanges, coupons, test section, diffuser, settling chamber, balance, supports) and two standard-library scripts, `contraction.py` and `profiles.py`, which write the Fusion points files in cm (ImportSplineCSV reads cm) and mm copies. Not checked against anything built, except the insert, magnet and tap holes, set from the test pieces (2026-12-31). **Updated 2026-11-30 for D-033:** the tongue-and-groove sizes, Fusion steps and gluing order in the [flange sheet](cad/sizing/flanges.md#the-corner-pieces-d-023); Test 5 tests that fit |
| Owner's CAD exports (`cad/main cad files/`, 3MF from Fusion 360) | **2026-12-31, all measured from the meshes:** C1, C2 and C3 cut into corner pieces (C3 in two models, one with the mist port); four pieces close into each whole section with no overlap ([settling-chamber sheet](cad/sizing/settling_chamber.md#corner-pieces-as-drawn-2026-12-31)); screen 12a's frame (`Frame 1.3mf`), its holes matching the ring and the diffuser; insert holes Ø4.1 in the corner pieces, the diffuser and the contraction's inlet ring; C3's tap sockets Ø3.4 and 9 deep; `Test 5.3mf`. The whole C1–C3 files keep the old hole sizes: print the corner files. **2026-12-29:** the fan ring finished (lip, four slots, Ø156.5 outside); the diffuser's round flange finished (Ø178, 6 × Ø4 × 6 deep on Ø166, chamfer 14.96), its six holes matching the ring's with 0.000 offset ([diffuser sheet](cad/sizing/diffuser.md)); coupons C1–C4 drawn as `Test 1.3mf` to `test 4.3mf`, all matching [coupons.md](cad/sizing/coupons.md). 2026-12-16: the diffuser re-exported at the Ø142 inlet (inside within 0.05 of the S-curve, wall 3.00). **In progress (2026-11-26/27):** the honeycomb, settling chambers C1–C3, the whole diffuser, the fan inlet ring and the contraction (two parts), drawn by the owner (D-017). Each checked by measuring the mesh: sizes, walls, flanges, every hole's size, position and depth, chamfers, curves against their equations (the contraction's inside within 0.029 mm), and mating holes lining up. All match the sheets, with the owner's kept changes (diffuser 189 overall, socket 27 deep; [diffuser sheet](cad/sizing/diffuser.md)). Still whole: the contraction's inlet ring is to be cut into corner pieces, with the tongue and groove in the seam faces (D-033); the diffuser is to be cut at its mid joint. Printed so far: only test pieces 1–4 (Test 5 printing) |
| Print plates (`cad/print plates/`, Bambu Studio 2.7.1 projects) | **2026-12-31**, made by the agent from the exports at the owner's request: `Test pieces 1-4.3mf` (printed) and `Test 5 x2.3mf` (printing). P1S 0.4 nozzle, 0.2 layers, 4 walls, 15 % grid infill, Generic PLA. Each was test-sliced from the saved file. How they were made: [session log](docs/sessions/2026-12-31-test-pieces-and-chamber-corners.md#5-commands-and-scripts-executed) |
| CAD checker (`scripts/check_mesh.py`, `/check-cad`) | **Implemented and tested 2026-11-27** (owner's request: "why not make a skill"): `info`, `layers`, `cut`, `match` and, since 2026-12-31, `corners` (closes a section from its four corner pieces and compares it with the whole one) on 3MF meshes, standard library; 17 unit tests in `tests/test_check_mesh.py`; procedure in `.claude/skills/check-cad/SKILL.md`. Reproduces the 2026-11-26 checks of the first four exports, and reads holes at their drawn size (Ø4.000 where the old area method read 3.98). Fixed the same day to notice small bosses on flat walls |
| Electronics walk-through ([docs/electronics_walkthrough.md](docs/electronics_walkthrough.md)) | Written 2026-11-17 for a beginner: the ideas needed, how the wiring and pins were decided, reading the schematic, power, the breadboard bring-up steps (Planned), breadboard to PCB, self-check questions, resources. Documentation only. Corrected 2026-11-18 from the delivered parts (HX711 pad names, SDP810 pin view, BME280 cable and first checks); steps 1–3 done on the bench 2026-11-23; §7 and §10 updated 2026-11-23 for the shield PCB (pin order, connector type, KiCad) |
| Shield PCB (`PCB/arduino_shield/`, KiCad 10) | **Built 2026-12-12 and Verified for function** (one of five boards, soldered by the owner; [tests](docs/experimental_setup.md#assembly-and-tests-2026-12-12)). Designed 2026-11-23, ordered 2026-11-26: drawn by the owner from KiCad's Arduino Mega shield template ([D-020](DECISIONS.md)). Final ERC: 69 warnings, all the template's labels on unused pins, 0 errors. Final DRC with schematic parity: 0 unconnected items, 0 parity issues, 9 harmless warnings. Gerbers (7 layers) and drill files in `gerbers/`, checked by the agent (layers, outline 101.6 × 53.34 mm, 112 pads and 113 mask openings per side, 118 holes); ordered from JLCPCB with these files (zip checked byte for byte), received by 2026-12-12. **2026-11-26:** title block filled in (revision 1); a KiCad local-history restore that night changed only the title block, one note's position and the plot settings (copper, nets and outline compared with `397c671`: identical). Agents check it with `kicad-cli` on a copy (commands in the [session log](docs/sessions/2026-11-23-sensor-shield-pcb.md#5-commands-and-scripts-executed)) |
| Weighing form ([docs/forms/calibration-mass-weighing.xlsx](docs/forms/calibration-mass-weighing.xlsx)) | Implemented 2026-11-19 and used once ([EXP-001](docs/data_catalog.md#exp-001-calibration-mass-weighing)): one sheet in Times New Roman (owner's request), the balance details, three readings per piece, and mean, spread and mean − nominal by formula; Excel computed them on the owner's copy. Reset to a blank template after the filled copy was filed in `data/raw/`. Built by an agent script in the scratchpad (not kept) |
| `scripts/sync_status.py`: Git sync check for agents | Verified by `tests/test_sync_status.py` (10 tests on throwaway local repos: behind, ahead, diverged, local-change collisions, empty remote). States seen live so far, each correct for the situation: `NO_COMMITS_YET`, `UP_TO_DATE`, `FETCH_FAILED`, `AHEAD` (the last two on 2026-10-31, in the owner's terminal) |
| `scripts/check_docs.py`: documentation consistency check | Verified by `tests/test_check_docs.py` (10 tests) and clean runs on this repo |
| `/catchup` | Verified 2026-10-29 by a fresh agent. States exercised live so far: `NO_COMMITS_YET` (2026-10-29) and `UP_TO_DATE` (2026-10-30, 2026-10-31, 2026-11-01, 2026-11-02, 2026-11-05, 2026-11-08, 2026-11-09, 2026-11-10, 2026-11-15, 2026-11-17, 2026-11-19, 2026-11-22, 2026-11-23, 2026-11-25, 2026-11-26, 2026-11-27, 2026-11-30, 2026-12-12, 2026-12-15, 2026-12-16, 2026-12-29, 2026-12-31); the others are covered by unit tests. |
| `/wrap` | Verified 2026-10-31. Run by an agent that did not write the skill, with `check_docs.py` at 0 failures. The owner committed and pushed with the commands it gave (`cc51fff..5bc60f0`, then `b710093`, `7db221f`, `9b42a07`, `748dae9`, `8fda08f`, `c04de1b`, `b22a45b`, `36f39eb`, `d7f5cdf`, `0351407`, `b08a151`, `0558370`, `507f71c`, `c768e2c`, `f4fa904`, `f5616a3`, `2ac0809`, `5cb8b7a`, `ce69a57`, `8904785`, `ff2ac6e`, `fd20afe`, `604ee42`, `1ffd4a1`, `f10f315`, `397c671`, `ac895a3`, `f210b9e`, `83d6fad`, `163e568`, `81e1b2a`, `97953af`, `52c7cb0`, `a4e45f8`, `f3298bb` and `d8eae4c`; `UP_TO_DATE` afterwards). One content error in its first run was corrected by the second ([log](docs/sessions/2026-10-31-literature-review-and-design-inputs.md)). |
| No-push guard (`.claude/settings.json`) | Verified 2026-10-29: `git push -h` was blocked by Claude Code for both the Bash and PowerShell tools. |

Dependencies: Python 3 standard library only, developed with Python 3.13 on Windows 11.
- On 2026-11-02, `python` on the owner's PC was **3.11.0** in both Git Bash and PowerShell. The `py` launcher listed
  3.10, 3.11, 3.12 and 3.14, but no 3.13. The tests pass under 3.11 (35 since 2026-11-27, 37 since 2026-12-31).
- Git 2.54, Git LFS 3.7 (installed, not enabled), GitHub CLI 2.97.
- openpyxl 3.1.5, installed for Python 3.11 by the agent on 2026-11-19 (`python -m pip install --user openpyxl`) to write
  the weighing form; not a project dependency. LibreOffice is not installed.
- Arduino IDE 2.3.10 with the Arduino AVR Boards core 1.8.8, installed by the owner on 2026-11-02 (versions read from
  the program file and the core's folder). `arduino-cli` is not installed, so agents cannot compile sketches; the owner's
  IDE compiles them on upload.
- Adafruit BME280 Library (Arduino), installed by the owner on 2026-11-23 for `firmware/bme280_read`; version not
  recorded yet.
- KiCad 10.0.7, installed by the owner (version from `kicad-cli version`, 2026-11-23) at
  `C:/Program Files/KiCad/10.0/`. Its `kicad-cli` lets agents export the net list, run ERC and DRC and plot PDFs from
  a copy of the project without opening it.
- Pillow 12.1.1 is installed for Python 3.11 (used 2026-11-23 to strip and compress photos); not a project dependency.
- Windows PowerShell 5.1 (part of Windows) runs `scripts/serial_capture.ps1` through .NET's
  `System.IO.Ports.SerialPort` (D-021); nothing to install. The Mega shows as `Arduino Mega 2560 (COM3)` on this PC
  (2026-11-26).
- Agents reading PDFs used `pdftotext` (Git for Windows) and PyMuPDF 1.28.2, which is installed on the owner's PC
  (Python 3.11). Neither is a project dependency. Claude Code's own PDF page rendering needs `pdftoppm` (poppler),
  which is not installed (2026-11-08), so render pages with PyMuPDF instead.

## 5. Current experiments

None running. Complete: EXP-001, the calibration mass weighing (2026-11-19,
[data catalog](docs/data_catalog.md#exp-001-calibration-mass-weighing)), and EXP-002, the load cell on the printed bench
scale (2026-11-26, [data catalog](docs/data_catalog.md#exp-002-load-cell-on-the-printed-bench-scale)). The bench
bring-up of every sensor (2026-11-23) and the 2026-11-26 breadboard checks are recorded as bench checks, not datasets
([as built](docs/experimental_setup.md#breadboard-as-built)); so are the shield's tests of 2026-12-12 ([tests](docs/experimental_setup.md#assembly-and-tests-2026-12-12)).

## 6. Work completed

- 2026-10-25: project plan written (original README: goal, hardware list, build order).
- 2026-10-29: repository, documentation system and agent workflow set up. See [the session log](docs/sessions/2026-10-29-github-setup-and-agent-handoff.md).
- 2026-10-30/31: literature review and design inputs.
  - Created `resources/` and reviewed three papers (Abdelhamed2014, Bell1988, Mehta1979).
  - Recorded D-005 (segmented printing), estimates of printable sizes and fan requirements, a list of further
    documents, and the optional mist-visualization idea.
  - Committed and pushed as `5bc60f0` and `b710093`. See [the session log](docs/sessions/2026-10-31-literature-review-and-design-inputs.md).
- 2026-10-31: reference library and electronics references.
  - The owner downloaded the whole "Wanted" list, plus the full AGARD-AG-336 volume.
  - The agent filed 13 documents (14 files) under the naming rule and kept two files over 25 MB local only (D-006,
    Tentative then; Accepted 2026-11-26).
  - It reviewed the HX711 datasheet and the ASEE 2024 balance paper (Weakly2024) and wrote a new "Wanted" list for
    the electronics.
  - Pushed as `7db221f`. See [the session log](docs/sessions/2026-10-31-reference-library-and-electronics.md).
- 2026-10-31: blockage-correction review and tunnel concepts.
  - Reviewed Maskell1963 and Cooper1998 from page images and proposed a blockage-correction method
    ([PROJECT_BACKGROUND.md](PROJECT_BACKGROUND.md#blockage-correction-proposed)).
  - Explained the electronics plan and the measurement chain to the owner.
  - Answered the owner's questions on mist streaklines and blower vs suction, and recorded the owner's
    angle-of-attack dial idea.
  - Committed and pushed as `9b42a07` on 2026-11-01. See [the session log](docs/sessions/2026-10-31-blockage-review-and-tunnel-concepts.md).
- 2026-11-01: parts review and kit inventory.
  - Recorded the ECE kit from its packing list and the owner's Elegoo Mega 2560 R3.
  - Assessed two parts the owner found: an FPV pitot kit (sensor range unsuitable) and a 120 mm fan (too small).
  - Proposed a fan type, pressure-sensor candidates, what to look for in each part with typical prices, removable
    magnetic panels and the interface-board plan.
  - Committed and pushed as `748dae9`. After that wrap, the same session:
    - filed the owner's first sketch in `docs/sketches/`;
    - recorded the owner's decisions: a blower with the fan at the front (D-007) and a 100 mm test section (D-008);
    - estimated the tunnel length by section, sting length and fan candidates;
    - recorded the owner's single test chamber with removable panels, the Ender 3–style knob menu, preset airfoil
      angles, and the tools on hand.
  - Part 2 committed and pushed as `8fda08f`. See [the session log](docs/sessions/2026-11-01-parts-review-and-kit-inventory.md).
- 2026-11-02: sphere C_D reference and flow-conditioning review.
  - Reviewed Morrison2013, Roos1971, Mehta1977 and Scheiman1981, then two papers the owner added the same day,
    Wieghardt1953 and Brown2003.
  - The owner checked the key values against the PDFs.
  - Recorded D-009 (the validation reference), the fan-to-chamber diffuser and settling-chamber design inputs, and the
    owner's model-car downforce idea.
  - Committed and pushed as `c04de1b`. See [the session log](docs/sessions/2026-11-02-cd-reference-and-flow-conditioning.md).
  - The follow-up (push record and the new repo URL) was committed and pushed as `b22a45b`.
- 2026-11-02/03: the Mega 2560 board brought up. The owner installed the Arduino IDE and uploaded a modified Blink,
  which Verified the board, the cable and the upload path (§3). Committed and pushed as `36f39eb`. See
  [the session log](docs/sessions/2026-11-03-mega-2560-board-test.md).
- 2026-11-05/07: top speed and fan search (documentation only; nothing bought or built).
  - The agent recommended a 13 m/s top speed, with validation runs from about 6.5 m/s (estimates; open question 3).
    The owner has not confirmed it (confirmed on 2026-11-08: D-010).
  - Explained what a fan's listed maximum static pressure means, and corrected the fan requirement: 400 CFM and
    300 Pa give only about 11.5–12 m/s, so 13 m/s needs about 500 Pa at 400 CFM.
  - Assessed the VEVOR 6-inch AC fan the owner found (unsuitable as listed), then searched for cheaper fans. None
    with a published pressure figure meets 13 m/s for less than the Cloudline S6's $99 (§3).
  - Committed and pushed as `d7f5cdf`. See [the session log](docs/sessions/2026-11-07-top-speed-and-fan-search.md).
- 2026-11-08/09: the buy list (documentation only; nothing bought or built).
  - Wrote [docs/buy_list.md](docs/buy_list.md) with the owner, section by section: everything the tunnel needs, what
    each part does, prices seen and what is on hand. Total about $315–505.
  - Recorded D-010 (13 m/s target), D-011 (fan: the S6, reopened the next day as S6 or VEVOR) and D-012 (no display
    or knob).
  - Filed and reviewed three documents with notes: the SDP8xx and TAL221 datasheets, and Sensirion's
    signal-compensation note, which shows that SDP810 readings need the ×966 mbar / p_amb correction.
  - Filed the owner's load-cell sketch in `docs/sketches/`.
  - Committed and pushed as `0351407`. See [the session log](docs/sessions/2026-11-09-buy-list.md).
- 2026-11-09: the owner's shopping tracker (documentation only; nothing bought).
  - Wrote [docs/shopping_list.md](docs/shopping_list.md): what is still to buy, with qty, price, link and status,
    grouped by store, and a "check the house first" section. It adds the pin vise for the wall taps, which the buy
    list named but never listed.
  - Corrected stale entries from before D-012 and the buy list (PROJECT_BACKGROUND, TODO, experimental_setup, a
    status note on D-002).
  - Committed and pushed as `b08a151`. After it: how the calibration masses hang (a printed attachment on the sting's
    end with a hook at the ball's centre, the owner's idea, and a light pan on a thread;
    [buy list](docs/buy_list.md) §9), committed and pushed as `0558370`. See
    [the session log](docs/sessions/2026-11-09-shopping-list.md).
- 2026-11-09: the drawing package and the owner's second sketch (documentation only; nothing bought, built or tested).
  - Drew a preliminary engineering drawing package of the whole tunnel from the docs: 10 sheets, a 70-item parts list,
    a TBD register and seven findings ([docs/drawings/](docs/drawings/README.md); pre-sizing, not for manufacture).
  - Filed the owner's sketch of the flanges, the load cell and the test chamber, compressed from 10.2 MB to 0.4 MB.
  - Recorded the owner's decisions: bolted flange joints (D-013), the top panel on magnets and replaceable floor
    inserts (D-014), and the sting mount with a thumb-screw sting lock (D-015).
  - Committed and pushed as `507f71c`. See [the session log](docs/sessions/2026-11-09-drawing-package.md).
- 2026-11-09: fan advice and the first order (documentation only; nothing built or tested).
  - Recommended the S6 over the VEVOR, with worst cases if the VEVOR's 300 Pa is optimistic, and explained how the
    top-speed and force estimates are made. The owner has not chosen yet.
  - Listed other experiments the tunnel could do later (ideas, not chosen; TODO P3).
  - Checked three mesh listings: a 35 × 35 × 0.011 in mesh (37.9 % open) is not suitable; McNichols' and New York
    Wire's 18 × 16 × 0.011 in screens are.
  - **The owner ordered the first part: the aluminium window screen** (Saint-Gobain ADFORS FCS9222-M, Bright).
  - Committed and pushed as `c768e2c`. See [the session log](docs/sessions/2026-11-09-fan-advice-and-screen-order.md).
- 2026-11-09/10: parts ordering (documentation only; nothing built or tested).
  - **The owner ordered everything on the buy list except the fan**, which is bought last, once the airspeed readout
    works, so its 30-day return window covers the real test.
  - Parts changed along the way: a Waveshare BME280 instead of the Adafruit (Waveshare states a 3.3/5 V level
    translator); the TUOFENG hook-up wire, with the 4-core cable now optional; stainless screws instead of a brass set
    (the panel magnets' pull is negligible, our estimate); one full-length sting per ball instead of the 5/32 in sleeve
    ([D-016](DECISIONS.md), Tentative then; Accepted 2026-11-26).
  - Advice recorded: a later top-down light for mist; how to make the wall taps (print a pilot, drill to finish);
    inch drill sizes; a straight probe through the open exit as an idea; the fan inlet as a separate printed ring.
  - Committed and pushed as `f4fa904`; the README was then brought up to date, committed and pushed as `f5616a3`. See
    [the session log](docs/sessions/2026-11-10-parts-ordering.md).
- 2026-11-10: order details and cylinder advice (documentation only; nothing arrived, built or tested).
  - Recorded the owner's answers: the acrylic is four 8 × 12 in sheets, and the Mouser order is 403-SDP810-125PA (maker's
    part SDP810-125PA), the ±125 Pa part.
  - Named the BME280 as the Waveshare in PROJECT_BACKGROUND and the drawings' parts list (rebuilt); fixed stale
    settling-chamber, diffuser-screen and sphere entries.
  - Advised against buying cylinders now (a 3/8 in brass tube, then McMaster plastic rod): not needed for the
    validation; a full-span 1/4 in Delrin rod would give about 6–8 gf at 13 m/s if a cylinder test is wanted later
    (estimate). See [the session log](docs/sessions/2026-11-10-order-details-and-cylinders.md).
  - Committed and pushed as `2ac0809`.
- 2026-11-10: consistency audit (documentation only; nothing arrived, built or tested).
  - At the owner's request, every folder checked against the latest decisions. Fixed: the sphere mount in
    docs/experimental_setup.md and PROJECT_BACKGROUND ("a fixed shield and a floor slot" → the replaceable sphere
    insert with the shield attached, D-014); leftover sleeve and stem wording (D-016); brass screws at the balance
    (stainless since 2026-11-09); order statuses in the buy list summary, the setup and the drawings' parts list;
    stale notes in the sketches, resources and data indexes. A dated note added to D-015.
  - Drawings revised to C: the sleeve and stem (items 61, 62) removed and one sting drawn from the ball to the mount.
  - Committed and pushed as `5cb8b7a` (2026-11-11). See [the session log](docs/sessions/2026-11-10-consistency-audit.md).
- 2026-11-15/17: time estimates and the CAD approach (planning only; nothing arrived, built or tested).
  - Estimated the owner's time: CAD 12–25 h (the owner's own estimate about 10 h); the whole project to the sphere
    validation about 70–155 h, roughly mid-January to mid-May 2027 at 6–8 h a week (estimates, not results).
  - Discussed agent-drawn CAD (Python CAD scripts) and desktop control; neither chosen. The owner draws all the CAD
    ([D-017](DECISIONS.md)). See [the session log](docs/sessions/2026-11-17-time-estimates-and-cad.md).
  - Committed and pushed as `ce69a57` (2026-11-17).
- 2026-11-17: the sensor circuit (documentation only; nothing wired or tested).
  - `/catchup`: `UP_TO_DATE` at `ce69a57`. The owner reported that every part ordered on 2026-11-09/10 has arrived,
    and that they use Fusion 360 (a dated note on D-017).
  - Drew the circuit as revision D of the drawing package: sheet 11, the system block diagram, and sheet 12, the
    interface schematic with an electrical parts list and net list ([D-018](DECISIONS.md), Tentative then; Accepted 2026-11-26). Filed
    Waveshare's BME280 board schematic ([notes](resources/notes/WaveshareBME280.md)): the board has its own I²C
    pull-ups, so none are fitted.
  - Answered the owner's questions: block diagram, schematic and flow chart; EasyEDA or KiCad (KiCad recommended;
    the owner's choice); the laptop as the only power supply; how the circuit becomes a shield PCB on the Mega.
  - Wrote [docs/electronics_walkthrough.md](docs/electronics_walkthrough.md) for a beginner (the owner has no
    electronics background), with snapshots of sheets 11 and 12 in `docs/images/`.
  - Marked the arrived parts On hand (shopping list "Got it", a note in the buy list, the drawings' parts list). See
    [the session log](docs/sessions/2026-11-17-sensor-circuit-design.md).
  - Committed and pushed as `8904785`.
- 2026-11-17/18: first breadboard work (no sensor connected).
  - Read the delivered parts from the owner's photos. The HX711 pads are named by wire colour, and the SDP810's pin order
    must be read from the datasheet's bottom view; the walk-through is corrected.
  - The owner wired the Mega, rails, C2 and signal rows. Continuity passed and the rails read 4.962 V.
  - The BME280 cable's resistances matched the schematic. Its 5 V check is next. See
    [the session log](docs/sessions/2026-11-18-breadboard-power-and-part-checks.md).
  - Committed and pushed as `ff2ac6e`.
- 2026-11-19: BME280 advice and the calibration mass weighing.
  - `/catchup`: `UP_TO_DATE` at `ff2ac6e`; the owner had moved the original photos out of the repo.
  - Answered: what the BME280 is for, and why it stays in room air in its own vented holder rather than inside the
    tunnel (estimates in §3).
  - Made a weighing form in Times New Roman at the owner's request; at school the owner weighed every calibration
    piece three times on a CGOLDENWALL HZ50002B (d = 0.01 g), re-zeroing before each reading. Filed as EXP-001, the
    first dataset. The set is not the one the buy list planned; corrected in the buy list, shopping list and
    drawings' parts list (item 76). Agent's advice: no pieces under 2 g are needed. See
    [the session log](docs/sessions/2026-11-19-bme280-advice-and-mass-weighing.md).
  - Committed and pushed as `fd20afe`.
- 2026-11-19 to 2026-11-22: the same session, continued after its first `/wrap`.
  - The owner pushed a ready-made PH 2.0 cable onto the SDP810's pins (a stiff fit; not powered yet; open question 19).
  - Questions answered (advice only): another builder's sensor mounting from a video frame (pressure fittings through
    the box wall, so nothing pulls on the sensor; not the same sensor as ours); the load-cell wire colours match the
    HX711 pad names directly; the cell's own 110 mm wires can reach an HX711 placed beside it, so the TUOFENG wire is for
    the HX711-to-Arduino cable; the calibration is done through the HX711, on the finished balance module.
  - **Reviewed the remaining papers** at the owner's request: Barlow1999 chapters 4, 6, 7, 9, 10 and §§12.1–12.3,
    Morel1975, Anthoine2004 and Bradshaw1964, with notes and owner checklists; ten proposals listed in TODO P1 for
    decision (findings in §11). See [the session log](docs/sessions/2026-11-19-bme280-advice-and-mass-weighing.md).
  - Committed and pushed as `604ee42`.
- 2026-11-22/23: sensor bring-up on the breadboard.
  - `/catchup`: `UP_TO_DATE` at `604ee42`.
  - The owner soldered a female header to the HX711 and one TAL221 to its pads (after a resistance check), spliced the
    SDP810's cable to jumpers and wired every sensor as sheet 12, with advice on soldering (700 °F; tip tinning),
    jumpers, breadboard rows, pin numbering and C1.
  - The agent wrote four bring-up sketches in `firmware/` ([D-019](DECISIONS.md), Tentative then; Accepted 2026-11-26). All passed: the I²C scan
    found 0x25 and 0x77 (chip ID 0x60); the HX711 runs at 10 SPS and a penny moves it about 33,300 counts; the SDP810
    reports scale 240, zeroes at −0.022 Pa and has the right sign; the BME280 reads 99.6 kPa, 23.3 °C and 44.5 % and
    responds. The BME280 reset under handling; the sketch now detects and recovers from that.
  - Four photos of the finished circuit compressed without GPS. See [the session log](docs/sessions/2026-11-23-sensor-bring-up.md).
  - Committed and pushed as `1ffd4a1`.
- 2026-11-23: the sensor shield PCB (design only; nothing ordered, built or tested).
  - `/catchup`: `UP_TO_DATE` at `1ffd4a1`.
  - The owner drew the Mega shield in KiCad 10 from its Arduino Mega shield template (`PCB/arduino_shield/`); the agent
    checked each save with `kicad-cli` on a copy. Fixed along the way: bare-chip symbols for the BME280 and HX711
    replaced by connectors; J1–J3 renumbered to each part's pin order (sheet 12's order would have put 5 V on the
    SDP810's SCL pin through a straight cable); a five-pin J3; parts kept off the Mega's USB and power-jack outlines;
    tracks kept off mounting holes and away from header pads.
  - Final ERC no errors, DRC 0 unconnected items; Gerbers re-exported with the outline and masks, checked and zipped for
    JLCPCB; not ordered ([D-020](DECISIONS.md)). The owner recalls using 1 µF for C1 on the breadboard.
  - At the wrap: sheet 12 redrawn as revision E. See [the session log](docs/sessions/2026-11-23-sensor-shield-pcb.md).
  - Committed and pushed as `f10f315`.
- 2026-11-24: the same session, continued after its first `/wrap`: confirmed the KiCad project is on GitHub; the owner
  found a printable TAL221 bench scale (Thingiverse, CC BY), which the agent checked against the TAL221 notes and filed
  in `cad/third-party/tal221-scale-bwilless/` (note on [D-017](DECISIONS.md)). Nothing printed. Committed and pushed as
  `397c671`.
- 2026-11-25/26: the shield order and the load-cell bench test.
  - `/catchup`: `UP_TO_DATE` at `397c671`; nothing left unpushed.
  - The owner measured the shield's capacitors: C2 fits; C1 (0.1 µF film, 108.9 nF) fits with its legs bent to 5 mm.
    The old breadboard C1 was 1 µF. With the 0.1 µF film as C1 and then R1 and R2 removed, the scan, the SDP810's zero
    and its sign still pass, so the breadboard now matches the shield.
  - The owner filled in the schematic's title block and **ordered 5 shield boards from JLCPCB** (OSP finish). A KiCad
    local-history restore the same night was checked: the copper is unchanged.
  - The owner printed the TAL221 bench scale and mounted the cell. The agent wrote `scripts/serial_capture.ps1`
    ([D-021](DECISIONS.md)) and recorded **EXP-002** (32 min, 23 load states from 0 to 79.44 g, a 6-minute creep test),
    then analysed it with `analysis/exp002_bench_scale.py`. See [the session log](docs/sessions/2026-11-26-shield-order-and-load-cell-bench-test.md).
  - Committed and pushed as `ac895a3`.
- 2026-11-26: build step 1, the sizing (design and documentation; nothing bought, built or tested).
  - `/catchup`: `UP_TO_DATE` at `ac895a3`.
  - Tools advice: the owner will buy an AstroAI multimeter, a T18 heat-set insert tip, flush cutters and a heat gun; no
    oscilloscope for this project (a friend's FNIRSI DST-201 is at hand if needed).
  - With the owner, every remaining tunnel decision, recorded as D-022 to D-031: chamber and contraction size, the
    four-corner-piece split, the test section, the S6, the diffuser, the chamber spacing, the sealed box, the image
    sting, the probe route, the public repository. The owner confirmed the older tentative decisions.
  - Two to-scale explainer pages for the owner (private on claude.ai), dimension sheets and points files in
    `cad/sizing/`, and the drawing package brought to revision F. See [the session log](docs/sessions/2026-11-26-build-step-1-sizing.md).
  - Committed and pushed as `f210b9e`.
- 2026-11-26 (later session): copyrighted PDFs, the decisions register, and the start of the CAD. Nothing was built,
  printed or measured.
  - `/catchup`: `UP_TO_DATE` at `f210b9e`.
  - **PDFs, D-031 option (a):** 13 publisher PDFs untracked and linked online. The local copies are unchanged (SHA-256).
  - **Decisions register:** the [register](#decisions-what-is-decided-and-what-is-not) added here, and every Status
    line in DECISIONS.md now starts with its current status.
  - **CAD:** the owner started drawing in Fusion 360, guided step by step. Drawn, not exported:
    - the curved diffuser, whole, with its round and square end flanges;
    - the fan inlet ring, on the 6 in collar placeholder;
    - screen 12a's frame;
    - settling chamber C1 with its corner wedges.
  - **Sizing sheets:**
    - the contraction and diffuser curves are exact control point splines, which the scripts print and check;
    - Fusion user parameters;
    - a counted joint table: 94 inserts and 94 screws;
    - corrections: D1's print orientation, the 12b lands, the mist port on a seam.

    See [the session log](docs/sessions/2026-11-26-pdfs-decisions-register-and-cad-start.md).
  - Committed and pushed as `83d6fad`.
- 2026-11-26 (CAD-exports session): the first CAD exports checked. Nothing was built, printed or measured.
  - `/catchup`: `UP_TO_DATE` at `83d6fad`.
  - The owner drew the honeycomb (249.4 outside, 247 inside the rim, 6 mm cells, 0.4 walls) and exported four parts
    as 3MF to `cad/main cad files/`: the honeycomb, C1, the whole diffuser and the fan inlet ring.
  - The agent checked each mesh by cutting sections. It found C1 in six separate bodies, no chamfer under C1's or the
    diffuser's insert flange (then fillets instead of chamfers), and a tapered fan socket. The owner fixed all of these
    in two rounds, and the final exports match the sheets.
  - Owner's decisions: keep the diffuser 189 overall (the 175 curve plus its end flanges) and the socket 27 deep (notes
    on D-026 and D-027). The tunnel is about 1.40 m long, not 1.34: the old figure left out the joints.
  - Found in the sheets: the honeycomb's corner spacers have nothing to push on (corner tabs on 12d's frame proposed,
    owner to choose), and the corner blocks are flat-ended as drawn. See
    [the session log](docs/sessions/2026-11-26-first-cad-exports-checked.md).
  - Committed and pushed as `163e568`.
- 2026-11-27: the CAD checker, settling chambers C2 and C3, and the contraction. Nothing was built, printed or measured.
  - `/catchup`: `UP_TO_DATE` at `163e568`.
  - **CAD checker (owner's request):** `scripts/check_mesh.py` with 15 tests and the `/check-cad` skill, so no checker
    is rewritten each session. It found the fan socket drawn Ø156.2 (sheet 156.1; harmless until the collar is
    measured).
  - **C2** passed first time. **C3:** three rounds, then one body with four S taps and the mist port.
  - **Mist port:** the owner chose one port on the camera-side piece; the agent proposed the port and its parts (a
    straight brass tube with a side hole, since an L-tip cannot pass the hole); the owner's sketch filed in
    `docs/sketches/`.
  - **Contraction:** drawn as the exact degree-5 spline (inside within 0.029 mm), wall from two crossed funnels, split
    at 82. The agent found that the J220 screws could not be put in behind the sloping wall (a sizing error); the owner
    chose to glue that joint ([D-032](DECISIONS.md)).
  - Explained on request: the J100 brass pins against the filament pins, the foam tape on one face only, why the
    C3-to-contraction joint has no screen, the contraction's split at 82, and why the spline is the equation. Two
    private explainer pages on claude.ai. See [the session log](docs/sessions/2026-11-27-cad-checker-c2-c3-contraction.md).
  - Committed and pushed as `81e1b2a`.
- 2026-11-30: how the corner pieces are glued. Nothing was drawn, built, printed or measured.
  - `/catchup`: `UP_TO_DATE` at `81e1b2a`.
  - The owner asked whether glue is strong enough, what is recommended online for gluing prints, and for a male and
    female feature that locks each piece's orientation. The agent estimated the seam stresses (at most about 0.5 MPa
    from the air, about 1.4 MPa from the foam tape between bolts), read one paper on epoxy and printed PLA
    ([Parodo2025](resources/notes/Parodo2025.md): several MPa), and drew the options on a private claude.ai page.
  - **[D-033](DECISIONS.md), owner:** a printed tongue and groove in every corner-piece seam (replacing the filament
    pins there) and a slow (20–30 min) two-part epoxy for every glued joint, including the joint at 82. Sizes
    Proposed until coupon C5. The pieces must be glued as two pairs, then the two halves.
  - **Glue bought (owner, 2026-11-30, after the wrap; recorded 2026-12-01):** after comparing J-B Weld, Loctite, Devcon
    and Gorilla products, the owner bought J-B Weld ClearWeld, a 5-minute epoxy, to be used after a timed dry rehearsal
    and the C5 glue test. The agent's first example, Loctite Epoxy Plastic Bonder, is a 5-minute epoxy by its data sheet
    (the agent's error, corrected).
  - Also, on request: a prompt for setting up the same GitHub and agent system in a separate new project (nothing in
    this repository changed for it). See [the session log](docs/sessions/2026-11-30-corner-seam-gluing.md).
  - Committed and pushed as `97953af` (2026-12-01).
- 2026-12-12: the sensor shield assembled and tested by the owner (physical work, guided by the agent).
  - `/catchup`: `UP_TO_DATE` at `97953af`. Found: the docs still called the 2026-11-30 session uncommitted, and the
    shield's arrival estimate (6–8 December) had passed with no record.
  - The boards had arrived. Before soldering, the agent read the KiCad file on a copy (which Mega pins carry signals,
    C2's + pad, pin 1 of each connector) and drew a soldering map. The owner chose **female sockets on J1–J3** after
    asking whether the BME280 needs a longer cable (yes, about 1 m; the agent withdrew its first advice of male pins on
    J2). Note on [D-020](DECISIONS.md).
  - The owner soldered C1, J1–J3, C2 and the male pins to the Mega. Checks before power found no bridge; the shield's
    5 V reads 4.947 V. Moved over one at a time, the SDP810 (zero −0.018 Pa, right sign), the BME280 (101.06 kPa,
    21.9 °C, 31.4 %, no reset) and the HX711 (zero sd 26 counts over 2.4 s, pan off) read as on the breadboard. HX711
    excitation 4.244 V. Not done: the 10 g step ([tests](docs/experimental_setup.md#assembly-and-tests-2026-12-12)).
  - The owner bought an AstroAI meter, flush cutters and T18 tips (which ones not recorded). See
    [the session log](docs/sessions/2026-12-12-shield-assembly-and-test.md).
  - Committed and pushed as `52c7cb0` (2026-12-12).
- 2026-12-15: the S6 fan arrived; the diffuser inlet, the fan socket and the fan stand settled (design only; nothing
  drawn, printed or run).
  - `/catchup`: `UP_TO_DATE` at `52c7cb0`. Found: the docs still called the 2026-12-12 session uncommitted.
  - A roadmap of the whole project for the owner, as a private Claude Docs document (not in the repository).
  - The owner bought the S6 and it arrived, earlier than "bought last" (note on D-025). Measured by the owner: collar
    141 inside and 144.5–145 outside at its tip, widening to about 147; axis 110.5 above its base; base plate
    129.52 × 140.92 with four Ø11.49 and four oval 4.55 × 5.90 holes, the same at every corner, riveted to the fan.
  - **[D-034](DECISIONS.md), owner:** the diffuser's inlet is Ø142 (was Ø152); `profiles.py` rerun, points files
    regenerated; area ratio 3.95, Mehta's 2θ 34.3° against about 48° allowed with three screens (agent's Fig. 5
    reading, owner check pending).
  - **[D-035](DECISIONS.md), owner:** a slotted PETG-CF socket held by one of the S6's own clamps; coupon C7 a
    full-depth slice. Note: the fan stand is a printed block with four pegs, Ø11, 6 tall, in the base's large holes.
  - Photos filed: the base (10) and the assembled shield (2). A filament estimate from the CAD exports: about
    4.5–6 kg of PLA, all black (owner), against 4 kg ordered ([buy list](docs/buy_list.md) §2). See
    [the session log](docs/sessions/2026-12-15-s6-arrival-and-fan-stand.md).
  - Committed and pushed as `a4e45f8` (2026-12-15).
- 2026-12-16: the diffuser and the fan ring redrawn for the S6 (CAD only; nothing printed, run or measured).
  - `/catchup`: `UP_TO_DATE` at `a4e45f8`. Found: the docs still called the 2026-12-15 session uncommitted, and two
    lists still asked whether solder is at home.
  - **The diffuser at the Ø142 inlet** passed its check in the third round (the outside loft first started at the old
    Ø158, then the chamfer under the round flange kept its fixed 7). Inside within 0.05 of the S-curve, wall 3.00.
  - **The fan ring:** the socket redrawn straight, Ø150.5 inside and Ø156.5 outside, 27 deep (note on
    [D-035](DECISIONS.md)). The owner's "about 147 over about 42" was a caliper reading, so the collar measurement
    27 mm in is no longer needed. In progress.
  - **Screw room (agent's 2026-12-15 error, found by measuring the ring):** on the Ø160 bolt circle the socket
    blocked every screw head by 1.0 mm. **The owner chose Ø166 bolts and Ø178 flanges** for the ring, the diffuser
    and screen 12a's frame (note on [D-034](DECISIONS.md)). Screen 12a's frame was never exported and is drawn new.
    See [the session log](docs/sessions/2026-12-16-diffuser-and-fan-ring-redraw.md).
  - Committed and pushed as `f3298bb` (2026-12-16).
- 2026-12-29 (wrapped 2026-12-30): the fan-to-diffuser joint finished and four test pieces drawn (CAD only; nothing
  printed, run or measured).
  - `/catchup`: `UP_TO_DATE` at `f3298bb`. Found: the docs still called the 2026-12-16 session uncommitted; the README
    and §3 still had the fan to buy; PROJECT_BACKGROUND called D-016 and D-018 Tentative. All corrected at the wrap.
  - Answered: the fan's return check needs no anemometer; an optional rough speed can come from the SDP810
    ([TODO.md](TODO.md) P0, the S6 task).
  - **The fan ring** passed in its second export of the day, **the diffuser's round flange** also in its second, and their six
    holes line up (0.000 offset). **Coupons C1–C4** passed first time. The owner took "C1–C4" for the contraction, so
    they are called Test 1 to Test 4. See [the session log](docs/sessions/2026-12-30-fan-joint-finished-and-test-pieces.md).
  - Committed and pushed as `d8eae4c` (2026-12-30).
- 2026-12-31: the first test prints, and the settling chamber cut into corner pieces.
  - `/catchup`: `UP_TO_DATE` at `d8eae4c`. Found: the docs still called the 2026-12-30 wrap uncommitted, and no print
    settings were recorded.
  - **Tests 1–4 printed and tried by the owner:** insert hole 4.1, bolt hole 3.3 works (3.4 kept, Proposed), magnet pocket
    8.2, tap socket 3.4. Every insert hole drawn so far was changed to 4.1.
  - **CAD:** screen 12a's frame; C1, C2 and C3 cut into corner pieces with the tongue and groove. All pass.
  - Found while checking: C3's tap sockets had been 3.0 short of the inside face since 2026-11-27, not 1.5 as recorded.
    Now 2.0, like Test 4.
  - Halves instead of quarters for C3 (owner's question) don't fit the printer. Coupon C5 became the small Test 5
    (note on [D-033](DECISIONS.md)), printing when the session ended.
  - `check_mesh.py corners` added with two tests. See [the session log](docs/sessions/2026-12-31-test-pieces-and-chamber-corners.md).

## 7. Data and analyses

Two datasets: [EXP-001](docs/data_catalog.md#exp-001-calibration-mass-weighing), the calibration weights' masses
(2026-11-19; the means are computed in its sheet), and [EXP-002](docs/data_catalog.md#exp-002-load-cell-on-the-printed-bench-scale),
the load cell on the printed bench scale (2026-11-26; raw `data/raw/2026-11-26_EXP-002_tal221-bench-scale/`, analysed
by `python analysis/exp002_bench_scale.py` into `data/processed/` and `results/`). See
[docs/data_catalog.md](docs/data_catalog.md). Bench checks of the electronics, including the pasted sketch outputs of
2026-11-23 and 2026-11-26, are in [docs/experimental_setup.md](docs/experimental_setup.md#breadboard-as-built); the
shield's of 2026-12-12 are in its [tests](docs/experimental_setup.md#assembly-and-tests-2026-12-12), with the pasted outputs in full in the
[session log](docs/sessions/2026-12-12-shield-assembly-and-test.md#6-measurements-and-results).

## 8. Results

| Result | Status | Source |
|---|---|---|
| True masses of the 14 calibration pieces and the hanging rod, each a mean of three readings, about ±0.01 g on the school balance; −2.5 % to +1.1 % off nominal | Preliminary result (the balance was not checked against a reference mass) | `data/raw/2026-11-19_EXP-001_calibration-mass-weighing/`; [EXP-001](docs/data_catalog.md#exp-001-calibration-mass-weighing) |
| Every sensor reads on the breadboard: I²C scan 0x25 + 0x77 (chip ID 0x60); SDP810 scale 240, zero −0.022 Pa (looped), correct sign; HX711 at 10 SPS, zero scatter 26 counts over 1.4 s, a penny step of about 33,300 counts; BME280 99.6 kPa, 23.3 °C, 44.5 %, responding | Verified for function only (no calibration) | Bench checks, 2026-11-23: [as built](docs/experimental_setup.md#breadboard-as-built); sketches in `firmware/` |
| Load-cell sensitivity about 13,300 counts per gram (0.62 mV/V) if the penny is 2.5 g; 10,700 (0.50 mV/V) if 3.11 g | Superseded by EXP-002 below: the penny was 2.5 g (2.43 g at 13,727.5 counts/g) | Same |
| Shield configuration on the breadboard (0.1 µF film C1, no R1/R2): scan 0x25 + 0x77 (ID 0x60); SDP810 zero −0.042 Pa, then −0.075 Pa (chip 2 °C warmer); correct sign; 0 bad reads | Verified for function only | Bench checks, 2026-11-26: [as built](docs/experimental_setup.md#breadboard-as-built) |
| The shield PCB works: no bridge by continuity; 5 V 4.947 V at J3; scan 0x25 + 0x77 (ID 0x60) through it; SDP810 zero −0.016 to −0.021 Pa, correct sign, 0 bad reads; BME280 101.06 kPa, 21.9 °C, 31.4 %, no reset; HX711 zero sd 26 counts (0.002 g) over 2.4 s with the pan off, 95.5 ms per reading; HX711 excitation 4.244 V | Verified for function only (no several-minute zero, no 10 g step through the shield; meter not stated) | Bench checks, 2026-12-12: [shield tests](docs/experimental_setup.md#assembly-and-tests-2026-12-12) |
| Load cell on the printed bench scale: **13,727.5 counts/g** (se 1.4; 1.399 × 10⁶ counts/N at g = 9.81); straight-line residuals max 0.025 g (rms 0.012 g) from 0 to 79.44 g; 0–11 g slope 0.14 % below the 0–79 g slope; hysteresis +0.004 to +0.022 g; zero return +0.011 to +0.013 g per cycle, +0.026 g over 32 min; creep +0.008 g in 6 min at 50 g; zero 10 s means sd 0.0045 g after 3 min; reading noise 0.003 g | Preliminary result (one run; unchecked balance; temperature not logged; printed scale, not the tunnel's balance) | `data/raw/2026-11-26_EXP-002_tal221-bench-scale/`; `analysis/exp002_bench_scale.py`; `results/2026-11-26_EXP-002_bench-scale-summary.txt`; [EXP-002](docs/data_catalog.md#exp-002-load-cell-on-the-printed-bench-scale) |
| Hole sizes for PLA prints on the P1S (0.2 layers, 4 walls, 15 % infill), judged by hand: M3 × 5 insert **4.1** (3.8–4.0 pushed plastic up), M3 clearance **3.3** passes, 8 mm magnet **8.2**, 1/8 in brass tube **3.4** (hole printed sideways) | Preliminary result (one print, one try per hole; no calipers; the insert not reported under a tightened screw, the tap not drilled or leak-tested) | Owner's report, 2026-12-31: [coupons.md](cad/sizing/coupons.md#results-of-test-1-to-test-4-owner-2026-12-31) |

Estimates are spread across these files; all are **calculations from assumed values, not results**:
- [PROJECT_BACKGROUND.md](PROJECT_BACKGROUND.md#order-of-magnitude-estimates): sphere drag, printable contraction
  sizes, fan requirements, the [tunnel length budget](PROJECT_BACKGROUND.md#tunnel-length-budget) with fan
  top-speed estimates, and the [top-speed trade-off](PROJECT_BACKGROUND.md#top-speed-trade-off-proposed) with the
  fan pressure needed for 13 m/s (2026-11-05).
- [resources/notes/HX711.md](resources/notes/HX711.md): the HX711 noise floor for example load cells.
- [resources/notes/Cooper1998.md](resources/notes/Cooper1998.md#what-it-suggests-for-this-project-proposed):
  blockage-correction sizes and test-section positions.
- [2026-11-01 session log](docs/sessions/2026-11-01-parts-review-and-kit-inventory.md#6-measurements-and-results):
  airspeed from candidate fans, drone-sensor range against our pressures, and the force on removable panels.
- [resources/notes/Brown2003.md](resources/notes/Brown2003.md): the reference C_D at the planned test conditions, and a
  pixel measurement of the paper's data near this project's Re. These are literature values, not our results.
- [resources/notes/Mehta1977.md](resources/notes/Mehta1977.md),
  [Scheiman1981.md](resources/notes/Scheiman1981.md) and [Wieghardt1953.md](resources/notes/Wieghardt1953.md):
  diffuser length and screen counts, screen K at low speed, and settling-chamber spacings.
- [docs/buy_list.md](docs/buy_list.md) (2026-11-08/09):
  - top speed of each fan with the real screen losses;
  - K and pressure loss of each candidate mesh;
  - sting drag with and without a shield, and load-cell error sizes at gram loads;
  - the inclined-manometer resolution, and straw and filament counts.

  Scripts in the [session log](docs/sessions/2026-11-09-buy-list.md#5-commands-and-scripts-executed).
- [docs/buy_list.md](docs/buy_list.md) §1 and §3 (2026-11-09): the S6-against-VEVOR comparison (top speed with lower
  VEVOR pressures and other loss factors, force, matched-Re range) and the 35 × 35 mesh's loss. Scripts in the
  [fan-advice log](docs/sessions/2026-11-09-fan-advice-and-screen-order.md#5-commands-and-scripts-executed).
- The [parts-ordering log](docs/sessions/2026-11-10-parts-ordering.md#6-measurements-and-results) (2026-11-09/10):
  the magnets' pull on screws at the balance, air heating by a light, the effect of humidity on density, press-fit
  interference for inch drill sizes, ball masses by material, and solder lengths for small calibration masses.
- The [time-estimates log](docs/sessions/2026-11-17-time-estimates-and-cad.md#6-measurements-and-results)
  (2026-11-15): CAD hours by part, the owner's hours by build stage, printer time and calendar time at assumed weekly
  hours.

## 9. Bugs, equipment issues, blockers

- **Not blocked: the sizing is done and the CAD is in progress (2026-12-31).**
  - The owner is drawing the parts first. Exported and checked: honeycomb, C1–C3 (whole and as corner pieces),
    contraction (two parts), fan ring, diffuser, screen 12a's frame, test pieces 1–5. Next: the contraction's inlet ring
    cut into corner pieces, the diffuser's mid cut, the fan stand, then the test section.
  - **Printing the first real parts (two C2 corners) waits on Test 5** (the seam's fit, printing on 2026-12-31) and on one
    check not reported yet: does the Ø4.1 insert hold when a screw is tightened firmly in it? If it spins, the insert hole
    changes in every part. C3's corners also wait on Test 4's drilling and leak test, and the contraction on a small test
    of the Ø2.0 filament-pin holes.
  - **The S6 arrived 2026-12-15**, before the tunnel can run (note on D-025), so its return window will probably close
    first (not reported as run by 2026-12-31). Run it on its own soon (starts, all 10 speed levels, no rattle; owner task). Its return deadline is not
    recorded.
  - The buy list is complete ([docs/buy_list.md](docs/buy_list.md)); orders are tracked in
    [docs/shopping_list.md](docs/shopping_list.md).
  - Still to report: the filament amounts on hand (PLA, PETG-CF; the tunnel needs about 4.5–6 kg of PLA, all black,
    against 4 kg ordered: estimate 2026-12-15, [buy list](docs/buy_list.md) §2), and which "check house" items are at home (power
    strip, sealant, super glue, heat-shrink, steel rule, files, hacksaw, tin snips). The epoxy is bought (J-B Weld ClearWeld, 2026-11-30, D-033).
    Solder, flux and wick are at home (2026-11-26).
- **Resolved 2026-11-26 (option (a), owner): copyrighted PDFs in a public repository** ([D-031](DECISIONS.md)). 13
  publisher PDFs are untracked and ignored by Git. They stay on this machine, and
  [resources/README.md](resources/README.md) links each one online. Still in Git: the NASA reports, Cooper1998 (AGARD)
  and the datasheets. **They remain in the Git history** (every commit up to `f210b9e`), because the history purge
  (option (b)) was not chosen. A fresh clone has their notes but not the PDFs.
- **Resolved 2026-12-12: the shield.** Ordered 2026-11-26 (5 boards, JLCPCB), received by 2026-12-12, one assembled by
  the owner and tested: every sensor reads through it ([tests](docs/experimental_setup.md#assembly-and-tests-2026-12-12)).
- Still open: the Adafruit library version; which wire moved when the BME280 reset; whether the SDP810's High barb is
  marked. **Answered 2026-12-12:** the HX711's excitation voltage, 4.244 V. **Moot since the shield replaced the
  breadboard (2026-12-12):** the two +5 V wires that fed R1 and R2, and the loose clipped wire near the Mega's power
  header on the breadboard. Answered 2026-11-23: the RATE
  setting (10 SPS, from timing), the SDP810's pin order and the BME280's wires. **Answered 2026-11-26:** the penny was
  2.5 g (EXP-002); the old C1 was 1 µF (now the 0.1 µF film); R1 and R2 are removed.
- **The HX711's reading noise on the bench scale is about 5× the 2026-11-23 figure** (sd 40 counts against 26 counts
  on the taped cell, EXP-002). Likely vibration or air movement on the 60 mm pan (not tested); a box over the scale and
  battery against charger would tell (TODO P2, optional follow-ups). It averages out; the zero's slow wander matters
  more.
- **Equipment issue (2026-11-23): the BME280 resets when its Dupont wiring is handled.** It then sleeps and repeats its
  reset values (71,853.4 Pa, 23.90 °C, 80.2 %). `bme280_read` now checks its mode and sets it up again, with a message.
  Fix: a firmer connection (since 2026-12-12 four jumpers to the shield's J2; later a long cable spliced onto the
  board's own, TODO P2), and a reset flag in the logging firmware. No reset in 17 lines through the shield (2026-12-12).
- Resolved by 2026-11-19: the owner's original photos (three with an EXIF GPS block) are out of the repo; only the
  compressed copies are committed.
- Resolved: the owner committed the 10.2 MiB sketch PDF uncompressed in `8fda08f` (under D-004's 25 MB limit). It stays
  in Git history.
- No known software bugs.
- Watch: at the 2026-11-02 `/wrap` the test suite took about 28 minutes (1,662.7 s) instead of the usual 13–16 s, and
  all 20 tests still passed. Cause unknown, not investigated. If it recurs, run the tests with `-v` to see which one
  stalls ([session log](docs/sessions/2026-11-02-cd-reference-and-flow-conditioning.md#8-errors-failed-approaches-and-troubleshooting)).
  It has not recurred since: 20 tests in 7.9–27.2 s at every run from 2026-11-02 to 2026-11-26.
- Network (resolved 2026-10-31): the PC lost its IPv4 address, which blocked GitHub and some other sites. If
  `FETCH_FAILED` with "Could not resolve host" comes back, see Lessons learned in
  [PROJECT_BACKGROUND.md](PROJECT_BACKGROUND.md#lessons-learned).
- Risk: the project folder is inside OneDrive. OneDrive syncing a `.git` folder can cause conflicts if the repo is
  edited from two machines. GitHub, not OneDrive, is the source of truth between machines.
- Local-only references: Barlow1999 and Ewald1998 (full AGARD-AG-336) are ignored by Git (D-006). A fresh clone from
  GitHub on a machine without OneDrive will not have them.
- Copyright: several PDFs are publisher-copyrighted (Mehta1979 and Wieghardt1953 under Cambridge Core terms; Roos1971
  AIAA; Brown2003 ASCE, "for personal use only"; Mehta1977 and Bradshaw1964 journal reprints; Morel1975 ASME), and the
  Abdelhamed2014 licence is not checked. Fine
  while the repo was private (D-003); **it went public on 2026-11-26 (D-031), and since then these are local only (see
  the resolved item above).** Barlow1999 is a commercial textbook and stays out
  of Git. AGARD-AG-336 states there are no restrictions on its distribution.

## 10. Open engineering questions

**Still open (2026-11-26):** 8 (the blockage correction, a decision); 9 and 17 (an inventory and a measurement, not
decisions); 14 (the second load cell). Two optional refinements: 6 (narrowing the reference band) and 13 (a sample
screen's pressure drop). **Answered, kept for their history:** 1–5, 7, 10–12, 15, 16, 18, 19. What is decided:
[the register](#decisions-what-is-decided-and-what-is-not).

1. **Microcontroller: answered for the board itself.** The owner's Elegoo Mega 2560 (5 V logic) works: the main chip
   reads ATMEGA2560 and a modified Blink uploaded (2026-11-02, §3). Still needed:
   - a check that the chosen pressure sensor and BME280 board work at 5 V on its I²C pins (20/21). On paper both do:
     the SDP810 takes 2.7–5.5 V with I²C up to VDD + 0.3 V (datasheet), and the Waveshare BME280 has an onboard level translator (maker's page).
     To confirm on the breadboard. **Answered 2026-11-23:** both answer on pins 20/21 at 5 V (scan 0x25 and 0x77) and
     read correctly;
   - **Answered from photos, 2026-11-18:** the board has the R3 layout, with pins marked SDA1 and SCL1 beside AREF.
     Keep using pins 20/21 until the two are shown by continuity to be joined. **2026-11-23:** the shield PCB joins
     SDA1/SCL1 to pins 20/21 in copper, so the continuity check is no longer needed for the shield.
   - **2026-11-17:** the wiring is drawn (sheet 12, [D-018](DECISIONS.md)). Waveshare's schematic shows the level
     translator with 4.7 kΩ pull-ups to VCC, so the board's SDA and SCL should sit at 5 V; to confirm on the
     breadboard (walk-through §6, step 1). An R3 board would let the shield PCB be Uno-sized.
2. **What is the op-amp signal conditioning for? Answered 2026-11-17 ([D-018](DECISIONS.md), Accepted 2026-11-26): nothing.**
   Proposed (agent, 2026-11-01): nothing in the measurement chain.
   - The HX711, a digital pressure sensor and the BME280 need no analog conditioning, and commercial digital sensors
     will be more accurate than an analog front end built here.
   - The owner's circuit design work goes into the interface board instead: connectors, I²C pull-ups, decoupling.
     No display or knob headers since D-012; no servo or angle dial with preset angles. See TODO P2.
   - **Owner's plan (2026-11-09):** breadboard first, then a PCB with female header sockets for the modules and DIP
     sockets for any chips such as op-amps, so parts plug in and can be swapped.
   - If an analog sensor is ever used, the kit's LMC6484 suits a single 5 V supply better than the LM741, which
     needs split supplies (TI calls the LMC6484 rail-to-rail; its datasheet is not yet in `resources/`).
3. **Top airspeed and sphere diameter. Answered 2026-11-08: 13 m/s target (D-010, Accepted); 3/4 in and 1 in Delrin
   balls (owner). Fan chosen 2026-11-26: the S6 (D-025), about 13.0–13.4 m/s.** Before D-025 the fan was open (D-011): about 13.0–13.4 m/s with the S6, about
   11.3 m/s with the VEVOR (estimates). 13 m/s is not a must-have: at 11 m/s the force is 71 % of that at 13 m/s and
   the predicted C_D rise is 7.8 % instead of 9.2 % (3/4 in ball at 6.5 m/s to the 1 in ball at the top speed). The
   history:
   - the owner's target top speed. **Proposed (agent, 2026-11-05): 13 m/s**, with validation runs from about
     6.5 m/s. Reasons (estimates; [PROJECT_BACKGROUND.md](PROJECT_BACKGROUND.md#top-speed-trade-off-proposed)):
     - the trend check gains little above it. Eq. (19) rises 8.7 % from the 20 mm sphere at 6.5 m/s to the 25 mm
       sphere at 13 m/s, and 9.8 % at 15 m/s;
     - one 6-inch fan listing about 500 Pa should just reach it. 15 m/s needs an 8-inch fan or two fans, and 1.5×
       the power;
     - q = 101 Pa fits a ±125 Pa sensor (full scale at 14.4 m/s).

     The cost: drag grows with V², so 15 m/s would give about 35 % more force (1.9 instead of 1.4 gf on the 20 mm
     sphere). If the real fan reaches only 11–12 m/s, the validation still works (about 1.0 gf and a 7 % rise at
     11 m/s). The owner confirmed it on 2026-11-08 (D-010);
   - the sphere diameters: proposed about 20 mm (3.1 % blockage) and 25 mm (4.9 %) for the two-size check.
     **Chosen 2026-11-08: 3/4 in (19.05 mm, 2.85 %) and 1 in (25.4 mm, 5.07 %) Delrin balls**, because inch balls are
     easier to buy in the US. Run the two sizes at **matched Re**, not matched speed: the 3/4 in ball at 13 m/s
     matches the 1 in ball at 9.75 m/s (D-009).
   - D-009's trend check needs runs over a range of speeds, so the fan should run steadily at low speed as well.
     The proposed low end is about 6.5 m/s (2026-11-05): below that the 20 mm sphere's drag is only 0.2–0.3 gf and q
     about 15–25 Pa, so fixed zero errors dominate.
4. **Pressure-sensor range. Answered 2026-11-08: one SDP810-125Pa** (owner chose one sensor over two). Its gain error
   (3 % of reading) is to be calibrated against a home-made inclined water manometer; every reading gets the
   ×966 mbar / p_amb correction. Background: dynamic pressure is only about 15–240 Pa for 5–20 m/s (estimate).
   - Candidates: ±125 Pa (SDP810-125Pa, SDP32), ±249 Pa (Honeywell HSC ±1 inH₂O) and ±500 Pa (SDP810-500Pa, SDP31).
   - Drone airspeed sensors (MS4525DO, ±1 psi) are ruled out: at 10 m/s, q is 0.44 % of their span (our arithmetic).
   - Choose after the top speed. With the proposed 13 m/s: ±125 Pa (the SDP810-125Pa).
5. **Load-cell capacity.** Expected sphere drag is only about 1–2 grams-force at 10–15 m/s in the 100 mm section
   (estimate).
   - Overload protection for model swaps is needed: small bar cells are typically rated for only about 120 % of
     capacity (§2).
   - The load cell also carries the sphere's support (sting/mount), whose drag must be measured and subtracted.
   - A smaller cell lowers the HX711 noise in grams but has less overload margin
     ([HX711 notes](resources/notes/HX711.md)).
   - **Answered 2026-11-08: the TAL221 100 g** (the smallest in its family with a datasheet), two of them, protected by
     overload stops set at about 120 g and by changing balls with the sting lifted out (D-015, 2026-11-09). Its errors are ±0.05 g each at full scale; how they scale at
     0.3–2.3 g loads is unspecified and must be measured in build step 5.
6. **Which published Cd value applies at the test Reynolds number? Answered 2026-11-02 ([D-009](DECISIONS.md),
   Accepted).**
   - The reference is Brown and Lawler (2003) Eq. (19) at each run's Re: about 0.42–0.445 for Re 1.3–2.5×10⁴. The band
     is about ±10 %.
   - Morrison2013 reads 7–11 % low here. Roos1971's points at this Re were excluded by Brown and Lawler for vibration.
   - Still open: the band could shrink with the original data tables near Re = 10⁴ (likely Lunnon 1928 and Vlajinac
     and Covert 1972, not checked).
7. **Exit diffuser: answered (none; D-007's open exit Accepted 2026-11-26).** The blower is decided (D-007). An exit diffuser would roughly halve
   the fan power (estimate) but add about 0.75 m, against the owner's 1 m target, so the proposal is an open exit.
   The owner confirmed it on 2026-11-26.
8. **Blockage correction for the sphere.** Proposed (2026-10-31): Maskell with θ = 2.5, plus a separate solid-blockage
   term ([PROJECT_BACKGROUND.md](PROJECT_BACKGROUND.md#blockage-correction-proposed)). Still open:
   - the solid-blockage formula (confirm in Barlow1999 ch. 9–10). **2026-11-22:** Barlow gives Thom's
     K V/C^{3/2} with K = 0.96 for bodies of revolution, but no chart covers a sphere; the total correction is worked
     out in the [Barlow1999 notes](resources/notes/Barlow1999.md), ch. 10, and is ready to propose for decision;
   - whether Maskell's flat-plate theory holds for a sphere (Maskell §2.6 flags rounded bodies). Proposed check:
     two sphere sizes;
   - θ for a sphere (1.85–2.8 across the cases in the sources);
   - Anthoine2004 (cylinders) reviewed 2026-11-22: for 2-D cylinders no correction works in every flow regime, which
     matters only for a later cylinder test ([notes](resources/notes/Anthoine2004.md)).
9. **What else is on hand? Mostly answered.** Recorded:
   - 2026-11-01: the ECE kit, a multimeter, a soldering station, a bench power supply and a workbench;
   - 2026-11-08/09: 6 in calipers, a hand drill, a spirit level, 43 magnets (8 × 2 mm), PLA, PETG-CF, a
     hardened-steel nozzle, and access to a school lab balance.

   Still unknown:
   - other electronics the owner thinks they have;
   - the bench supply's maximum voltage and current (needed only for a 12 V DC fan);
   - the filament amounts, and which "check house" items are at home (power strip, sealant, super glue,
     heat-shrink, steel rule, files, hacksaw, tin snips; solder, flux and wick are at home, 2026-11-26); not yet reported. Sandpaper, duct tape, screws,
     rubber feet and the scoring knife were bought instead (2026-11-09/10).
10. **Where is the airspeed reference measured during force runs? Answered 2026-11-26:** S taps in the settling
    chamber 75 before the contraction (D-023, D-027), E taps 56 into the test section and M taps in the side walls at
    the ball (D-024); the probe enters through the open exit (D-030). The history: A pitot directly ahead of the sphere would put its
    wake on it. Options:
    - a probe off the centreline;
    - wall static taps calibrated against a pitot at the model position in the empty tunnel.

    Either way, at least 1.5√C upstream of the sphere ([Cooper1998](resources/notes/Cooper1998.md)). Check Barlow1999
    ch. 6 (test-section calibration).

    **Proposed 2026-11-08, accepted in the owner's choices:** the contraction method. Wall-tap rings in the settling
    chamber (S) and at the test-section entrance (E) give Δp = q × (1 − 1/6.25²) = 0.974 q in theory. The real factor
    is calibrated against a home-made total-pressure probe and wall taps at the model station (M) in the empty tunnel.
    One sensor reads both pairs by swapping tubes at two couplers. Still to confirm in Barlow1999 ch. 4 and 6.
    **Confirmed 2026-11-22:** it is Barlow1999's standard method (Eq. 6.6). Refinements proposed from the reading (TODO
    P1): calibrate with the sting shield in place and at every speed, keep the S and E lines undisturbed during force
    runs, and place the E ring at least about 56 mm downstream of the contraction exit
    ([Barlow1999 notes](resources/notes/Barlow1999.md), ch. 6; [Morel1975 notes](resources/notes/Morel1975.md)).
11. **Fan speed control from the menu knob. No longer a goal (D-012, 2026-11-08):** there is no menu. The fan keeps
    its own controller, and the Arduino never switches mains. The S6 is chosen (D-025); hobbyists report driving it with a
    10 V PWM signal on its UIS port (not confirmed; D-011).
12. **Model attachment and sting lock. Mostly answered 2026-11-09 ([D-015](DECISIONS.md)); sized 2026-11-26** (sting
    85, mount and stops in [cad/sizing/balance.md](cad/sizing/balance.md); the hole fit waits on coupon C6). How the sphere fixes to
    the sting without twisting the load cell, and the form of the sting lock and overload stops.
    **Proposed 2026-11-08:**
    - each Delrin ball is press-fit onto its own 1/8 in brass stem (Delrin cannot be glued), drilled to the centre
      with a printed jig and the owner's hand drill;
    - the stem slides into a 5/32 in sleeve at the top of the sting (**dropped 2026-11-09:** each ball now gets its
      own full-length 1/8 in sting, swapped whole, since D-015 lifts the sting out anyway; [D-016](DECISIONS.md), Accepted 2026-11-26);
    - stops set at about 120 g.

    **Owner, 2026-11-09 (D-015):** the sting lock is a printed mount on the cell's top end with a hand screw that
    clamps the sting; the sting is lifted out to change balls, and the separate hold-still pin is dropped. Still to
    size in build step 1: the hole fit and depth, the screw length (printed knob on a stainless M3 screw, or a bought
    thumb screw) and the stop gap.
13. **Screens and honeycomb: bought or printed, and which mesh?** Added 2026-11-02. **Answered 2026-11-26:** three
    diffuser screens (D-026) and compact chamber spacing, 275 mm (D-027). **Mostly answered 2026-11-09:**
    aluminium window insect screen (18 × 16 mesh, 66–69 % open, about $10 a roll), four or five screens, and a printed
    honeycomb (owner). The items below were open before the sizing; the first, second and fourth are settled by D-026
    (three screens, 12a at the inlet) and D-027. Only the optional sample-screen measurement is left:
    - two or three diffuser screens. **2026-11-09:** the ordered roll is 0.011 in wire (maker's spec), so two just
      meet K_sum 2.1 (2.15); three are planned for margin, to be confirmed at sizing;
    - where the first diffuser screen sits (at the fan outlet it costs about 24–28 Pa at 13 m/s);
    - whether to measure a sample screen's pressure drop at about 2 m/s, where the formulas are extrapolated;
    - settling-chamber length: 150–200 mm, or about 380–390 mm plus frames with the chosen parts if spaced for full
      decay (the 2026-11-02 figure of 230–300 mm assumed finer wire and cells; open question 15).
14. **Plan now for a second, vertical load cell?** The owner's model-car downforce idea (2026-11-02) and airfoil lift
    (P3) both need one. Leaving room in the balance box costs little now. **2026-11-09:** a second TAL221 is being
    bought as a spare that could become the lift cell. The owner may never measure lift: a model car can instead be
    studied with mist, on the plain floor insert (D-014, 2026-11-09).
15. **Findings from the drawing package (2026-11-09). Settled at sizing, 2026-11-26** (D-023, D-024, D-027; the
    resolutions are listed under "Findings" in the drawing package, revision F). Our layout reasoning, not measurements
    ([docs/drawings/](docs/drawings/README.md), "Findings"):
    - **settling-chamber length:** with the chosen window screen (500 wire diameters = 127–140 mm between screens) and
      6 mm printed cells (≥ 150 mm after the honeycomb), full-decay spacing gives about 380–390 mm plus frames, not the
      230–300 mm in §2; Mehta1979's 0.2 D spacing gives about 200 mm (open question 13);
    - **taps meet the removable top panel:** E and M taps "one per wall" would put taps in the top panel (D-014), to be
      unplugged at every swap. Options: taps only in fixed walls, or a panel that stops short of the stations;
    - **the M-station floor tap** cannot sit at the sting hole; drawn 30 mm upstream on the sphere insert (offset TBD),
      or the station uses three taps;
    - **250 mm sections need splitting in cross-section:** with walls and flanges they are wider than the 256 mm bed,
      so the settling chamber and contraction inlet are printed in halves or as flat panels (D-005 covers splits along
      the flow only);
    - **the balance box sets the tunnel's height:** at layout values it hangs to about 158 mm below the centre line,
      lower than the chamber flanges (142 mm), so the test-section feet are the tallest and the fan stand must match;
    - **I²C length places the Arduino box:** with the BME280 near the fan inlet and the SDP810 near the test section,
      runs under about 1 m put the box near the middle of the tunnel;
    - **turning the sting-lock screw twists the load cell** unless the mount is held (D-015).
16. **What does the school lab balance read to? Answered 2026-11-19: 0.01 g** (CGOLDENWALL HZ50002B, capacity
    5000 g; owner). Added 2026-11-10. Every calibration mass is weighed on it, and the
    small check at 0.2–3 g needs about 0.001 g readability to know a 0.2 g mass to 1 %; at 0.01 g it is about ±5 %
    (our arithmetic). Owner to check the display or label. If it reads only to 0.01 g, use larger small masses or
    weigh several together.
    **2026-11-19:** 0.01 g is enough for the 2–50 g pieces (one step is 0.02–0.5 % of a piece). The set bought has no
    pieces under 2 g, and none are needed: the drag range (0.3–2.3 g) lies between the wind-off zero and the 2 g
    pieces, so the calibration interpolates (agent; [buy list](docs/buy_list.md) §9). The balance's own accuracy is
    unknown.
17. **Details to read off the delivered electronics. Mostly answered 2026-11-17/18 from photos:** the HX711 pad labels
    (by wire colour), the BME280 cable (6-pin plug to female Dupont sockets), and the Mega's R3 layout. The HX711's RATE
    setting: **10 samples/s** (2026-11-23, from the 95.5 ms reading interval). The excitation (RED to BLK): **4.244 V**
    (2026-12-12). Still open: whether the Mega has its own
    I²C pull-ups (about 10 kΩ from pin 20 to 5V, measured unpowered with R1 removed).
18. **Which PCB program? Answered 2026-11-23: KiCad 10** (the owner drew the shield in it; [D-020](DECISIONS.md)). The
    connectors are 2.54 mm pin headers for jumper wires (owner). The history: added 2026-11-17. The agent recommended **KiCad**: free and open, text files that live in
    the repo, widely used at work, and it exports a STEP model of the board for Fusion 360. EasyEDA is easier and orders
    boards from JLCPCB in one click. Fusion 360's electronics workspace is a third option (the free licence's limits
    not checked). The owner's choice then (TODO P2). Also open then for the PCB, and settled by D-020 (2.54 mm pin headers): the J1–J3 connector type (Dupont pins on the
    breadboard; locking Grove/JST-style plugs likely on the PCB, ordered when needed; owner, 2026-11-17).
19. **How does the SDP810 connect?** Added 2026-11-18. Its pins are male, 0.5 mm wide at 2 mm spacing. The owner's PH2.0
    kit looks male too, so it will not mate. Agent's suggestion: a pre-crimped female 4-pin JST PH 2.0 cable. JST's
    contact is made for a 0.5 mm post at 2.0 mm pitch, but the fit on this sensor is unproven: only 2.7 ± 0.7 mm of pin
    projects, its thickness is not stated, nothing latches or keys the plug, and C1 would move to the breadboard end.
    Fallback: solder wires to the pins, as first planned. Owner's choice. **2026-11-19 (owner): the plug the owner bought
    for the SDP810 would not push onto its pins.** It is a ready-made 4-pin PH 2.0 cable with metal contacts in the
    holes (seller not recorded); its holes line up with the pins, so the pitch is right, but it cannot be pushed on by
    hand. **Later the same day the owner pushed it on: it is a stiff fit, not a misfit** ("it was just a bit hard to
    push"). So the SDP810 connects by this cable (Implemented, unverified): C1 moves to the breadboard end, and the
    plug has no key, so its orientation must be marked and each wire's pin confirmed against the datasheet's p. 4
    bottom view before power. The I²C scan finding 0x25 is the real test. The soldering advice given in between is
    no longer needed. **2026-11-23: works.** The cable's far ends are spliced to jumpers; the owner wired it by pin
    number from the moulded "1", the scan found 0x25, and the sensor zeroes and reads the right sign (Verified on the
    bench).

## 11. Important measurements and findings

Measurements so far: EXP-001 and the bench checks of 2026-11-18 and 2026-11-23 (§8). Literature findings that shape the
design are summarized in the notes under `resources/notes/`. Worth noting:

- The ASEE 2024 balance matched C_D = 0.47 within 6 % without blockage or mount-drag corrections. By Maskell's
  formula its 3.4 % blockage alone would raise C_D about 4 %, so its agreement may hide offsetting errors
  ([Weakly2024 notes](resources/notes/Weakly2024.md); our arithmetic).
- At the planned 3–5 % blockage, the blockage correction is about 3.5–6 % of C_D. Its uncertainty comes mainly from
  the blockage factor θ (about ±0.65 % of C_D at 3 %), not from the choice between Maskell's and Hackett's methods
  (which agree within 0.1 %). Neither source has sphere data, so the correction should be checked with two sphere
  sizes ([Cooper1998 notes](resources/notes/Cooper1998.md); our arithmetic).
- **The expected sphere C_D at the planned Re is about 0.42–0.445, not 0.47, and it is known only to about ±10 %**
  (2026-11-02; [Brown2003 notes](resources/notes/Brown2003.md)).
  - Brown and Lawler's Eq. (19) and Clift's standard curve agree within about 1 %. Clift was fitted to almost the same
    data, so this is not an independent check.
  - Brown and Lawler's own plotted data at this Re sit about 7 % above Eq. (19), with about ±8 % scatter. That is our
    pixel measurement, with the axes checked against the Stokes region.
  - Brown and Lawler excluded Roos1971's high-Re points for vibration, the same judgement made independently here.
- **Fan-to-chamber diffuser and settling chamber** (2026-11-02; Mehta1977, Scheiman1981, Wieghardt1953):
  - two diffuser screens allow a diffuser of about 150–200 mm;
  - at about 2 m/s the settling-chamber screens have about twice their high-speed K and make no turbulence of their
    own;
  - a honeycomb followed by one screen gave far better turbulence reduction than screens alone.
- **The SDP810 reads about 5 % high near sea level unless corrected** (2026-11-08;
  [Sensirion2024 notes](resources/notes/Sensirion2024.md)). Sensirion's thermal sensors are calibrated at 966 mbar,
  and direct differential-pressure readings must be multiplied by 966 mbar / p_amb (×0.95 at 1013 mbar). Not in the
  datasheet; the BME280 supplies p_amb.
- **Screens cost more fan pressure than first assumed** (2026-11-08/09; our arithmetic, [buy list](docs/buy_list.md)
  §3). Four or five good screens lose about 33–48 Pa at 13 m/s, against the 18 Pa (0.18 q₀) taken from Mehta1979's
  typical figures. Most of it is the screen at the fan outlet, where the air is fastest. The fan then needs about
  1.55 q₀. A 41 %-open mesh would lose about 142 Pa and cut the S6's top speed to about 11.8 m/s.
- **A bare sting would weigh as much as the sphere in the drag reading** (2026-11-08; our arithmetic). A 1/8 in
  sting with 40 mm in the flow under a 3/4 in ball has about 115 % of the ball's drag (cylinder C_D 1.1 assumed). A
  fixed shield leaving about 5 mm exposed cuts it to about 0.1–0.2 gf.
- **The load cell's error figures are as large as the signal at low speed** (2026-11-08; [TAL221
  notes](resources/notes/TAL221.md)). 0.05 % FS is 0.05 g: 4 % of the drag at 13 m/s and 17 % at 6.5 m/s on the 3/4 in
  ball, if the full-scale figures held at gram loads. Its zero drifts 0.01 g/°C regardless of load. The calibration
  must measure the real behaviour at 0.2–3 g.
- **Drawing the whole tunnel exposed seven layout gaps** (2026-11-09; open question 15; our reasoning). The two
  largest: the settling chamber grows to about 380–390 mm with the chosen screen and honeycomb if spaced for full
  decay, and the 250 mm sections must be split in cross-section to fit the printer bed.
- **The panel magnets cannot pull measurably on screws at the balance** (2026-11-09; our dipole estimate, not
  measured). An 8 × 2 mm neodymium magnet makes about 90 µT at 60 mm and 19 µT at 100 mm. On an M3 × 10 screw at
  60 mm that is about 0.001 µN if weakly magnetic stainless and about 1 µN even if plain steel, about 1 % of the
  0.01 gf (98 µN) the balance aims to resolve; a steady pull also cancels in the wind-off zero. So stainless screws are
  used at the balance; the sting stays brass ([buy list](docs/buy_list.md) §4; script in the
  [session log](docs/sessions/2026-11-10-parts-ordering.md#5-commands-and-scripts-executed)). To check when built: the
  zero must not move when the top panel is lifted off and replaced.
- **The BME280 board needs no extra parts on the Mega's I²C bus** (2026-11-17;
  [Waveshare schematic notes](resources/notes/WaveshareBME280.md)). It carries 4.7 kΩ pull-ups to VCC on SDA and SCL and
  pulls ADDR and CS high, so R1 and R2 are not fitted and its address is 0x77, clear of the SDP810's 0x25. Confirmed
  on the bench 2026-11-23: SDA and SCL sit at 4.81 V and the scan finds 0x77.
- **The electronics run from the laptop's USB alone** (2026-11-17; our estimate): about 100 mA in all (Mega about
  50–80 mA, typical; SDP810 ≤ 5.5 mA; HX711 1.5 mA plus about 4.6 mA through the load cell; BME280 under 1 mA) against
  500 mA. A sagging supply cancels for the HX711 (ratiometric) and does not affect the two digital sensors. To check
  when built: the load-cell noise on battery against on the charger.
- **A pinout drawing's viewing side can reverse the order** (2026-11-18). The SDP8xx datasheet's p. 4 drawing is the bottom
  view and p. 12 the top view, so their pin orders run opposite ways. Reading the wrong one would swap VDD and GND.
- **The breadboard's power wiring works** (2026-11-18, owner's meter, Verified for this wiring only): 4.962 V at the left
  rails, the right rails and across C2, on the laptop's USB.
- **The calibration weights are up to 2.5 % off their stamped values** (2026-11-19, [EXP-001](docs/data_catalog.md#exp-001-calibration-mass-weighing), Preliminary
  result). Both 20 g pieces are about 1.1 % light, both 5 g pieces 1.1 % heavy, one 2 g piece 2.5 % light. The errors go
  both ways, so they belong to the pieces, not to the balance's scaling. Stamped values would put up to about 1 % into
  the load cell's slope; the measured masses are used instead. Repeatability: about 0.008 g per reading.
- **Inside or outside the tunnel makes almost no difference to the BME280's readings** (2026-11-19; our estimate):
  at most about 0.15 % in pressure and under about 0.4 °C from fan heating, about 0.02 % in the reference C_D. Its
  big job is the SDP810's ×966 mbar / p_amb correction (about 5 %), which needs only room pressure.
- **From the 2026-11-22 paper reviews** (literature, not measurements; [Barlow1999](resources/notes/Barlow1999.md),
  [Bradshaw1964](resources/notes/Bradshaw1964.md), [Morel1975](resources/notes/Morel1975.md),
  [Anthoine2004](resources/notes/Anthoine2004.md); owner check pending):
  - **The sting's drag cannot be found by running the sting without the ball.** Tare plus interference is measured with
    an image (mirror) support; Barlow puts it at 10–50 % of an airplane's minimum drag. Our estimate for the shielded
    sting is 8–16 % of the 3/4 in ball's drag.
  - **The planned S − E airspeed method is the textbook method** (Barlow Eq. 6.6). Bradshaw warns that in very small
    tunnels its factor may vary with speed, so it is calibrated at every speed (already planned), with the sting shield
    in place.
  - **The home-made probe's angle tolerance is smaller than assumed:** a square-nosed tube starts to read low near 8°,
    not ±10°.
  - **Sphere blockage, worked out:** about +3.9–4.0 % in q for the 3/4 in ball and +7.4–7.8 % for the 1 in ball (wake
    blockage about four-fifths of it); no published chart covers a sphere's solid blockage. Testing two sizes at the
    same Re is Barlow's own check of the corrections.
  - **Morel's contraction charts do not replace Bell1988 here:** their separation criterion assumes Re of order 10⁶; the
    settling chamber here runs at about 4 × 10⁴.

- **Every sensor works on the breadboard** (2026-11-23, owner's bench tests with the agent's sketches; Verified for
  function, [as built](docs/experimental_setup.md#breadboard-as-built)). The SDP810 zeroes at −0.022 Pa with its ports looped, inside its 0.08 Pa spec; the
  HX711's zero scatter (26 counts over 1.4 s, about 0.002 g by the rated output) is near the datasheet's floor and
  about 150 times smaller than the smallest expected drag (0.3 g); a penny gives about 33,300 counts, consistent with
  the TAL221's rated 0.6 ± 0.15 mV/V. None of this is a calibration.
- **Here the SDP810 factor 966 mbar / p_amb is about 0.970** (BME280: 99.6 kPa, 2026-11-23), so uncorrected readings
  would be about 3 % high on that day.
- **A BME280 that loses power for an instant goes to sleep and repeats its reset values** (2026-11-23), which look
  like plausible data (71,853.4 Pa, 23.90 °C, 80.2 %). Firmware must check its mode and flag resets.
- **A schematic's pin order is not the part's physical order** (2026-11-23, while drawing the shield). Sheet 12 numbered
  every connector 1 +5V, 2 GND, then signals, which is fine for loose jumpers; a plug-in cable keeps its wires in order,
  so a straight cable from that J1 would have put 5 V on the SDP810's SCL pin and ground on its VDD pin. The shield's
  connectors now follow each part's own order ([D-020](DECISIONS.md)).
- **The SDP8xx datasheet names no decoupling capacitor** (2026-11-23, text search of the PDF). The 0.1 µF on sheet 12
  was the agent's choice; the bench readings of 2026-11-23 were taken with a 1 µF part (its marking, read 2026-11-26),
  and those of 2026-11-26 with the 0.1 µF film. Both work.
- **The load cell's zero, not its sensitivity, limits the drag measurement** (2026-11-26,
  [EXP-002](docs/data_catalog.md#exp-002-load-cell-on-the-printed-bench-scale), Preliminary). On the printed bench
  scale the TAL221 and HX711 are straight to better than 0.025 g from 2 to 79 g, and the 0–11 g slope matches the
  0–79 g slope within 0.14 %, so calibrating with the 2–50 g pieces and reading 0.3–2.3 g in between is justified (the
  2026-11-08 worry that the %FS error figures might swamp gram loads did not show at this level). But the zero wanders
  (10 s means sd 0.0045 g) and lags after a load (0.01–0.02 g, +0.026 g over 32 min): 2–8 % of the smallest drag (0.3 g,
  the 3/4 in ball at 6.5 m/s), about 1–2 % at 13 m/s. So every drag reading needs a wind-off zero right before and
  after it, repeated cycles, and no heavy load on the cell shortly before.
- **The shield works, and the HX711 excites the load cell at 4.244 V** (2026-12-12, [tests](docs/experimental_setup.md#assembly-and-tests-2026-12-12)). Every sensor reads
  through the shield as it did on the breadboard. With EXP-002's 0.639 mV/V the cell gives about 2.7 mV at 100 g, so
  the 0.3–2.3 g drag range is about 8–63 µV (our arithmetic). The HX711 needs its supply at least 0.1 V above the
  excitation; the shield's 4.947 V leaves 0.70 V.

- **What the sizing showed** (2026-11-26; our arithmetic and layout, not measurements):
  - A 250 mm square section with 3 mm walls and 12 mm flanges is 280 mm across. That is too wide for the 256 mm bed,
    and even half a section needs 297 mm across the bed's diagonal. So the big sections print as four corner pieces.
  - The 1 in ball needs about 310 mm of test section for the preferred 4√S (90 mm) behind it; 270 mm gives only 2.3√S.
  - The diffuser's corners expand up to 40.8° per side at mid-length (the flats 22.8°); the middle screen sits there.
  - With the sting mount stacked on the cell, the load-cell box reaches 145 mm below the axis, lower than the chamber's
    flanges (140); an axis 175 mm above the bench leaves 30 mm under it. The tunnel is about 1.34 m long (corrected in
    the CAD session to about 1.40 m: the diffuser drawn 189 long, and the joints' frames and tape; note on D-027).
  - Fusion 360's ImportSplineCSV sample reads its numbers as centimetres, so the points files are written in cm.

## 12. Highest-priority next steps

See [TODO.md](TODO.md) for the full list. In order:

1. **Owner:**
   - commit and push this session ([commands](docs/sessions/2026-12-31-test-pieces-and-chamber-corners.md#13-manual-git-commands-as-given-to-the-owner));
   - **try Test 5 dry** (push the tongue straight into the groove) and say if it is tight, snug or loose; **tighten an M3 screw
     firmly in Test 1's 4.1 insert** and say if it spins; look at the undersides of Test 4's bosses. If the first two
     pass, print two C2 corners;
   - **finish Test 4:** drill the 3.4 tap from the dimple, glue in a 20 mm stub, check it for leaks (before C3 is printed);
   - **run the S6 on its own** at all 10 speed levels while it can still be returned, and note the return deadline;
     measure one stick-on foot's height (the stand's block). The collar 27 mm in is no longer needed (2026-12-16);
   - **CAD (D-017), in progress** (exported and checked: honeycomb, C1–C3 with their corner pieces, contraction in two
     parts, fan ring, diffuser, screen 12a's frame, test pieces 1–5):
     - **first, cut the contraction's inlet ring (`Contraction Part 2`) into four corner pieces**, with the tongue and
       groove following its curved walls ([D-033](DECISIONS.md), [flange sheet](cad/sizing/flanges.md#the-corner-pieces-d-023));
     - a small test for the Ø2.0 × 5 filament-pin holes, before the contraction is printed;
     - the diffuser cut at the middle of its curve (87.5 from the curve's start), flanges around the wall there;
     - choose what the honeycomb's spacers push on (corner tabs on 12d's frame proposed) before drawing them;
     - then the screen frames and spacers, the test section (its front flange's pins to match the contraction's
       exit), the balance and the supports ([cad/sizing/README.md](cad/sizing/README.md));
     - export each part as 3MF to `cad/main cad files/` and say so: the agent runs `/check-cad`;
     - before the first real chamber is glued: a timed dry rehearsal of the halves step, and the Test 5 strips glued as
       practice ([cad/sizing/coupons.md](cad/sizing/coupons.md#test-5-the-seam-strip-2026-12-31));
     - coupon C7 (a full-depth slice of the fan ring, PETG-CF, tried on the fan with its clamp; can be drawn now that
       the ring is finished) and the fan stand, a block with four Ø11 pegs 6 tall ([supports sheet](cad/sizing/supports.md)), once the foot is measured;
     - check the agent's Fig. 5 reading at A = 4.0 ([TODO.md](TODO.md) P0, the document checklists);
   - **close the bring-up** (TODO P0): the Adafruit BME280 Library version, which wire moved when the BME280 reset;
     mark the SDP810's High barb;
   - smaller open items: whether to republish the drawings' private claude.ai copy (still revision B; the repo copy is
     revision F); whether to shorten this file; the filament amounts and "check house" items; the bench supply's
     rating; the document and paper-note checklists (Parodo2025's added 2026-11-30); the four procedure proposals left
     from 2026-11-22 (#3, #4, #9, #10; #5 is in the supports sheet); the spare-neoprene proposal.
2. **Agent, with the owner at the bench: the combined logging sketch** (walk-through step 4, TODO P0), now that the
   shield carries all three sensors (2026-12-12). Recorded with `scripts/serial_capture.ps1` (D-021), then a 10-minute
   run with a steady sample rate.
3. **Agent:** check each export (`/check-cad`); put Test 5's result into the sheets; make the Bambu Studio plate for the
   two C2 corners when asked. The hole sizes from Tests 1–4 are in the sheets (2026-12-31). The filament estimate is done (2026-12-15: about 4.5–6 kg of
   PLA, [buy list](docs/buy_list.md) §2); refine it from the slicer's weights.
4. **Owner:** download the remaining electronics datasheets (Bosch BME280, LM741/LM348/LMC6484) and the S6's manual.
5. **Owner, remaining equipment checks** (TODO P2): the spare TAL221's resistances, the Mega's own I²C pull-ups, the
   screen's wire count. Optional: the EXP-002 follow-ups (noise source, hysteresis against drift, temperature).
6. **Later, when the Arduino box and the BME280 holder are drawn:** the long sensor cables (TODO P2), about 1 m for the
   BME280.

## 13. Repository

- Local path: `C:\Users\nuhbm\OneDrive\Desktop\nuhs projects\2 - Wind Tunnel`
- Remote: `origin` → https://github.com/nuhshaheer/wind-tunnel (**public since 2026-11-26**, D-031; holds `cc51fff`, `5bc60f0`, `b710093`,
  `7db221f`, `9b42a07`, `748dae9`, `8fda08f`, `c04de1b`, `b22a45b`, `36f39eb`, `d7f5cdf`, `0351407`, `b08a151`,
  `0558370`, `507f71c`, `c768e2c`, `f4fa904`, `f5616a3`, `2ac0809`, `5cb8b7a`, `ce69a57`, `8904785`, `ff2ac6e`, `fd20afe`, `604ee42`, `1ffd4a1`, `f10f315`, `397c671`, `ac895a3`, `f210b9e`, `83d6fad`, `163e568`, `81e1b2a`, `97953af`, `52c7cb0`, `a4e45f8`, `f3298bb` and `d8eae4c`). The account was `nuhshaheer-2007` until
  2026-11-02, and the old URL redirects. The local `origin` points at the new URL (checked 2026-11-02, 2026-11-15, 2026-11-17, 2026-11-18, 2026-11-19, 2026-11-22, 2026-11-23, 2026-11-25, 2026-11-26, 2026-11-27, 2026-11-30, 2026-12-12, 2026-12-15, 2026-12-16, 2026-12-30 and 2026-12-31).
- Branch: `main`

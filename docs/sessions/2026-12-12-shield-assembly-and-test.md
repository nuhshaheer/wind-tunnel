# 2026-12-12: Sensor shield assembly and test

- **Session ID:** unknown (scratchpad folder `377197269655`)
- **Agent:** Claude Opus 5.5 (Claude Code, VS Code extension)
- **Commit:** not committed yet

## 1. Starting state and objective

`/catchup`: `UP_TO_DATE` at `97953af` (the 2026-11-30 gluing session, committed and pushed by the owner on
2026-12-01). No local changes. `check_docs.py` 0 failures, 0 warnings; 35 tests passed.

Discrepancies found at the catch-up:
- PROJECT_STATUS.md still gave `81e1b2a` as the last commit and called the 2026-11-30 session "not committed yet".
  SESSION_LOG.md's row for that session said the same, though `97953af` had committed and pushed it.
- The shield boards' arrival estimate (6–8 December) had passed, and their arrival was not recorded.
- No CAD export newer than 2026-11-27 in `cad/main cad files/`.

Objective (owner): "my circuit borads arrived. i want to soder on the connections". The plan was male pins under the
shield for the Mega, female sockets for J1, J2 and J3, then the capacitors.

## 2. Work completed

- **Catch-up report**, with the discrepancies above. Fixed at this wrap.
- **Owner reported:**
  - the shield boards had arrived (date not stated);
  - bought: T18 tips ("idk which specifc ones you wanted me to buy, so i jus picked some"), the AstroAI meter and
    flush cutters (dates and prices not stated).
- **The shield design read before soldering** (agent, on a copy of `PCB/arduino_shield/` in the scratchpad: a
  `kicad-cli` PDF plot and a parse of the `.kicad_pcb`):
  - The template's Mega headers P1–P7 have 86 holes; J1–J3 add 13 (99 in all, as the TODO said).
  - Only these Mega pins have tracks:
    - P1 (power header): +5V and both GND;
    - P2 (the 10-pin header by AREF): SCL, SDA and GND;
    - P4 (D7–D0): D3 and D2;
    - P6 (D14–D21): SDA/20 and SCL/21;
    - P7 (the 36-pin double row): only a spare GND and +5V, duplicates of P1's.
  - P3 and P5 (analog) connect to nothing.
  - C2's square pad is +5V. Pin 1 of each of J1–J3 is its square pad, with the nets of D-020.
  - Nothing on the shield's underside sits over the Mega's USB outline except bare board.
- **Advice given** (all Proposed):
  - A labelled soldering map of the top side (scratchpad PNG, not kept).
  - Order: C1, then J1–J3, then C2, then the Mega headers last, with the Mega holding them straight.
  - Mega rows: the single rows P1–P6 (P3 and P5 only for support); P7 optional.
  - Tips: a chisel or bevel T18 tip (T18-D16, -C2, -C3 or -D24), not a fine conical one or an insert tip.
  - Each joint: 1–2 s of heat on pin and pad together; add flux if OSP copper wets slowly.
- **J2: female, not male.**
  - The agent first advised male pins on J2, because the BME280's cable ends in female Dupont sockets.
  - The owner asked: "dont we need the bme280 to have longer cables?" Yes. The holder is on the fan stand and the
    Arduino box beside the contraction ([supports sheet](../../cad/sizing/supports.md), items 89 and 91), about 0.8 m
    apart along the bench (our arithmetic), so about 1 m of cable.
  - A long cable spliced onto the BME280's own cable and ending in male pins gives two plug-in contacts per wire with a
    female J2. So the agent withdrew the male-J2 advice, and the owner kept female sockets on all three.
  - Also given: I²C over about 1 m should work at 100 kHz with the BME280 board's 4.7 kΩ pull-ups (estimate). R1 and R2
    are the fallback. Twist SDA with GND and SCL with +5V (from the agent's memory, not from a source in `resources/`).
    The BME280 holder could also sit nearer the Arduino box (an option, not decided).
- **Owner soldered the board:**
  - C1 first; then J1–J3, C2 and the Mega headers ("done soldering the board");
  - which Mega rows, whether P7, and which tip: not stated.
- **Checks.**
  - The owner reported "plugged in" before reporting any check.
  - The owner then asked what P1 and P2 are (KiCad names, not printed on the board) and sent Arduino's Mega 2560 Rev3
    pinout (PDF, CC BY-SA 4.0, last update 16/12/2020). The agent restated the checks in that pinout's pin names.
  - Bridge checks: all clear (§6).
- **Sensors moved over one at a time**, each with its bring-up sketch: the SDP810 on J1, the BME280 on J2, the HX711
  on J3. All read as on the breadboard (§6).
- **Measured:** the HX711's excitation, 4.244 V; the shield's 5 V at J3, 4.947 V.
- **Not done:** the 10 g step ("i dont have the pan connected. i think its fine").

## 3. Files and equipment affected

Equipment:
- one of the five shield boards assembled (owner): male pins to the Mega, female sockets on J1–J3, C1 the kit's 0.1 µF
  film, C2 the 10 µF electrolytic, R1 and R2 empty;
- the sensors moved from the breadboard to the shield, so the breadboard is out of the circuit. The shield covers the
  Mega's headers, so its jumpers to the breadboard must have come out (inferred, not reported);
- the BME280 is connected to J2 by four male-to-male jumpers, its ADDR and CS wires free;
- the HX711 is connected to J3 by five male-to-male jumpers;
- the TAL221's bench-scale pan was not fitted.

Documentation changed at the wrap:
- PROJECT_STATUS.md;
- TODO.md;
- DECISIONS.md (a note on D-020);
- docs/experimental_setup.md (shield section renamed "Shield PCB (assembled and tested)", with a new "Assembly and
  tests, 2026-12-12" subsection; HX711 excitation; tools; change history);
- docs/shopping_list.md;
- firmware/README.md;
- docs/sessions/SESSION_LOG.md;
- the 2026-11-30 log's commit field (backfilled `97953af`);
- this log.

Scratchpad only (not kept): a copy of the KiCad project, two PDF plots, PNG renders and the soldering map.

## 4. Experimental procedures performed

All physical work was done by the owner at the bench and reported in chat. The meter for every reading was not stated:
the owner's AstroAI was new, and earlier readings were on a friend's FNIRSI DST-201.

1. Soldering, in the advised order: C1, J1–J3, C2, then the Mega headers. Whether the owner kept that order after C1
   was not confirmed.
2. Continuity checks in beep mode, with the shield off the Mega and USB out. The pins are named as on Arduino's pinout.
3. Powered through the laptop's USB:
   - the 5 V at J3 with no sensor;
   - then each sensor connected with USB out, followed by `i2c_scan` and its read sketch at 115200 baud.
4. HX711 excitation, DC volts from the RED pad to the BLK pad.

## 5. Commands and scripts executed

Agent:
```bash
python scripts/sync_status.py --fetch          # catch-up and wrap: UP_TO_DATE at 97953af
git status --short; git log --oneline -15
python scripts/check_docs.py
python -m unittest discover -s tests
# on a copy of PCB/arduino_shield/ in the scratchpad:
"C:/Program Files/KiCad/10.0/bin/kicad-cli.exe" pcb export pdf --layers "F.Cu,B.Cu,F.SilkS,Edge.Cuts,Dwgs.User" --mode-single --output top.pdf arduino_shield.kicad_pcb
"C:/Program Files/KiCad/10.0/bin/kicad-cli.exe" pcb export pdf --layers "F.SilkS,Edge.Cuts,Dwgs.User,F.Fab" --output top_silk.pdf arduino_shield.kicad_pcb
```
Scratch Python, not kept:
- PyMuPDF rendered the PDFs to PNG;
- a regex parse of the footprints and each pad's net;
- Pillow drew the soldering map;
- `statistics` on the 26 HX711 lines.

Owner, from the Arduino IDE: `i2c_scan`, `sdp810_read`, `bme280_read`, `hx711_raw_counts`, unchanged from
`firmware/`. `hx711_raw_counts` has `AVERAGE_OVER = 1`; the 95.5 ms line interval agrees.

## 6. Measurements and results

Status: **Verified for function only**. The units come from each sketch's header. Uncertainty: the sensors' own, plus
the meter's (model not stated). Summary in
[experimental_setup.md](../experimental_setup.md#assembly-and-tests-2026-12-12).

**Raw observations: continuity, beep mode** (owner):

| Touch | Result |
|---|---|
| +5V ↔ GND (power header, 5th and 6th pins) | No beep |
| +3V3 ↔ +5V | No beep |
| AREF ↔ GND | No beep |
| D2 ↔ D1/TX0 | No beep |
| J1, J2: each pin to its neighbour; J3: pins 2–3, 3–4, 4–5 | No beep ("all no beep") |
| J3 pins 1–2 (both +5V) | Beep |

Not reported: the J1-to-J2 SDA and SCL beeps.

**Voltages** (owner, DC):
- J3 pin 1 to pin 5, the shield's 5 V: **4.947 V**;
- HX711 RED to BLK, the excitation: **4.244 V**.

**SDP810 on J1** (owner):
- `i2c_scan`: "found 0x25  SDP810";
- High and Low: "high and low were correct";
- whether the ports were joined by a tube for the zero: not confirmed;
- `sdp810_read`, columns `time_ms,dp_Pa,sensor_T_C,bad_reads`:
```
11159,-0.017,25.14,0
12171,-0.016,25.13,0
13184,-0.019,25.14,0
14195,-0.019,25.14,0
15207,-0.017,25.15,0
16220,-0.017,25.15,0
17231,-0.019,25.14,0
18244,-0.020,25.15,0
19256,-0.021,25.15,0
```

**BME280 on J2** (owner), `i2c_scan`:
```
i2c_scan: scanning SDA pin 20 / SCL pin 21 every 5 s
Scanning...
  found 0x25  SDP810
  found 0x77  BME280 board? chip ID 0x60 = BME280, correct
```
`bme280_read`, columns `time_ms,p_Pa,T_C,RH_pct,sdp_factor`:
```
4259,101062.9,21.95,31.5,0.9558
5267,101061.7,21.94,31.4,0.9559
6274,101063.5,21.94,31.3,0.9558
7281,101059.4,21.93,31.4,0.9559
8289,101060.3,21.93,31.3,0.9559
9296,101063.0,21.93,31.4,0.9558
10304,101063.2,21.93,31.6,0.9558
11311,101061.7,21.92,31.4,0.9559
12318,101064.7,21.92,31.3,0.9558
13326,101061.0,21.92,31.4,0.9559
14333,101060.0,21.91,31.4,0.9559
15341,101062.0,21.90,31.5,0.9558
16349,101060.6,21.90,31.5,0.9559
17355,101060.1,21.89,31.5,0.9559
18363,101062.0,21.89,31.3,0.9558
19371,101058.6,21.89,31.2,0.9559
20378,101061.0,21.87,31.4,0.9559
```

**HX711 on J3** (owner, bench-scale pan not fitted), `hx711_raw_counts`, columns `time_ms,counts`:
```
15031,-50068
15126,-50034
15222,-50044
15318,-50065
15413,-50089
15508,-50099
15604,-50075
15699,-50060
15795,-50048
15890,-50054
15986,-50063
16081,-50078
16177,-50094
16272,-50096
16368,-50049
16463,-50094
16559,-50062
16654,-49999
16749,-50009
16845,-50051
16941,-50078
17036,-50058
17131,-50040
17227,-50035
17323,-50098
17418,-50063
```

**Processed** (agent, from the lines above):
- SDP810: mean −0.018 Pa (range −0.016 to −0.021), inside the datasheet's ±0.08 Pa zero accuracy. The breadboard's
  zeros were −0.022, −0.042 and −0.075 Pa. Chip 25.13–25.15 °C; 0 bad reads.
- BME280: 101,058.6–101,064.7 Pa; 21.95 falling to 21.87 °C; 31.2–31.6 %. The SDP810 factor is 0.9558–0.9559, which
  is 96,600 ÷ 101,061 as expected. No reset message.
- HX711: 26 readings, mean −50,061.7 counts, sd 26.1 counts (0.0019 g at EXP-002's 13,727.5 counts/g), range 100
  counts; 95.5 ms per reading (10.5/s, as on 2026-11-23).

**Interpretation** (not results):
- The supply leaves 4.947 − 4.244 = 0.70 V over the excitation; the HX711 needs at least 0.1 V
  ([HX711 notes](../../resources/notes/HX711.md)).
- The reading is ratiometric, so 4.244 V does not change EXP-002's 0.639 mV/V.
- At that sensitivity the cell gives about 2.7 mV at 100 g, so the 0.3–2.3 g drag range is about 8–63 µV (our
  arithmetic).
- The 26-count zero with the pan off, against 40 counts with the pan on (EXP-002), hints that the pan picks up noise.
  2.4 s is not a test.

No dataset was created; like the 2026-11-23 bring-up, these are bench checks, recorded here and in
`docs/experimental_setup.md`.

## 7. Tests, calibration checks and validation

- The shield against D-020's test: an I²C scan finds 0x25 and 0x77 through the board, and the HX711 gives a steady
  zero. **Passed**, though the zero covers 2.4 s only.
- Not performed: a several-minute zero through the shield; the 10 g step; the I²C bus with long cables; any
  calibration.
- `python -m unittest discover -s tests` (at the wrap): 35 tests, OK.
- `python scripts/check_docs.py` (at the wrap, after the edits): 0 failures, 0 warnings.
- The register in PROJECT_STATUS.md was checked against every Status line in DECISIONS.md: all 33 entries match. Only
  D-020 gained a note, and its status is unchanged.

## 8. Errors, failed approaches and troubleshooting

- **Male J2 advice withdrawn.** The agent's first advice, male pins on J2, assumed the BME280's short cable would plug
  straight in. The owner's question about cable length showed it will not: the long cable makes the contact count the
  same either way.
- **KiCad names at the bench.** The agent named the Mega headers P1–P7 from the KiCad file, but nothing prints those
  names on the board. The owner could not use them until the checks were restated in the pinout's names.
- **Order of events.** The owner reported "plugged in" before reporting the bridge checks. Whether USB power was on
  at that moment is not recorded. Nothing failed, and the checks done afterwards found no bridge.
- **The 10 g step was skipped**, so the HX711's sensitivity through the shield was not measured. Only 5 V and the
  digital DAT and CLK lines pass through the shield, so a fault there would show as missing or garbled data. This is
  reasoning, not a test.
- The soldering map's first two drafts had crossing pointer lines and a wrong USB pointer; they were redrawn before the
  owner used the map. After the J2 change, the map was updated to show a female J2.

## 9. Decisions and reasoning

- **Female sockets on J1, J2 and J3** (owner, 2026-12-12). D-020 had left male or female to the soldering, so this
  is a note on [D-020](../../DECISIONS.md), not a new entry.
  - Every cable ends in male pins: the SDP810's spliced jumpers, male-to-male jumpers to the HX711's female header,
    and a long BME280 cable spliced later.
  - No bare 5 V pins stand on the shield.
- **Proposed, not decided:**
  - **How to make the long cables:** TUOFENG 24 AWG spliced onto each part's own cable, twisted pairs, R1/R2 only if
    the bus fails.
  - **Where the BME280 holder goes:** on the fan stand, or nearer the Arduino box.

  Both are in the register's "Not decided yet" table and in TODO P2.

## 10. Open questions and blockers

- Which T18 tips were bought, and is one an M3 heat-set insert tip? Coupon C1 needs one. The owner is to send the
  names or a photo.
- Which Mega header rows were fitted, including P7, and which meter took the readings: not stated.
- Do the long cables (about 1 m for the BME280) keep the I²C bus clean? Untested until they are made.
- Carried over: the Adafruit BME280 Library version; which wire moved when the BME280 reset on 2026-11-23; the SDP810's
  High barb marking; the Mega's own I²C pull-ups; where the CAD stands (nothing exported since 2026-11-27); the S6
  timing; what the honeycomb's spacers push on.
- Offer, not taken up: file Arduino's Mega 2560 Rev3 pinout (CC BY-SA 4.0, so it may go in the public repository) in
  `resources/`, with a notes file.

## 11. Remaining tasks

Owner:
- commit and push this session;
- send the T18 tips' names or a photo;
- the CAD: C2's corner-piece cut with the tongue and groove, then the others;
- coupons C1–C5;
- close the bring-up: the library version and the SDP810's High barb.

Agent, with the owner at the bench: the combined logging sketch (TODO P0).

Later: the long sensor cables (TODO P2), once the Arduino box and the BME280 holder are drawn.

## 12. Recommended first task for the next agent

**The combined logging sketch** (TODO P0, walk-through step 4). The shield now carries all three sensors and works, and
this is the agent's next P0 job.
1. Confirm with the owner the folder name (`firmware/logger/` proposed) and the sample rate.
2. Write one CSV line per sample, with time, HX711 counts, SDP810 dp and status, BME280 p, T and RH, and a flag
   column for BME280 resets and failed reads (D-019, D-021).
3. Have the owner record 10 minutes with `scripts/serial_capture.ps1`.

If the owner arrives with CAD instead, run `/check-cad` on C2's corner-piece cut, as the 2026-11-30 log describes.
Ask about the T18 tips either way.

## 13. Manual Git commands (as given to the owner)

State at the wrap: `UP_TO_DATE` at `97953af`. Nothing is staged or committed.

```bash
cd "C:/Users/nuhbm/OneDrive/Desktop/nuhs projects/2 - Wind Tunnel"
python scripts/sync_status.py --fetch
# Expect UP_TO_DATE. If BEHIND: run  git pull --ff-only  first.
git status
git diff
git add PROJECT_STATUS.md TODO.md DECISIONS.md
git add docs/experimental_setup.md docs/shopping_list.md firmware/README.md
git add docs/sessions/SESSION_LOG.md docs/sessions/2026-11-30-corner-seam-gluing.md docs/sessions/2026-12-12-shield-assembly-and-test.md
git status
git diff --cached --stat
git commit -m "Record the sensor shield's assembly and bench tests" -m "The JLCPCB boards arrived and the owner soldered one: male pins to the Mega, female sockets on J1-J3 (kept after a long BME280 cable turned out to be needed), C1 and C2, R1 and R2 empty. Continuity found no bridge, the shield's 5 V reads 4.947 V, and the SDP810, BME280 and HX711 each read through it as on the breadboard; the HX711's excitation is 4.244 V. Also recorded: the owner's new meter, cutters and T18 tips, and the 97953af backfill."
git push origin HEAD
```

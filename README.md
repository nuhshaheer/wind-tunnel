# Wind Tunnel

> **Status (2026-12-31): pre-build, sized; CAD in progress.** The tunnel is not built, but it is fully sized (build step
> 1, 2026-11-26): every printed part has a dimension sheet, with points files for Fusion 360, in
> [cad/sizing/](cad/sizing/README.md), and the [drawing package](docs/drawings/README.md) is at revision F. The
> parts ordered on 2026-11-09/10 and the fan (2026-12-15; not run yet) have arrived. The sensor shield, a PCB I designed in KiCad
> ([PCB/arduino_shield/](PCB/arduino_shield/)), is **built and working (2026-12-12)**: every sensor reads through it with
> its bring-up sketch in [firmware/](firmware/README.md). The circuit is explained in
> [docs/electronics_walkthrough.md](docs/electronics_walkthrough.md). Data so far: the calibration weights' true masses
> (EXP-001, 2026-11-19) and the load cell on a printed bench scale (EXP-002, 2026-11-26: 13,727.5 counts/g, straight
> within 0.025 g; its zero is the limit; Preliminary). Drawn and checked in CAD (`cad/main cad files/`, measured with
> `scripts/check_mesh.py`): the settling chamber (cut into its corner pieces), honeycomb, contraction, diffuser, fan
> inlet ring, the first screen frame and five small test pieces. The first four test pieces are printed and set the hole
> sizes (2026-12-31); no tunnel part is printed yet. Next: the seam test (Test 5), the first two real corner pieces, the
> other corner cuts, screen frames and test section, and a combined logging sketch.
> The authoritative current state is [PROJECT_STATUS.md](PROJECT_STATUS.md); the next tasks are in [TODO.md](TODO.md).
> The complete parts list is [docs/buy_list.md](docs/buy_list.md), and the order tracker is
> [docs/shopping_list.md](docs/shopping_list.md).

## Goal
Measure drag, and prove the tunnel reads true.

## What this project is about
A small wind tunnel with my own instrumentation: flow conditioning, a pitot tube for airspeed, and a load cell for drag force, read through an interface board I design with parts from my ECE kit. Before trusting any other result, I validate the tunnel by measuring something with a known answer: the drag coefficient of a sphere (about 0.42–0.445 at this tunnel's Reynolds number, ±10 %; the original plan said ~0.47). It's the same move as the 100 MΩ resistor on the STM.

## Why it matters
Of the three projects, this is the only one that shows me as a mechanical engineer doing fluids, which is the work aerospace companies hire MEs into.

## Hardware (as of 2026-12-31)

The tunnel: an open-circuit blower with the fan at the front, a 100 mm × 100 mm test section, 3D-printed in bolted
segments, with a 13 m/s target top speed ([DECISIONS.md](DECISIONS.md) D-005, D-007, D-008, D-010, D-013).
Sized on 2026-11-26 (D-022 to D-030): a 175 mm three-screen diffuser, a 275 mm settling chamber with a printed
honeycomb, a 250 mm 5th-order contraction (ratio 6.25) and a 310 mm test section, about 1.40 m in all with the fan;
the 250 mm sections print as four corner pieces glued together.
The model sits on a brass sting that rises through a replaceable floor insert, with the sting shield attached to the
insert; the top window lifts off on magnets, and the sting clamps into a printed mount on the load cell (D-014 to
D-016). Reasons, prices and alternatives for every part: [docs/buy_list.md](docs/buy_list.md).

### On hand
- Bambu Lab P1S 3D printer, PLA, PETG-CF and a hardened-steel nozzle
- Elegoo Mega 2560 (working: Blink upload verified 2026-11-02)
- ECE2010 lab kit (op-amps, regulators, breadboard, jumpers)
- Soldering station, bench power supply, calipers, hand drill, spirit level, 43 magnets (8 × 2 mm), access to a school
  lab balance, and an AstroAI multimeter
- The fan: an AC Infinity CLOUDLINE S6 (D-025), arrived 2026-12-15, not run yet
- The sensor shield, assembled and tested (2026-12-12)

### Arrived 2026-11-17 (ordered 2026-11-09/10; most checks still to do)
- Airspeed: a Sensirion SDP810-125Pa differential pressure sensor, with a home-made brass pitot probe and wall
  pressure taps
- Drag: two TAL221 100 g load cells and a SparkFun HX711
- Air density: a Waveshare BME280 (pressure, temperature, humidity)
- Flow conditioning: aluminium window screen (the honeycomb is printed)
- Validation models: 3/4 in and 1 in Delrin balls, each on its own brass sting
- Build parts: black PLA, 1/8 in cast acrylic windows, heat-set inserts, screws, tubing and fittings, neoprene, tools
  and a calibration weight set

### Still to buy
- Small items not already at home, and perhaps 1–2 kg more black PLA ([docs/buy_list.md](docs/buy_list.md))

### Changed from the original plan
- No servo for the airfoil pitch: preset angles instead (2026-11-01)
- No ducting: the fan's collar slides into a printed inlet
- No bought pitot tube: made in-house from brass tube
- No on-tunnel display or knob: all output goes to the laptop (D-012)
- No op-amp signal conditioning: the sensors are digital, so the circuit is an interface board (connectors, two
  capacitors, optional pull-ups) on the laptop's USB power, breadboard first, then a PCB shield on the Mega
  (D-018, Accepted 2026-11-26; shield built 2026-12-12)

## Build order
1. Size the contraction and test section: done for the whole tunnel (2026-11-26); the CAD is in progress ← **now**
2. Flow conditioning (honeycomb + screens)
3. Map flow uniformity across the test section with the pitot tube
4. Load cell and its conditioning circuit
5. Calibrate against known weights
6. Validation run (sphere Cd)
7. Airfoil tests at preset angles

## Result / deliverable
The measured Cd of a sphere compared against the published value at the same Reynolds number: Brown and Lawler (2003)
Eq. (19), about 0.42–0.445 for the planned runs, ±10 %, plus a check that Cd rises with Re as predicted
([DECISIONS.md](DECISIONS.md) D-009). The original plan compared against ~0.47.

---

## Repository structure

```text
CLAUDE.md                 Instructions for AI agents (rules, reading order, conventions)
PROJECT_STATUS.md         Authoritative snapshot of the current state
PROJECT_BACKGROUND.md     Goals, physics and equations, uncertainty sources, references
DECISIONS.md              Chronological technical decisions
TODO.md                   Prioritized tasks with verification criteria
docs/
  experimental_setup.md   The physical setup as built (Unknown until decided)
  buy_list.md             Everything to buy, what each part does, prices, and what is on hand
  shopping_list.md        The owner's order tracker: item, qty, price, link, status (To buy → Ordered → Got it)
  data_catalog.md         Every dataset/experiment and how it was processed
  electronics_walkthrough.md  The sensor circuit explained step by step for a beginner, with bring-up steps
  forms/                  Fill-in forms for lab and bench work (calibration-mass weighing sheet)
  images/                 Pictures used by the docs (drawing snapshots, bench photos)
  sessions/               One log per work session + SESSION_LOG.md index
  sketches/               The owner's hand sketches of the tunnel (intent, not as built)
  drawings/               Preliminary drawing package (HTML: 10 mechanical + 2 electrical sheets) and its generator
data/README.md            Data layout and rules (raw vs processed, naming, units, large files)
firmware/                 Arduino sketches for the Mega 2560 (one folder per sketch); index in firmware/README.md
PCB/arduino_shield/       The owner's KiCad 10 project for the sensor shield (D-020); gerbers/ holds the manufacturing files
cad/                      CAD: sizing/ holds the dimension sheets, "main cad files/" the owner's Fusion exports (3MF);
                          "print plates/" Bambu Studio projects ready to slice, made from those exports;
                          third-party/ holds downloaded designs with their licence (a TAL221 bench scale)
resources/                Reference papers (PDFs) with reading notes; index and naming rules in resources/README.md
scripts/                  Helper scripts used by /catchup and /wrap, and serial_capture.ps1 (records the Mega's output to CSV)
data/raw/, data/processed/  Datasets (raw files never edited; processed files regenerated by scripts); see data/README.md
analysis/                 Analysis scripts (raw data -> data/processed/ and results/)
results/                  Result summaries cited by the docs
tests/                    Tests for the helper scripts
.claude/                  Agent commands (skills/) and the no-push permission rule (settings.json)
```

## Documentation

Start with [PROJECT_STATUS.md](PROJECT_STATUS.md) and [TODO.md](TODO.md). Then
[PROJECT_BACKGROUND.md](PROJECT_BACKGROUND.md), [DECISIONS.md](DECISIONS.md),
[docs/experimental_setup.md](docs/experimental_setup.md), [docs/data_catalog.md](docs/data_catalog.md) and the
[session log index](docs/sessions/SESSION_LOG.md).

## Data and analysis workflow

- Raw sensor logs go in `data/raw/YYYY-MM-DD_EXP-NNN_description/` and are never edited.
- Scripts in `analysis/` turn raw data into `data/processed/` and `results/`; every result is reproducible from raw data + script.
- Every dataset gets an entry in [docs/data_catalog.md](docs/data_catalog.md).
- Videos stay out of Git (external storage, referenced from the catalog); Git LFS is not enabled yet ([DECISIONS.md](DECISIONS.md) D-004).

To record data from the Mega (Arduino IDE closed; stop with Ctrl+C), and to rerun the one analysis so far:

```bash
powershell -NoProfile -ExecutionPolicy Bypass -File scripts\serial_capture.ps1 -Port COM3 -OutFile data\raw\<folder>\run01.csv
python analysis/exp002_bench_scale.py      # EXP-002: load cell on the bench scale -> data/processed/, results/
```

## Requirements and checks

The helper scripts need only Python 3 (standard library; Python 3.9 or newer expected) and Git. The tests pass on
Python 3.11 on Windows 11 (last run 2026-12-31); earlier sessions used 3.13. `scripts/serial_capture.ps1` needs only
Windows PowerShell 5.1 ([DECISIONS.md](DECISIONS.md) D-021).

```bash
python -m unittest discover -s tests -v   # tests for the helper scripts
python scripts/check_docs.py              # documentation consistency, file-size and secret checks
python scripts/sync_status.py --fetch     # where the local branch stands relative to GitHub
```

## Working with AI agents: `/catchup` and `/wrap`

These are Claude Code project skills in `.claude/skills/`. Type them in a Claude Code session opened in this folder.
They are plain Markdown, so other agents can follow them by reading the files.

- **`/catchup`** (start of a session): fetches from GitHub and fast-forwards only when that cannot touch local work;
  reads the docs in order; checks them against the actual files; reports the state, discrepancies and the first task.
  Add a request after it, e.g. `/catchup size the test section`.
- **`/wrap`** (end of a session): audits the whole project, updates every document that needs it, writes or updates
  the session log, runs the tests and checks, and prints the exact Git commands for you to run.
  `/wrap commit` also lets the agent make one local commit. **Agents never push.** `.claude/settings.json` denies
  `git push` for agents, and `CLAUDE.md` forbids it.

## Pushing to GitHub (manual)

GitHub repository: https://github.com/nuhshaheer/wind-tunnel (public since 2026-11-26, D-031; the account was `nuhshaheer-2007` until
2026-11-02, and the old URL redirects). Remote `origin`, branch `main`.
Run in PowerShell or Git Bash (the VS Code terminal is fine):

```bash
cd "C:/Users/nuhbm/OneDrive/Desktop/nuhs projects/2 - Wind Tunnel"
git status                       # what changed
git diff                         # review changes to tracked files
git add <files listed by /wrap>  # stage specific files, never blindly everything
git diff --cached                # review exactly what will be committed
git commit -m "Summary" -m "Why"
git push                         # first time: git push -u origin main
```

If GitHub has commits you don't have, run `git pull --rebase origin main` before pushing. `/wrap` tells you when that
applies and what to do about conflicts.

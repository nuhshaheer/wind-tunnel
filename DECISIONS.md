# Decisions

Chronological record of significant technical decisions. **Never delete an entry.** When a decision changes, add a
new entry and set the old one's status to `Superseded by D-NNN`.

Status values: **Accepted** (decided by the owner), **Tentative** (proposed or defaulted, owner has not confirmed),
**Superseded**, **Rejected**. **The first words of each Status line give the current status.** When it changes, put the
new status first on that line and add a dated note below it, keeping the old wording. Everything at a glance:
[PROJECT_STATUS.md, "Decisions: what is decided and what is not"](PROJECT_STATUS.md#decisions-what-is-decided-and-what-is-not).

Template:

```text
## D-NNN: <short title>
- Date:
- Question:
- Decision:
- Rationale:
- Alternatives considered:
- Evidence / source:
- Status:
```

---

## D-001: Validate the tunnel with a sphere before trusting other results

- Date: 2026-10-25 (original README)
- Question: How do we know the tunnel and its instruments read true?
- Decision: Measure the drag coefficient of a sphere and compare it with the published value (about 0.47) before any
  other testing. This comparison is the project's headline deliverable.
- Rationale: A known-answer check of the whole chain (airspeed, force, data reduction). The owner's analogy: the 100 MΩ
  reference resistor used to check the STM.
- Alternatives considered: not recorded.
- Evidence / source: original README.
- Status: Accepted. Open detail: the reference Cd must be matched to the test Reynolds number
  ([PROJECT_BACKGROUND.md](PROJECT_BACKGROUND.md#why-reynolds-number-matters-for-the-validation-standard)).
  **2026-11-02: the comparison value "about 0.47" is superseded by D-009** (Brown and Lawler Eq. (19) at each run's
  Re, with a ±10 % band and a trend check). Validating with a sphere still stands.

## D-002: Pitot tube + differential pressure sensor for airspeed; load cell + HX711 for drag

- Date: 2026-10-25 (original README)
- Question: How are airspeed and drag measured?
- Decision: Airspeed from a pitot tube read by a differential pressure sensor; drag from a load cell read by an HX711,
  with signal conditioning from the owner's ECE kit (LM741/LM348, LM317).
- Rationale: Low-cost, buildable instrumentation the owner controls end to end.
- Alternatives considered: not recorded.
- Evidence / source: original README hardware list.
- Status: Accepted as the approach; **the parts were chosen on 2026-11-08** (note below). Earlier: specific parts (sensor ranges, load-cell capacity, microcontroller) are **not
  chosen**; see open questions in [PROJECT_STATUS.md](PROJECT_STATUS.md). Note 2026-11-09: the specific parts were
  chosen by the owner on 2026-11-08 in [docs/buy_list.md](docs/buy_list.md) (one SDP810-125Pa, TAL221 100 g load
  cells, a SparkFun HX711; the Elegoo Mega 2560 as the candidate board). The ECE kit's role is open question 2 (proposed:
  the interface board, not the measurement chain). The approach itself is unchanged.

## D-003: GitHub repository, documentation system and agent workflow

- Date: 2026-10-29
- Question: How is project knowledge kept across many AI-agent sessions?
- Decision: Private GitHub repo `nuhshaheer-2007/wind-tunnel`. Root docs (`PROJECT_STATUS.md`, `TODO.md`,
  `DECISIONS.md`, `PROJECT_BACKGROUND.md`), `docs/` for setup, data catalog and per-session logs. Claude Code project
  skills `/catchup` and `/wrap` in `.claude/skills/`, with two standard-library helper scripts in `scripts/` and tests in
  `tests/`. **Agents never push.** This is enforced by deny rules in `.claude/settings.json` and stated in `CLAUDE.md`.
- Rationale: Requested by the owner. Skills are plain Markdown, so any agent can follow them by reading the files.
  The helper scripts make the git-safety and consistency checks repeatable instead of relying on each agent's judgement.
- Alternatives considered: `.claude/commands/` (older mechanism; skills supersede it); instructions only, without a deny rule (weaker).
- Evidence / source: [2026-10-29 session log](docs/sessions/2026-10-29-github-setup-and-agent-handoff.md).
- Status: Accepted (requested by the owner); **the private visibility is superseded by D-031 (public, 2026-11-26)**. Earlier: repo visibility **private** is Tentative: it matches the owner's
  `slam-robot` repo, and can be made public later (`gh repo edit --visibility public`). 2026-11-02: the owner renamed
  the GitHub account to `nuhshaheer`, so the repo is now `nuhshaheer/wind-tunnel`. The old URL redirects; this is not a
  change of decision.
  - Note (2026-11-26): **the owner made the repository public** to showcase the project ("just to showcase the project so recruiters can see what im working on"). The private visibility is superseded by D-031; the rest of this decision stands.

## D-004: Data management: raw data immutable; videos external; no Git LFS yet

- Date: 2026-10-29
- Question: Where do raw data, processed data and large binary files live?
- Decision: `data/raw/` is never edited and is stored byte-for-byte (no line-ending conversion); `data/processed/` is
  regenerated by scripts in `analysis/`; CSV logs are committed directly; videos are kept out of Git and referenced from the
  data catalog; photos are compressed before committing; Git LFS is **not** enabled until a real need appears
  (e.g. CAD files over ~25 MB). Details: [data/README.md](data/README.md).
- Rationale: The expected sensor logs are small text files. LFS adds a dependency for every clone and counts against
  GitHub storage and bandwidth quotas, which is not justified before any large file exists. Video is the only
  foreseeable file type that would exceed GitHub's 100 MB limit.
- Alternatives considered: enable LFS now for images and CAD (deferred); commit everything (rejected: size limits);
  keep all data outside Git (rejected: breaks reproducibility of the analysis).
- Evidence / source: no data or binary files exist yet (inspected 2026-10-29).
- Status: **Accepted (owner, 2026-11-26)** (see the note below; the wording that follows is the earlier status, kept for the record): Tentative. A default chosen by the setup agent. Owner to confirm; revisit when the first CAD files or videos exist.
  - Note (2026-11-26): **Accepted by the owner** ("d21 and d4 look good", build-step-1 session), after a plain-language explanation: raw data never edited, results recomputed by scripts, videos kept out of Git and linked, photos compressed, no Git LFS until something needs it.

## D-005: Print the tunnel in segments on the Bambu Lab P1S

- Date: 2026-10-30
- Question: How are tunnel parts larger than the P1S build volume (256 × 256 × 256 mm, manufacturer spec) made?
- Decision: The tunnel will be "decently big" (owner's words; test-section size not yet chosen). Parts that do not
  fit the build volume, starting with the contraction, are printed in segments. Segments get alignment holes (for
  pins or dowels) and are joined, probably with glue.
- Rationale: A one-piece printed contraction would cap the test section at about 100 mm, which gives a sphere drag of
  about 1 gf at 10 m/s ([PROJECT_BACKGROUND.md](PROJECT_BACKGROUND.md#printable-contraction-sizes)). A larger tunnel
  gives larger forces, which are easier to measure.
- Alternatives considered: a one-piece print with a ~100 mm test section (rejected: forces too small).
- Design considerations [Proposed, not decided]: keep internal steps at joints as small as possible, and keep joints
  away from the contraction exit, where the flow is fastest and the boundary layer thinnest. The contraction-design
  method in [Bell1988](resources/notes/Bell1988.md) assumes smooth walls with a laminar boundary layer from the inlet.
  Seal seams against leaks. Unknown: filament, wall thickness, segment layout, adhesive.
- Evidence / source: owner statement, 2026-10-30 session.
- Status: Accepted (segmented printing with alignment holes). Joining method (glue): Tentative, then **superseded by
  D-013** (bolted flanges, owner, 2026-11-09). Tunnel size: the
  "decently big" intent is superseded by D-008 (100 mm test section, 2026-11-01). Segmented printing still applies,
  because the 250 mm settling chamber and contraction inlet leave no room for walls and flanges on the 256 mm bed.

## D-006: Keep reference PDFs over 25 MB in `resources/`, ignored by Git

- Date: 2026-10-31
- Question: Where do reference documents over the 25 MB limit (D-004) live? Two arrived this session: Barlow1999
  (57 MiB, a commercial textbook) and Ewald1998 (the full AGARD-AG-336 volume, 26.1 MiB).
- Decision: Keep them in `resources/` under the normal naming rule, add each one by name to `.gitignore`, and list
  them in the resources index as "local only" in backticks, not as links. A smaller extract that is needed often (here
  AGARD chapter 6, Cooper1998, 3.5 MB) can be committed as its own file.
- Rationale: They stay next to the other references and their notes, and OneDrive already copies them between the
  owner's machines. A named `.gitignore` entry stops them being committed by accident; listing them in backticks keeps
  `check_docs.py`'s link check passing on a fresh clone. Barlow1999 is also a commercial book that should not be
  redistributed.
- Alternatives considered: external storage with a link (D-004's wording; adds a second place to look); committing
  them (exceeds the D-004 limit); Git LFS (not enabled, D-004).
- Evidence / source: [2026-10-31 session log](docs/sessions/2026-10-31-reference-library-and-electronics.md).
- Status: **Accepted (owner, 2026-11-26)** (see the note below; the wording that follows is the earlier status, kept for the record): Tentative. Chosen by the agent following D-004; the owner has not confirmed it. Consequence: a fresh clone
  from GitHub on a machine without OneDrive lacks these two files.
  - Note (2026-11-26): **Accepted by the owner** (build-step-1 session: "everything other decision looks good").

## D-007: Open-circuit blower tunnel, fan at the front

- Date: 2026-11-01
- Question: Blower (fan at the front, pushing) or suction (fan at the back, pulling)? And is there an exit diffuser?
- Decision: An open-circuit **blower**: "The fan will go at the front. That will be better" (owner). Proposed layout
  (agent): fan → flexible coupling → short wide-angle diffuser with screens → settling chamber (honeycomb + screens) →
  contraction → closed test section → **open exit, no exit diffuser**.
- Rationale:
  - The test section sits near room pressure, so print seams and the sting slot barely leak (the agent's lean since
    2026-10-31).
  - The honeycomb and screens remove the fan's swirl before the test section.
  - The open exit is the agent's proposal. An exit diffuser by Mehta1979's rule (5°, area ratio 2.5) would add about
    7.5 × the test-section height, about 0.75 m at 100 mm, against the owner's target of a tunnel about 1 m long. It
    would roughly halve the fan pressure and power
    ([PROJECT_BACKGROUND.md](PROJECT_BACKGROUND.md#fan-requirement-estimates)).
- Alternatives considered: suction, the shape of the owner's first sketch
  ([docs/sketches/](docs/sketches/README.md)). The fan's turbulence leaves out of the back, and the sketch's sealed
  electronics box under the floor would stop air leaking in through the sting slot. It needs calm room air at the
  inlet and a square-to-round transition before the fan. An exit diffuser is the other alternative: less fan power,
  more length.
- Consequences: the tunnel will not draw mist in by itself, so optional visualization injects mist after the last
  screen ([TODO.md](TODO.md) P2). The settling chamber runs above room pressure, so any removable panel there needs
  latches or strong magnets.
- Evidence / source: [2026-11-01 session log](docs/sessions/2026-11-01-parts-review-and-kit-inventory.md).
- Status: Accepted (blower, fan at the front; owner). **Open exit: Accepted (owner, 2026-11-26; note below).** Earlier:
  open exit Tentative (agent's proposal, not objected to, not confirmed).
  - Note (2026-11-26): **the open exit (no exit diffuser) is Accepted by the owner** (build-step-1 session).

## D-008: 100 mm × 100 mm test section

- Date: 2026-11-01
- Question: What test-section cross-section? It sets the tunnel length, the sphere size, the drag force and the fan.
- Decision: A square 100 mm × 100 mm test section ("lets keep it at 100mm", owner). The owner first targeted about
  1 m in total including the fan, then allowed more ("we can also go more than 1m if needed").
- Rationale (the comparison shown to the owner; estimates, not measurements,
  [PROJECT_BACKGROUND.md](PROJECT_BACKGROUND.md#tunnel-length-budget)):
  - about 1.15–1.3 m long including a 6-inch fan, close to the owner's 1 m target;
  - one 6-inch inline fan should reach about 13 m/s;
  - the smallest fan, print and parts cost of the sizes compared.
- Alternatives considered:
  - 80 mm, which fits 1 m including the fan but has smaller forces;
  - 150 mm (about 1.6–1.9 m, about twice the force, an 8–10 inch fan);
  - 200 mm (about 2–2.5 m, about four times the force, a 10–12 inch fan, a 500 mm settling chamber in many printed
    pieces). The owner raised 200 mm, then chose 100 mm.
- Consequences:
  - The sphere is about 20 mm at 3 % blockage (25 mm at 5 %). Its drag is about 0.9 gf at 10 m/s and 2.0 gf at
    15 m/s (estimate), so the load cell, its zero drift and the sting drag are the hardest part of the project.
    D-005 had rejected a ~100 mm section for this reason; the owner chose it after seeing the force comparison.
  - Re for a 20 mm sphere is about 1.3×10⁴ at 10 m/s, inside the subcritical C_D plateau.
  - Proposed, not decided: contraction ratio 6.25 (250 mm settling chamber), test section 270–290 mm long.
- Evidence / source: [2026-11-01 session log](docs/sessions/2026-11-01-parts-review-and-kit-inventory.md).
- Status: Accepted (100 mm × 100 mm cross-section; owner). **Contraction ratio and section lengths: decided by D-022
  (ratio 6.25) and D-024 (test section 310 mm), 2026-11-26.** Earlier: contraction ratio and section lengths: Tentative.

## D-009: Sphere validation reference: Brown and Lawler Eq. (19) at each run's Re, ±10 % band, plus a trend check

- Date: 2026-11-02
- Question: What is the measured sphere C_D compared with? D-001 said "about 0.47", but the planned test Re is about
  1.3–2.5×10⁴ (20–25 mm spheres at 10–15 m/s), and published C_D changes with Re in that range.
- Decision:
  - Compare each run's corrected C_D (blockage and sting drag removed) with Brown and Lawler (2003) Eq. (19), evaluated
    at that run's Re: C_D = (24/Re)(1 + 0.150 Re^0.681) + 0.407/(1 + 8,710/Re).
  - The reference band is about **±10 %**.
  - Runs at several speeds must also show C_D rising with Re as Eq. (19) predicts: about 12 % from Re = 6.6×10³ to
    2.5×10⁴.
  - The band may be tightened later if the original data tables near Re = 10⁴ are obtained.
- Rationale:
  - Eq. (19) is fitted to 480 curated, wall-corrected sphere-drag points. The selection independently excluded
    Roos1971's vibration-affected points above Re = 5,500. It is an explicit formula the analysis script can evaluate
    for every run.
  - Eq. (19) gives 0.42–0.445 for the planned runs. Its own Fig. 3 data sit about 7 % above it at this Re, with about
    ±8 % scatter (our pixel measurement, axes checked against the Stokes region). The paper's "81 % within ±5 %" is an
    average over all Re, so ±10 % is the honest band here.
  - A single number cannot serve, because C_D rises about 12 % across the test range. The trend check gives evidence
    that does not depend on the absolute band.
- Alternatives considered:
  - A single value of 0.47 (Hoerner, used by Weakly2024). It ignores the Re dependence; it falls inside the band, but
    only at the top of it.
  - Morrison2013 Eq. (1): 7–11 % below Eq. (19) and the data at this Re.
  - Eq. (19) with ±5 % and Clift et al. (1978) as a cross-check, the agent's first proposal. Rejected: ±5 % is too
    tight at this Re, and Clift was fitted to almost the same data, so it is not independent.
  - Roos1971 Table 1: its points at this Re read high, per its authors.
- Evidence / source: [Brown2003 notes](resources/notes/Brown2003.md), [Morrison2013 notes](resources/notes/Morrison2013.md),
  [Roos1971 notes](resources/notes/Roos1971.md); this session's log (2026-11-02).
- Status: Accepted (owner, 2026-11-02, choosing the ±10 % + trend version over the ±5 % + Clift version).

## D-010: Design top speed 13 m/s; validation runs from about 6.5 m/s

- Date: 2026-11-08
- Question: What top airspeed is the 100 mm tunnel designed for? It sets the fan, the pressure-sensor range and the
  force available (open question 3).
- Decision: A design top speed of **13 m/s** in the test section, with sphere validation runs from about 6.5 m/s
  upward. Owner: "the 13m/s top speed is a big priority" (2026-11-08), and the fan was chosen on that basis (D-011).
- Rationale (the agent's 2026-11-05 trade-off; estimates,
  [PROJECT_BACKGROUND.md](PROJECT_BACKGROUND.md#top-speed-trade-off-proposed)):
  - D-009's trend check gains little above it: Eq. (19) rises 8.7 % from the 20 mm sphere at 6.5 m/s to the 25 mm
    sphere at 13 m/s, and 9.8 % at 15 m/s;
  - one 6-inch fan listing about 500 Pa should just reach it;
  - q = 101 Pa fits a ±125 Pa pressure sensor (full scale at 14.4 m/s);
  - below about 6.5 m/s the 20 mm sphere's drag is only 0.2–0.3 gf, so fixed zero errors dominate.
- Alternatives considered: 11–12 m/s (smaller fan, about 30 % less force); 15 m/s (about 35 % more force, 1.5× the
  fan power, an 8-inch fan or two fans, a ±249 Pa or ±500 Pa sensor); 20 m/s.
- Consequences: pressure-sensor range ±125 Pa (SDP810-125Pa proposed). The real top speed is measured with the pitot
  once the tunnel runs. If the fan reaches only about 12 m/s, the validation still works with less force.
- Evidence / source: [2026-11-07 session log](docs/sessions/2026-11-07-top-speed-and-fan-search.md); owner's
  statement in the 2026-11-08 session.
- Status: Accepted (owner, 2026-11-08). Note 2026-11-09: the owner asked whether 13 m/s is a must-have. The agent's
  answer: no. The validation works at 11–12 m/s, with less force (71 % at 11 m/s) and a smaller C_D rise for the
  trend check (7.8 % against 9.2 %). If the VEVOR fan is chosen (D-011, reopened), the top speed becomes whatever it
  reaches, about 11 m/s by estimate.

## D-011: Fan: AC Infinity CLOUDLINE S6 (model AI-CLS6)

- Date: 2026-11-08
- Question: Which fan drives the tunnel (PROJECT_STATUS §3)?
- Decision: The **AC Infinity CLOUDLINE S6, model AI-CLS6**, with the 10-speed controller it comes with, on its own
  stand. Its collar, wrapped in one layer of neoprene so it never touches the print, slides snugly into a printed
  diffuser inlet made as small as that allows, and duct tape seals the joint (owner's design, 2026-11-08). Owner: "no
  other fan gives us the exact
  maximum static pressure rating other than the cloudline s6 … going with the S6 is our best bet" (2026-11-08).
  Not bought yet; see [docs/buy_list.md](docs/buy_list.md).
- Rationale:
  - The maker's page (read 2026-11-08): 425 CFM, 503 Pa static pressure (2.02 inH₂O), a PWM-controlled EC motor,
    10 speed levels, dual ball bearings, 100–240 V AC, 70 W maximum, 32.0 cm long, $99.00. Retailers list the same
    fan as the "CLOUDLINE PRO S6" at 402 CFM.
  - It is the only candidate whose published figures can be checked against 13 m/s. Straight-line fan-curve estimate:
    13.5–14.1 m/s at 425 CFM, 13.1–13.7 m/s at 402 CFM. If the real curve gives only 80–90 % of the straight-line
    flow, 12.0–13.3 m/s. AC Infinity publishes no fan curve.
- Alternatives considered: VIVOSUN AeroZesh S6 (no static pressure published); the VEVOR, Skyshalo and HFS 6-inch AC
  fans (no pressure listed, or about 300 Pa, which gives about 11–12 m/s); two Delta PFR1212UHE-SP00 server fans (very
  loud, about 12 m/s, 5.4 A at 12 V).
- Consequences:
  - The diffuser's inlet collar is printed to the fan's outlet collar, measured once the fan arrives (the maker gives
    the duct size as 6" but not the collar diameter).
  - Speed is set in 10 steps with the supplied controller. Hobbyists report driving AC Infinity fans with a 10 V PWM
    signal on the UIS port, which could let the Arduino menu set the speed without touching mains (open question 11).
    No source found confirms the pinout; not relied on.
- Evidence / source: [AC Infinity product page](https://acinfinity.com/hydroponics-growers/ventilation/inline-fan-systems/cloudline-pro-s6-quiet-inline-duct-fan-system-with-speed-controller-6-inch/)
  (read 2026-11-08); estimate script in this session's log.
- Status: **Superseded by D-025 (2026-11-26): the S6.** Earlier: **Tentative since 2026-11-09.** Accepted by the owner on 2026-11-08; reopened the next day, when the owner
  found the VEVOR VV-GDFJ-AC6 (400 CFM, 300 Pa listed, AC motor with a speed controller) at $53.90. The owner will
  choose between the two on budget: "put either or, i havent ordered anything yet" (2026-11-09).
  - Estimates (straight-line fan curves, five window screens): the VEVOR reaches about 11.3 m/s (10.8 at 90 % of its
    curve), the S6 about 13.0–13.4 m/s (12.3–12.7).
  - The VEVOR gives about 73 % of the S6's force at top speed. Its figures are the seller's.
  - Both validate. The fan-to-tunnel joint, the stand and the pressure sensor suit either.
  - **Superseded by D-025 (2026-11-26): the owner chose the S6.**
  - Record the final choice as a new decision that supersedes this one. Purchase: To buy.

## D-012: No on-tunnel display or knob; all output on the laptop

- Date: 2026-11-08
- Question: Does the tunnel need its own display and knob menu (planned by the owner on 2026-11-01, "like the menu for
  an Ender 3 with a knob")?
- Decision: No. Owner: "i think we dont need a display and knob. this isnt a device, so any output we need lets just
  run on the computer" (2026-11-08). The Arduino streams readings over USB to the laptop, which logs them (as already
  planned) and shows them live.
- Rationale: the tunnel is a lab rig used with the laptop beside it, not a stand-alone device. Dropping the display
  removes a part to buy, its wiring, and a firmware task.
- Alternatives considered: a 128×64 "Full Graphic Smart Controller" with knob, buzzer and SD slot (about $15–24), or a
  20×4 I²C LCD plus a KY-040 encoder (about $12–15); both from the 2026-11-08 buy-list review.
- Consequences:
  - Supersedes the 2026-11-01 plan for an on-tunnel display and knob menu (PROJECT_STATUS §1 objectives, TODO P2
    "Firmware with an on-tunnel display and knob menu", experimental_setup "Display and controls").
  - Live view: the Arduino IDE's Serial Plotter to start with; a laptop script later if needed.
  - The interface board needs no display or encoder headers.
  - Setting the fan speed from a menu (open question 11) is no longer a goal. The fan keeps its own controller.
- Evidence / source: owner's statement in the 2026-11-08 session; [docs/buy_list.md](docs/buy_list.md) §8.
- Status: Accepted (owner, 2026-11-08).

## D-013: Section joints: bolted flanges, M3 screws into brass heat-set inserts, screens clamped between

- Date: 2026-11-09
- Question: How do the printed sections join? D-005 left the joining method as "probably glue" (Tentative); the buy
  list proposed bolted flanges on 2026-11-09.
- Decision: Every section joint is a bolted flange. An M3 screw passes through one section's flange into an M3 brass
  heat-set insert in the next section's flange. Where a screen sits at a joint, it is clamped between the two flanges
  and the screws pass through it; joints without a screen are bolted the same way. Owner's sketch: "Each section, with
  a screen or not, will be connected like this" (2026-11-09). Asked the same day, the owner kept the buy list's foam
  tape between the faces and the printed two-part screen frames (the sketch shows neither).
- Rationale: the joints come apart, so screens can come out for cleaning (Mehta1977 clamps screen frames with
  drawbolts). Heat-set inserts survive repeated assembly where printed threads would wear. Foam tape seals printed
  faces that are never perfectly flat; a frame keeps the mesh taut and comes out in one piece.
- Alternatives considered: glue (D-005); M4 bolts (buy list §2); flanges touching directly with the bare mesh clamped
  between them (as sketched).
- Consequences: screw length (the owner's "M3 length TBD"), flange width and thickness, bolt count and pitch, insert
  length and pin size are set at sizing. Alignment pins (D-005) keep the inside faces flush; joints stay away from the
  contraction exit (D-005 notes).
- Evidence / source: the owner's sketch,
  [docs/sketches/2026-11-09_flange-load-cell-test-chamber-notes-1.pdf](docs/sketches/README.md), and answers in the
  [2026-11-09 drawing-package session](docs/sessions/2026-11-09-drawing-package.md); [buy list](docs/buy_list.md) §2;
  drawing sheet 10 in [docs/drawings/](docs/drawings/README.md).
- Status: Accepted (owner, 2026-11-09). Supersedes D-005's joining method. Sizes Proposed or TBD.
- **Note, 2026-11-27:** one exception. The contraction's joint at x = 82 mm is glued, not bolted, because screws cannot
  be put in behind its sloping wall (D-032). Every other joint stays bolted.
- **Note, 2026-12-31: the insert hole is Ø4.1 × 6 deep (owner, from Test 1).** At 3.8, 3.9 and 4.0 the insert pushed up
  too much plastic; only 4.1 ended flush (PLA, 0.2 layers, 4 walls, 15 % infill). Every insert hole drawn so far was
  changed from 4.0 the same day. Not reported: whether the insert holds a firmly tightened screw. The bolt holes stay
  Ø3.4 (Proposed, agent; Test 2 showed 3.3 also passes a screw). Also settled that day: magnet pockets Ø8.2 (D-014) and
  the wall taps' sockets Ø3.4 (D-023). [Results](cad/sizing/coupons.md#results-of-test-1-to-test-4-owner-2026-12-31).

## D-014: Model access: the top panel lifts off on magnets; replaceable floor inserts under the model

- Date: 2026-11-09
- Question: How is the model reached and swapped, and how does the floor change for model-car tests (the buy list
  planned a printed plug for the sting hole)?
- Decision:
  - **The top clear acrylic panel lifts off and is held down by magnets.** Owner: "i think we shoul dahve the top
    acrilic peice be able to be taken off with a magnet. we can design it later" (2026-11-09). Whether a side panel
    also comes off is still open (the 2026-11-01 concept said "top and/or side").
  - **The floor under the model is a replaceable insert** (owner's sketch; "it is just a replaceable floor",
    2026-11-09): a **sphere insert** with the sting hole, and a **plain insert** for model cars. **The sting shield is
    attached to the sphere insert** (owner's suggestion, 2026-11-09), so the insert, with its shield, lifts out once
    the sting has been lifted out (D-015).
- Rationale: the top gives the best reach to the sting tip (2026-11-01 concept). The plain insert replaces the floor
  plug and leaves no seam or loose shield at the model station.
- Proposed details (agent, 2026-11-09; not decided): the insert drops in from above onto a ledge in the floor
  opening, top flush with the floor (its front edge is just upstream of the ball, where a step would disturb the
  flow most), on two locating pins at opposite corners, with sealed edges. It carries the M-station floor tap (offset
  TBD), whose tube is unplugged when the insert comes out. With the insert out, the opening is the hand hole to the
  sting lock. Size, hold-down and seal at sizing (drawn 80 × 60 mm, layout only).
- Alternatives considered: a fixed floor with a printed plug for the sting hole (buy list §11, 2026-11-09); a side
  panel only; a sliding panel (rejected by the owner on 2026-11-01).
- Consequences: supersedes "the floor (sting slot and balance) stays fixed" from the 2026-11-01 design points. Magnets
  stay away from ferrous parts on the measured side of the balance (unchanged). Taps in the removable top panel would
  need unplugging at every swap (drawing finding 2, open question 15).
- Evidence / source: the owner's sketch and statements, 2026-11-09
  ([sketches](docs/sketches/README.md), [session log](docs/sessions/2026-11-09-drawing-package.md)); drawing sheets 7
  and 8 in [docs/drawings/](docs/drawings/README.md).
- Status: Accepted (owner, 2026-11-09): the top panel on magnets, the two floor inserts, and the shield on the sphere
  insert. Details Proposed.

## D-015: Sting mount and thumb-screw sting lock; no separate hold-still pin

- Date: 2026-11-09
- Question: How is the sting held on the load cell without glue, and how is the 100 g cell protected during model
  swaps (open question 12)?
- Decision: A printed **sting mount** is screwed to the load cell's top end. The 1/8 in brass sting stands in a hole
  facing up, and a hand screw in a perpendicular hole clamps it without glue, "similar to the knob at the top of a
  caliper that locks it in place" (owner, 2026-11-09). The owner calls this the **sting lock**. To swap balls or take
  out the sphere insert, loosen it and lift the sting out. The separate hold-still pin planned since 2026-11-01 (a
  clamp or pin holding the sting during swaps, removed before running) is **dropped** (owner, 2026-11-09, when asked).
  The overload stops (about 120 g) stay.
- Proposed details (agent, 2026-11-09; not decided):
  - a blind hole, so the sting bottoms out and the ball height repeats;
  - the screw threads into a brass M3 heat-set insert, not into printed plastic;
  - a brass (non-magnetic) screw: a printed knob on a brass M3 screw (buy list §2, no extra cost), or a bought
    knurled brass thumb screw (price not checked);
  - the screw axis along the wind, so any twist that gets past the hand bends the cell sideways, its stiff direction
    (if the sensitive axis is as assumed in the [TAL221 notes](resources/notes/TAL221.md));
  - hold the mount with the other hand while turning the screw; finger-tight is enough.
- Rationale: no glue; the sting comes out whole, so balls are changed away from the cell instead of being pushed onto
  it in place, which could exceed the cell's 150 g safe overload.
- Alternatives considered: a printed sting clamp plus a separate hold-still pin (TODO P1, 2026-11-01); glue.
- Consequences: "sting lock" now means this clamp in all docs. The ball stems and sleeve (buy list §6) and the
  calibration attachment (§9) are unchanged; during calibration the pan is hung gently and the stops catch an
  overload.
- Evidence / source: the owner's sketch ("Load cell notes") and statements, 2026-11-09
  ([sketches](docs/sketches/README.md), [session log](docs/sessions/2026-11-09-drawing-package.md)); drawing sheet 8
  in [docs/drawings/](docs/drawings/README.md).
- Status: Accepted (owner, 2026-11-09) as the concept. Details Proposed; sized in build step 1.
  - Note (2026-11-10): two of the proposed details above have since changed. The ball stems and the 5/32 in sleeve
    are dropped (D-016), and the screws at the balance, the sting-lock screw included, can be stainless: the brass
    set was dropped on 2026-11-09 because the panel magnets pull on even a plain steel M3 screw with only about
    1 µN ([docs/buy_list.md](docs/buy_list.md) §4).

## D-016: One full-length sting per ball; the 5/32 in sleeve is dropped

- Date: 2026-11-09
- Question: How does each ball join the sting, now that D-015 lifts the whole sting out to change balls? The buy list
  (2026-11-08) planned a short 5/32 in brass sleeve at the top of the sting, into which each ball's own short 1/8 in
  stem slid, held by friction or a set screw.
- Decision: each ball is press-fit onto **its own full-length 1/8 in solid brass sting** (about 85 mm; length set at
  sizing), and balls are changed by swapping the whole sting in the sting mount. The printed calibration hook gets its
  own sting too, with the hook at the ball-centre height. All stings are cut to the same length within about 0.5 mm
  and checked straight by rolling on a flat table. The 5/32 in tube is not bought.
- Rationale: the sleeve existed so balls could be changed with the sting in place (2026-11-08); D-015 already lifts the
  sting out, so the sleeve added a part and a sliding joint just below the ball, where the 100–150 Hz vortex shedding
  shakes it. One solid rod is stiffer, and the ball height repeats because the sting bottoms in the mount's blind hole
  and each stem's tip sits at its ball's centre. Two 12 in rods give up to six stings. The owner asked for an
  alternative because the 5/32 in tube would arrive only by 2026-11-19.
- Alternatives considered: the 5/32 in sleeve (2026-11-08); a printed sleeve or printed 1/8 in pegs (weak and out of
  round); a 1/8 in tube as the sting with 3/32 in rod stems (about 36 % less stiff, our arithmetic).
- Consequences: supersedes the sleeve in D-015's consequences line and in the buy list §6 and §9 (calibration
  attachment). The drawings still show the sleeve (`docs/drawings/wtdata.py`, `sleeve_d` and its parts row) until the
  sizing update.
- Evidence / source: agent's proposal, 2026-11-09 ([session log](docs/sessions/2026-11-10-parts-ordering.md)); the
  owner then ordered two 1/8 in brass rods and no 5/32 in tube.
- Status: **Accepted (owner, 2026-11-26)** (see the note below; the wording that follows is the earlier status, kept for the record): Tentative: the owner bought for it but has not stated acceptance in words. Confirm at sizing.
  - Note (2026-11-10): the drawings no longer show the sleeve. Revision C draws one sting from the ball's centre to the
    mount; `sleeve_d` and the stem and sleeve rows (items 61 and 62) are gone
    ([docs/drawings/](docs/drawings/README.md);
    [session log](docs/sessions/2026-11-10-consistency-audit.md)). The status above is unchanged.
  - Note (2026-11-26): **Accepted by the owner** (build-step-1 session): one full-length 1/8 in brass sting per ball, no sleeve.

## D-017: The owner draws all the CAD; the agent supplies the numbers and checks

- Date: 2026-11-15
- Question: Who turns the sizing into printable 3D models, and how? After the time estimate, the owner asked whether an
  agent (a Fable agent at max effort) could do the CAD, or control the owner's desktop.
- Decision: the owner, already proficient in CAD, draws every printed part in their own CAD program. After sizing, the
  agent supplies one dimension sheet per part (flanges, bolt pattern, walls, holes, clearances), the contraction wall as
  a points file to import as a spline, and, when asked, a check of the exported files: each part fits the 256 mm bed,
  the key dimensions match the sizing, and bolt holes line up between mating parts. Owner: "no its fine ill do the CAD
  myself" (2026-11-15).
- Rationale: the owner is fluent in CAD (owner's estimate about 10 h; the agent's 12–25 h including fixes after test
  prints). Agent-written CAD would need a large new dependency and give STEP files without an editable feature
  history. Desktop control works screenshot by screenshot, which is slower and less precise than the owner in a 3D
  view, and is not available in the VS Code extension.
- Alternatives considered: agent-written CAD scripts (CadQuery or build123d) exporting STEP and STL, about 3–6 h of
  the owner's review instead of 12–25 h of drawing (estimate); an agent driving the owner's CAD program through
  computer use in the Claude desktop app.
- Consequences: build step 1 delivers dimension sheets and the points file, not models. The CAD program is not
  recorded yet (asked 2026-11-15); the points file's format waits on it. Exported models go in `cad/` (README), under
  D-004's size rule. The project's scripts stay standard-library only.
- Evidence / source: the owner, in the [2026-11-17 session](docs/sessions/2026-11-17-time-estimates-and-cad.md).
- Status: Accepted (owner, 2026-11-15).
  - Note (2026-11-17): the owner uses **Fusion 360**, so the contraction points file is made for Fusion's spline
    import ([2026-11-17 sensor-circuit session](docs/sessions/2026-11-17-sensor-circuit-design.md)).
  - Note (2026-11-24): this decision covers the tunnel's parts. For **bench fixtures** the owner may print a design
    made by someone else when its licence allows; it is kept unchanged in `cad/third-party/<name>/` with its licence and
    source, and the agent checks it against our parts. First case: a TAL221 bench scale by Thingiverse user bwilless
    (CC BY), in `cad/third-party/tal221-scale-bwilless/` ([session log](docs/sessions/2026-11-23-sensor-shield-pcb.md)).

## D-018: Sensor interface circuit: laptop USB power, one shared I²C bus, HX711 on pins 2 and 3, shield PCB later

- Date: 2026-11-17
- Question: How do the SDP810, the BME280 board and the HX711 connect to the Mega, what powers them, and what
  becomes the PCB? The owner asked for a walk-through of the circuit once every ordered part had arrived.
- Decision (agent's design, drawn as sheets 11 and 12 of the drawing package, revision D):
  - Power: the laptop's USB port is the only supply for the electronics. The Mega's 5V pin feeds every sensor (about
    100 mA in all against 500 mA available, estimate). The fan keeps its own mains supply (D-012).
  - The SDP810 (0x25) and the Waveshare BME280 board (0x77, ADDR and CS left open) share the I²C bus on Mega pins 20
    (SDA) and 21 (SCL), at 100 kHz.
  - The HX711's DAT and CLK go to digital pins 2 and 3; its VCC and VDD both to +5 V; the load cell is soldered straight
    to it (red E+, black E−, white A−, green A+).
  - C1, 0.1 µF, across the SDP810's VDD and GND pins; C2, 10 µF, where 5 V enters the board. I²C pull-ups R1 and R2
    (5.1 kΩ) are drawn but not fitted, because the BME280 board already pulls SDA and SCL up to 5 V through 4.7 kΩ.
  - Three 4-pin connectors J1–J3, each 1 = +5V, 2 = GND, then the two signals. Breadboard first (the owner's plan,
    2026-11-09); then a shield PCB that plugs onto the Mega and carries only J1–J3, C2 and the R1/R2 pads. The sensors
    stay on cables. On an R3 board the shield can use the SDA/SCL pins next to AREF and be Uno-sized.
- Rationale: every sensor already outputs numbers (or comes on a board, the HX711, that does), so no analog circuit or
  op-amp is needed (open question 2). Pins 2 and 3 have no special job (0/1 are USB serial, 13 the LED, 20/21 I²C,
  50–53 SPI). Everything runs at 5 V, the BME280 board has its own regulator and level translator, and USB has ample
  current, so the shield needs no chips. A shield keeps the Mega unchanged and swappable.
- Alternatives considered: an external supply (needed only for later extras such as a servo, lights or a mist maker,
  or if USB noise proves to matter; the Mega's barrel jack takes 7–12 V); adding pull-ups now (the bus would sit at
  about 1.9 kΩ with both, still within I²C limits, but unnecessary); a custom board with the ATmega2560 chip itself
  (far harder, no benefit); locking Grove/JST-style connectors for J1–J3 (likely on the PCB; Dupont jumpers on the
  breadboard; owner, 2026-11-17: order them when needed).
- Evidence / source: [SDP8xx](resources/notes/SDP8xx.md), [HX711](resources/notes/HX711.md),
  [TAL221](resources/notes/TAL221.md) and [WaveshareBME280](resources/notes/WaveshareBME280.md) notes; the
  [drawing package](docs/drawings/README.md) sheets 11–12; the
  [walk-through](docs/electronics_walkthrough.md); the
  [2026-11-17 sensor-circuit session](docs/sessions/2026-11-17-sensor-circuit-design.md). Not built or tested. The
  SparkFun HX711 board's pad labels and RATE setting are not yet checked on the delivered board.
- Status: **Accepted (owner, 2026-11-26)** (see the note below; the wording that follows is the earlier status, kept for the record). **The PCB program is KiCad (D-020).** Earlier: Tentative (agent's design, 2026-11-17). The owner has not confirmed it; the breadboard test (walk-through
  §6) checks it. The PCB program (KiCad recommended, or EasyEDA) is the owner's choice, still open.
  - Note (2026-11-18): the delivered HX711 board labels its bridge pads RED, BLK, WHT and GRN (E+, E−, A−, A+ are the chip's
    names), plus YLW, unused here. The owner built the breadboard's power wiring and it passed (4.962 V); R1 and R2 were
    fitted there, though this decision leaves them out, and removal was advised but not confirmed. How the SDP810's pins
    connect is open (PROJECT_STATUS open question 19). The design itself is unchanged
    ([session log](docs/sessions/2026-11-18-breadboard-power-and-part-checks.md)).
  - Note (2026-11-23): **the breadboard test passed for every sensor** with this wiring: the I²C scan found the SDP810
    (0x25) and the BME280 (0x77, chip ID 0x60) on one bus at 100 kHz and 5 V, and the HX711 read on pins 2 and 3 at
    10 samples/s ([as built](docs/experimental_setup.md#breadboard-as-built)). The SDP810 connects by a ready-made PH 2.0
    cable spliced to jumpers, with C1 at the breadboard end. Two resistors that look like R1 and R2 are still on the
    board (photos); harmless as pull-ups (SDA and SCL read 4.81 V). The BME280 reset once when its Dupont wiring was
    handled, which supports locking connectors on the PCB. The status stays Tentative until the owner confirms it
    ([session log](docs/sessions/2026-11-23-sensor-bring-up.md)).
  - Note (2026-11-23, later the same day): the shield PCB is designed, and three details here changed with it
    ([D-020](#d-020-shield-pcb-kicad-on-the-mega-shield-template-pin-headers-for-jumper-wires-each-connector-in-its-parts-pin-order)):
    J1–J3 now follow each part's own pin order instead of "1 = +5V, 2 = GND, then the two signals"; J3 has five pins,
    with the HX711's VDD and VCC both on +5V at the shield; and C1 sits on the shield beside J1. The connectors are
    2.54 mm pin headers for Dupont jumper wires, not locking plugs (owner). The PCB program is KiCad. The rest of this
    decision (USB power, one I²C bus on pins 20/21, the HX711 on pins 2 and 3, R1/R2 not fitted) is unchanged.
  - Note (2026-11-26): **the breadboard now matches the shield and passes.** The old C1 was a 1 µF electrolytic (its
    marking, owner); the owner replaced it with the kit's 0.1 µF film capacitor and removed R1, R2 and their +5 V feed
    wires. The I²C scan still finds 0x25 and 0x77 and the SDP810 zeroes within ±0.08 Pa with 0 bad reads, so the
    BME280 board's pull-ups alone are enough on the bench
    ([session log](docs/sessions/2026-11-26-shield-order-and-load-cell-bench-test.md)). Status still Tentative until
    the owner confirms.
  - Note (2026-11-26): **Accepted by the owner** (build-step-1 session), after the breadboard passed on 2026-11-23 and in the shield's configuration on 2026-11-26.

## D-019: Bring-up firmware: one plain Arduino sketch per sensor in `firmware/`

- Date: 2026-11-23
- Question: How are the sensors first read, and in what form is the firmware kept, now that the breadboard is built?
- Decision (agent's choice while the owner was at the bench):
  - one sketch per walk-through step, each in `firmware/<name>/<name>.ino` (the Arduino IDE needs the folder name to
    match), stating its wiring, output columns and units at the top ([firmware/README.md](firmware/README.md));
  - output over USB serial at 115200 baud as CSV lines with units in the header (`time_ms,dp_Pa,...`); lines starting
    with `#` are messages; raw values are printed with no calibration applied, so calibration stays in the analysis
    (as [HX711 notes](resources/notes/HX711.md) proposed: log raw counts);
  - the HX711 and SDP810 are driven directly from their datasheets (no library): the HX711's 25-pulse read and the
    SDP810's commands 0x3FF9 and 0x3615, CRC check and its reported scale factor;
  - the BME280 uses the **Adafruit BME280 Library** (installed by the owner through the Library Manager; version not
    yet recorded), because its compensation formulas are long and the library is widely used; the Bosch datasheet is
    not yet in `resources/`;
  - a sketch checks for the failures seen on the bench and says so: a missing HX711 reading, an SDP810 that is still
    measuring after the Mega resets, and a BME280 that has reset to sleep mode (it is set up again).
- Rationale: a beginner can upload one sketch at a time and see one sensor work; datasheet-only code for the two
  simple protocols keeps the dependencies to one library; raw output keeps every number traceable.
- Alternatives considered: libraries for all three (HX711 by bogde, Sensirion's SDP library), which add installs and
  hide the protocol; writing the BME280 compensation by hand from the datasheet, which is not yet filed and would be
  long code to check; one combined sketch from the start (that is walk-through step 4, next).
- Evidence / source: the four sketches and their bench results, 2026-11-23
  ([as built](docs/experimental_setup.md#breadboard-as-built); [session log](docs/sessions/2026-11-23-sensor-bring-up.md)).
- Status: **Accepted (owner, 2026-11-26, with `AVERAGE_OVER = 1`)** (see the note below; the wording that follows is the earlier status, kept for the record): Tentative (agent's choice; the owner has not confirmed it). The logging firmware (step 4) should follow the
  same conventions unless replaced by a new decision.
  - Note (2026-11-26): for EXP-002 the owner set `hx711_raw_counts` to `AVERAGE_OVER = 1` (every raw reading, about
    10.5 lines/s) at the agent's request, because the lines were captured to a file (D-021) rather than copied from the
    Serial Monitor. The committed sketch now has 1; the agent recommends keeping it (raw readings show disturbances
    that a 1 s mean would hide); the owner may set it back to 10 for watching the Serial Monitor
    ([session log](docs/sessions/2026-11-26-shield-order-and-load-cell-bench-test.md)).
  - Note (2026-11-26): **Accepted by the owner** (build-step-1 session), with `AVERAGE_OVER = 1` (every raw reading) as the committed default in `hx711_raw_counts`.

## D-020: Shield PCB: KiCad on the Mega shield template, pin headers for jumper wires, each connector in its part's pin order

- Date: 2026-11-23
- Question: How does the breadboard circuit of D-018 become the shield PCB: which program, which connectors, in what
  pin order, and what goes on the board?
- Decision (the owner drew it; choices made at the computer with the agent checking each save):
  - **KiCad 10.0.7** (owner; answers PROJECT_STATUS open question 18), starting from KiCad's Arduino Mega shield
    template, which places the Mega's headers (P1–P7), its six mounting holes and outlines of the USB socket, power
    jack and ICSP header. Files in `PCB/arduino_shield/`; the manufacturing files in `PCB/arduino_shield/gerbers/`.
  - **J1–J3 are plain 2.54 mm pin headers for Dupont jumper wires** (owner: "i just have general elegoo jumper
    wires"), footprints `PinHeader_1x04` (J1, J2) and `PinHeader_1x05` (J3). Male pins or female sockets fit the same
    holes and can be chosen when soldering.
  - **Each connector follows its part's own pin order, so every cable runs pin 1 to pin 1** (owner: "we prolly wnat
    stright cables"): J1 = SCL, +5V, GND, SDA (the SDP810's pins 1–4); J2 = +5V, GND, SDA, SCL (the Waveshare
    board's header order); J3 = +5V, +5V, HX_DAT (Mega pin 2), HX_CLK (pin 3), GND (the SparkFun HX711 header's VDD,
    VCC, DAT, CLK, GND, top to bottom in the owner's 2026-11-17 photo).
  - **J3 has five pins and joins VDD and VCC to +5V on the shield** (the owner's sketch), so no jumper is needed at the
    HX711 end.
  - **On the shield:** C1 0.1 µF beside J1 (it rode at the cable's board end on the breadboard), C2 10 µF at the 5 V
    entry, R1 and R2 5.1 kΩ as "do not populate" pads, and silkscreen labels naming each connector and its pins.
  - **Board:** the Mega's full size, 101.6 × 53.34 mm, two copper layers, 1.6 mm, 0.25 mm tracks, five vias, no
    ground fill (the agent advised it is not needed at 100 kHz I²C and about 100 mA; the load cell's microvolt signal
    never reaches the shield). The template's duplicate Mega pins (two GND on P1, +5V and GND on P7, SDA/SCL beside
    AREF and on pins 20/21) are all joined in copper, so the shield does not rely on the Mega linking them inside.
  - **C1's and C2's footprints are placeholders** (`C_Disc_D5.0mm_W2.5mm_P5.00mm`,
    `CP_Radial_D5.0mm_P2.00mm`) until the owner measures the parts' lead spacing and C2's diameter.
- Rationale: a plug-in cable keeps its wires in order, so a connector numbered differently from its part needs
  crossed wires; with sheet 12's earlier order a straight cable would have put 5 V on the SDP810's SCL pin and ground
  on its VDD pin. Jumper-wire headers use parts already on hand (40 header strips) and match the breadboard. A
  full-size template places every header and hole correctly for a beginner.
- Alternatives considered: sheet 12's uniform order (1 +5V, 2 GND, 3–4 signals) with hand-crossed cables; a separate
  adapter board at the HX711 to join VDD and VCC (owner's first idea; two more contacts that can work loose); a
  solder bridge between the HX711's VDD and VCC pins; locking JST PH or Grove-style plugs (D-018's suggestion; the
  owner chose jumpers); an Uno-sized board using only the SDA/SCL pins beside AREF; EasyEDA.
- Evidence / source: the KiCad files; the final checks of 2026-11-23 (ERC: 69 warnings, all the template's single-use
  pin labels, 0 errors; DRC with schematic parity: 0 unconnected items, 0 parity issues, 9 ignorable warnings); the
  Gerber and drill files checked against the board ([session log](docs/sessions/2026-11-23-sensor-shield-pcb.md)).
  Not made or tested: the shield has not been ordered.
- Status: Accepted (owner, 2026-11-23) for the program, the connectors, their pin orders and the five-pin J3; **the C1
  and C2 footprints Accepted and the boards ordered 2026-11-26 (note below)**. Earlier: the C1
  and C2 footprints stay Tentative until measured. Sheet 12 was redrawn to match (revision E, 2026-11-23).
  - Note (2026-11-26): **the C1 and C2 footprints are Accepted and the shield is ordered.** The owner measured C2's lead
    spacing at about 2.0 mm (matching) and C1's (the kit's 0.1 µF film, 108.9 nF) at 6.5–6.7 mm unbent, to be bent to
    the 5.0 mm holes; the board has room for both bodies (nearest other pad 6.6–6.7 mm from each part's centre). The
    0.1 µF film passed as C1 on the breadboard. The owner then filled in the schematic's title block (revision 1) and
    ordered 5 boards from JLCPCB (order Y6-12005915A, OSP finish) with the zip of `gerbers/` as committed in `397c671`;
    a KiCad local-history restore the same night left the copper unchanged (checked against `397c671`)
    ([session log](docs/sessions/2026-11-26-shield-order-and-load-cell-bench-test.md)).
  - Note (2026-12-12): **the boards arrived and the owner assembled one; it works.** The owner chose **female sockets
    for J1, J2 and J3** (the choice this entry left to soldering), so every sensor cable ends in male pins: the SDP810's
    spliced jumpers, male-to-male jumpers to the HX711's female header, and for now male-to-male jumpers to the
    BME280's female Dupont ends (a long BME280 cable, about 1 m, is to be spliced later and end in male pins). Male pins
    go to the Mega's headers; R1 and R2 are left empty. Checks before power found no bridge, the shield's 5 V reads
    4.947 V, and all three sensors read through it as on the breadboard
    ([setup](docs/experimental_setup.md#shield-pcb-assembled-and-tested),
    [session log](docs/sessions/2026-12-12-shield-assembly-and-test.md)). The decision itself is unchanged.

## D-021: Capture serial data to CSV with `scripts/serial_capture.ps1` (PowerShell), stamped with the PC's clock

- Date: 2026-11-26
- Question: How does data from the Mega reach a file? The Arduino IDE's Serial Monitor copies only the lines on screen,
  so minutes of HX711 data for EXP-002 (and later every tunnel run) could not be kept by copy and paste.
- Decision (agent's choice while the owner was at the bench):
  - `scripts/serial_capture.ps1` opens the port (COM3, 115200 baud), writes every line the board sends to a new CSV file,
    unchanged except for a `pc_time` column in front (the PC's local time, ISO 8601 with milliseconds and UTC offset),
    flushes each line to disk at once, and stops on Ctrl+C, after `-Seconds`, or when a `-StopFile` appears.
  - It refuses to overwrite an existing file and opens the port before creating the file, so `data/raw/` is never
    overwritten and a busy port leaves nothing behind.
  - It uses Windows PowerShell 5.1 and .NET's `System.IO.Ports.SerialPort`, both part of Windows. This is an exception
    to "helper scripts are Python standard library only" (CLAUDE.md), because the standard library has no serial port
    and the alternative, pyserial, is an install.
  - Opening the port resets the Mega, so each file starts with the sketch's messages and header; buffer leftovers from
    before the reset may come first and are skipped by the analysis. The Arduino IDE must be closed (it holds the port).
- Rationale: nothing to install; no lost lines; the PC time lines the data up with notes of what was done when; the board's
  own `time_ms` column is kept for the sample timing.
- Alternatives considered: copying from the Serial Monitor in chunks (loses lines); printing one averaged line every
  10 s so a run fits on screen (loses information); Python with pyserial (an install); a Python ctypes serial reader
  (long, untested code); a terminal program with logging such as PuTTY (an install, and no time stamps by default).
- Evidence / source: used for EXP-002 run02, 20,180 lines over 32 min with a steady 95 ms interval
  ([data catalog](docs/data_catalog.md#exp-002-load-cell-on-the-printed-bench-scale)); run01 is the empty file left
  by the first version, which created the file before opening the port. No automated test.
- Status: **Accepted (owner, 2026-11-26)** (see the note below; the wording that follows is the earlier status, kept for the record): Tentative (agent's choice, 2026-11-26; the owner has not confirmed it).
  - Note (2026-11-26): **Accepted by the owner** ("d21 and d4 look good", build-step-1 session).

## D-022: Settling chamber 250 mm square inside (contraction ratio 6.25); contraction 250 mm long, 5th-order wall

- Date: 2026-11-26
- Question: With the 100 mm test section fixed (D-008), how big is the settling chamber, and how long is the
  contraction and what wall curve does it follow? These set the contraction's points file, the first sizing output for
  the owner's CAD (D-017).
- Decision:
  - **Settling chamber 250 × 250 mm inside**, so the contraction ratio is 6.25 (owner: "250mm").
  - **Contraction 250 mm long** (1.0 × inlet height), square at every station, sharp inside corners like the test
    section, with the **5th-order polynomial wall** on the half-width: y = 125 − 75 (6s⁵ − 15s⁴ + 10s³), s = x / 250 mm.
    Points file and sheet: `cad/sizing/` ([contraction sheet](cad/sizing/contraction.md)).
- Rationale (agent's comparison, 2026-11-26; theory and design rules, not measurements):
  - 250 mm is the smallest chamber inside the 6–9 contraction-ratio range that Mehta1979 and Bell1988 recommend for
    small tunnels. It leaves 16 % of the chamber's streamwise speed unevenness at the test section (1/c) and 5.4 % of
    its streamwise turbulence (Batchelor factor), against 21 % and 8.4 % at 220 mm.
  - The cost is splitting: 250 mm plus walls and flanges is wider than the 256 mm bed, so the chamber, the diffuser's
    exit and the contraction's inlet end are printed in pieces. All of these are where the air moves at about a fifth
    of the test-section speed (q about 3 % of the test section's), so seams there matter little. The contraction is one
    seamless piece from about 80 mm onward to its exit.
  - Length: Bell1988 found separation near the inlet below 0.89 × the inlet height (223 mm here). A longer contraction
    only evens out the exit flow, which has evened out anyway by the time it reaches the ball about 200 mm downstream
    (exit unevenness falls to a tenth within about 0.37 exit heights; Bell1988 notes, Morel1975 notes).
  - Curve: in Bell1988 (c = 7.7) the 3rd-order wall left the exit less even (0.0102 against 0.0040), and the 7th-order
    wall and matched cubics separated at the inlet; the 5th-order wall did neither. It is a closed-form curve, and two
    built tunnels used it.
- Alternatives considered:
  - **220 mm chamber (c = 4.84):** every part prints whole (no splitting), two diffuser screens with margin, about
    470 g of PLA for the contraction shell instead of about 690 g, a shorter tunnel. Rejected by the owner: below the
    recommended range, and a poor flow map would mean reprinting the chamber, diffuser and contraction.
  - **280–300 mm (c = 7.8–9):** better flow on paper, but three or four diffuser screens, about 1.0–1.2 kg for the
    contraction shell and more splitting, for diminishing gains.
  - Contraction length 223 mm (Bell's minimum) or 280–335 mm; 3rd- and 7th-order walls, matched cubics, Abdelhamed2014's
    optimised profile (needs digitised points; not validated on a built tunnel).
- Evidence / source: the owner's answer in the 2026-11-26 build-step-1 session; the comparison by
  `python cad/sizing/contraction.py` and a scratchpad script (numbers in the session log);
  [Bell1988](resources/notes/Bell1988.md), [Mehta1979](resources/notes/Mehta1979.md),
  [Morel1975](resources/notes/Morel1975.md) and [Mehta1977](resources/notes/Mehta1977.md) notes.
- Status: Accepted (owner, 2026-11-26) for the 250 mm chamber. The 250 mm length and the 5th-order wall were put to
  the owner in the same question, with the agent's recommendation, and the owner answered "250mm" without objecting;
  recorded as Accepted on that basis. The wall thickness, flanges, joint position and the way the 250 mm sections are
  split stay open.

## D-023: Print each 250 mm section as four identical corner pieces, glued at mid-wall seams (option A)

- Date: 2026-11-26
- Question: The settling chamber, the wide end of the diffuser and the first 82 mm of the contraction are 280 mm across
  with their flanges (D-022), wider than the P1S's 256 mm bed. How are they printed?
- Decision (owner: "yea option A looks the best"):
  - Each 250 mm section, and the contraction's inlet ring (x = 0 to 82 mm), is printed as **four identical L-shaped
    corner pieces**, each carrying its share of both flanges, and **glued into one rigid section**. The four seams sit in
    the middle of the walls and run along the flow; the corners have no seam.
  - **In the section with the S pressure taps, each piece carries one tap about 20 mm beside its seam** (the owner's
    layout), so the four pieces stay identical and each tap's boss sits wholly on one piece.
  - The contraction from x = 82 mm to its exit is one seamless piece (joint size: inside 219.7 mm, flange 249.7 mm).
- Rationale: halves do not fit (280 × 140 mm needs 297 mm even across the diagonal); the corner pieces are about
  140 × 140 mm, two to a plate; flanges printed on the pieces put every bolt hole where the CAD puts it; the seams sit
  where the air moves at about a fifth of the test-section speed or less (dynamic pressure about 3–4 % of the test
  section's), while the corners, where the boundary layer is weakest, stay whole; the same method works for the curved
  diffuser end and contraction inlet. The static pressure is the same across the settling chamber (slow, straight
  flow), so a tap 20 mm off the middle of the wall reads the same as one in the middle, and a seam along the flow barely
  disturbs the pressure beside it.
- Alternatives considered: **option B**, four flat wall panels in a pinwheel plus a four-bar frame at each flange
  (panels 253 mm wide on the 256 mm bed, 280 mm bars fit only across the diagonal, two seams at every corner, bolt holes
  through two parts; the flat panels would give the smoothest inside face but do not suit the curved diffuser and
  contraction walls); a pinwheel of unequal corner pieces with the seams 40 mm off-centre and the taps mid-wall (the
  agent's first fix when the owner asked where the taps go; the owner's layout keeps the simpler symmetric pieces);
  a 220 mm chamber needing no split (rejected in D-022).
- Evidence / source: the owner's choice in the 2026-11-26 session, made from the agent's to-scale drawings (private
  page on claude.ai, "Splitting the 250 mm Sections": https://claude.ai/artifact/UFEmwtqjkPqvZEFhCvpwqZ); joint and
  flange numbers in [cad/sizing/flanges.md](cad/sizing/flanges.md).
- Status: Accepted (owner, 2026-11-26) for the four-piece split, the mid-wall seams and the tap layout. The flange
  sizes, bolt patterns, gluing method and the S ring's position along the chamber are Proposed in
  `cad/sizing/flanges.md`, to be settled with the test coupons and the settling-chamber sheet.
- **Note, 2026-11-27:** the inlet ring joins the one-piece contraction with a glued joint, not the bolted J220 flange
  (D-032). In C3 the mist port sits on one corner piece only (owner: one port, on the camera-side piece), so that piece
  is its own model; the other three stay identical. C1–C3 and the contraction's inlet ring are drawn whole; the cut into
  corner pieces is still to be drawn.
- **Note, 2026-11-30:** the gluing method is decided ([D-033](#d-033-corner-piece-seams-a-printed-tongue-and-groove-glued-with-a-slow-two-part-epoxy)):
  a printed tongue and groove in the seam faces instead of filament pins, glued with a slow (20–30 min) two-part epoxy.
  The flange sizes, bolt patterns and the S ring's position stay Proposed.

## D-024: Test section 310 mm long in two prints; one clear window and one black printed wall; E and M tap positions

- Date: 2026-11-26
- Question: How long is the 100 × 100 mm test section (D-008), how is it built when it is longer than the 256 mm bed,
  which walls are clear, and where do the E and M pressure taps go now that the top panel lifts off (D-014)?
- Decision (owner: "310mm, one window, taps as drawn"):
  - **Length 310 mm**, built as a **245 mm front body printed in one piece** and a **65 mm extension**, joined by a
    bolted flange 26 mm behind the ball. Positions from the test-section entrance: E taps at 56 mm, the ball's centre at
    206 mm, the open exit at 310 mm.
  - **One clear acrylic window** on the camera side (above a 20 mm printed rail) and **a black printed wall** on the
    other side; the lift-off acrylic top panel of D-014 and the floor insert stay as decided.
  - **E: one tap in each of the four walls** of a printed entrance band (0–80 mm, closed on all sides), at 56 mm.
    **M: one tap in each side wall** at the ball's station (206 mm), 12 mm above the floor. The M floor tap of the old
    drawings is dropped.
- Rationale (agent's layout, from the reference notes' rules; not measured):
  - E at least 0.5 D₂ (56 mm) after the contraction exit, where the wall pressure has settled (Morel1975 notes); the ball
    at least 1.5√C = 150 mm after the reference pressure (Cooper1998 notes); at least 4√S (90 mm for the 1 in ball,
    preferred; 2√S minimum) between the ball's base and the end of the test section (PROJECT_BACKGROUND, blockage
    positions). Together about 309 mm, so 310. At 270 mm the 1 in ball gets only about 2.3√S.
  - No test section that long prints in one piece; a joint behind the ball cannot disturb the ball's drag, while one
    ahead of it could.
  - E is used in every force run, so it must sit in fixed walls, never on the lift-off panel; M is used only on
    calibration days. Two M taps on opposite printed walls need no drilling in acrylic and stay below the line of sight
    to the ball; the static pressure is the same across the empty test section, so 12 mm up reads like mid-height.
  - The black wall is the background for mist photographs later, stiffens the body and carries taps.
- Alternatives considered: 270 mm (minimum wake room only); a joint ahead of the ball; two clear side windows (no dark
  background, M taps through acrylic); E or M taps in the lift-off panel; an M tap on the floor insert 30 mm upstream of
  the sting (old drawings).
- Evidence / source: the owner's choice in the 2026-11-26 session from the agent's to-scale drawing (private page on
  claude.ai, "Test Section Layout": https://claude.ai/artifact/8apGKDE8i8ndfXCnXVSCdT); the sheet
  [cad/sizing/test_section.md](cad/sizing/test_section.md).
- Status: Accepted (owner, 2026-11-26) for the length and its split, the window and black wall, and the E and M
  positions. Wall details, the window's mounting, the top panel and the floor insert's size are Proposed in the sheet
  (the insert and balance box in their own sheet).

## D-025: Fan: AC Infinity CLOUDLINE S6 (supersedes D-011)

- Date: 2026-11-26
- Question: D-011 left the fan open between the AC Infinity CLOUDLINE S6 and the VEVOR VV-GDFJ-AC6. Which one?
- Decision: **the AC Infinity CLOUDLINE S6, model AI-CLS6** (owner, 2026-11-26, the agent's recommendation). It is still
  bought last, once the airspeed readout works, so its return window covers the real test (owner, 2026-11-10).
- Rationale: about 13.0–13.4 m/s against about 11.3 m/s (straight-line estimates, five window screens), so D-010's
  13 m/s target stands; the maker's figures (425 CFM, 503 Pa) rather than a seller's; an EC motor with 10 speed levels,
  likely steadier at low speed. The fan inlet ring and stand can now be sized from the S6 (200 × 320 × 212 mm, maker's
  page); the collar diameter is measured on arrival.
- Alternatives considered: the VEVOR VV-GDFJ-AC6 ($53.90; about 11.3 m/s, about 73 % of the S6's force at top speed).
- Evidence / source: [buy list](docs/buy_list.md) §1; D-011.
- Status: Accepted (owner, 2026-11-26); bought and arrived by 2026-12-15, before the airspeed readout works (note below).
- **Note, 2026-12-15: the S6 is bought and has arrived** (owner: "s6 has been purchased", "and arrived"; order date,
  seller and price not stated). That is earlier than "bought last, once the airspeed readout works", so the return
  window will probably close before the tunnel runs. Proposed (agent): check it on its own while it can still be
  returned (it starts, runs at all 10 speed levels, no rattle) and note the seller's return deadline. The choice of
  fan is unchanged. Its collar is smaller than the 6 in placeholder: see D-034. The owner also reported the fan's base
  as 130 × 141 mm (141 along the flow) with mounting holes, and its axis about 90–93 mm above the base's bottom (not
  certain; re-measured the same day as 110.5 mm, see D-035).

## D-026: Wide-angle diffuser: three screens, 175 mm long

- Date: 2026-11-26
- Question: How many screens does the diffuser from the fan's 152 mm round outlet to the 250 mm chamber carry, and how
  long is it?
- Decision: **three window screens (12a at the inlet, 12b at the middle, 12c at the exit), 175 mm long** (owner,
  2026-11-26, the agent's recommendation).
- Rationale: area ratio 3.44 needs the screens' K to total at least 2.1 (A < 1.14 K_sum + 1, Mehta1977/Mehta1979).
  Two of the 0.011 in window screens give about 2.15, almost no margin; three give about 3.2 for about 8 Pa more fan
  pressure (about 1–2 % of the S6's). With three screens Mehta1977's Fig. 5 allows about 100 mm; 175 mm leaves margin.
  The middle screen needs a joint at mid-length, which also splits the diffuser into two prints.
- Alternatives considered: two screens and 200 mm (one joint and frame fewer, K margin about 2 %).
- Evidence / source: [Mehta1977 notes](resources/notes/Mehta1977.md); [buy list](docs/buy_list.md) §3; drawing sheet
  WT-02.
- Status: Accepted (owner, 2026-11-26). Wall shape, corner fillets and the screen frames are in the diffuser sheet
  (`cad/sizing/diffuser.md`, Proposed).
  - Note (2026-11-26, CAD session): **the diffuser as drawn is 189 mm long overall, and the owner kept it** ("keep the
    diffuser at 189"). The curve is the full 175 mm; the 8 mm round insert flange and the 6 mm square screw flange were
    added on its two ends instead of inside the 175. The curve's angles are unchanged, and the short straight ends give
    screens 12a and 12c flat walls to meet (2026-11-22 proposal #7). Screen 12b's joint stays at the middle of the
    curve: 87.5 mm from where the curve starts, 95.5 mm from the round flange's face. The tunnel is 14 mm longer
    ([diffuser sheet](cad/sizing/diffuser.md#as-drawn-2026-11-26)).

## D-027: Settling chamber: compact spacing, about 275 mm

- Date: 2026-11-26
- Question: How far apart are the honeycomb, the two chamber screens and the contraction?
- Decision: **compact spacing** (owner, 2026-11-26, the agent's recommendation): from the diffuser's exit screen, about
  25 mm to the honeycomb (50 long), 50 mm to screen 1, 50 mm to screen 2 (Mehta1979's 0.2 D), then about 100 mm to the
  contraction so the S taps fit after the last screen and at least about 70 mm before the contraction (D-023, Morel1975
  notes). About 275 mm in all; the tunnel is about 1.36 m long with the S6.
- Rationale: the validation runs at Re of about 8,000–22,000, far below the drag crisis, where a little more
  free-stream turbulence matters least; the coarse-grid check (TODO P1 proposal #8) will show whether it matters at
  all. Shorter, less filament, fewer prints.
- Alternatives considered: full-decay spacing (500 wire diameters, 140 mm, between screens and about 150 mm after the
  honeycomb; Mehta1977): about 465 mm and a 1.55 m tunnel.
- Evidence / source: [Mehta1979](resources/notes/Mehta1979.md) and [Mehta1977](resources/notes/Mehta1977.md) notes;
  PROJECT_STATUS open questions 13 and 15.
- Status: Accepted (owner, 2026-11-26). Section lengths and the honeycomb's mounting are in the settling-chamber sheet
  (`cad/sizing/settling_chamber.md`, Proposed).
  - Note (2026-11-26, later session): the sheets give the overall length as **about 1.34 m** from the fan's inlet face to
    the open exit ([settling-chamber sheet](cad/sizing/settling_chamber.md), with a collar overlap of 28 mm). That is
    the figure to use. The "about 1.36 m" above is from the same session, and its reference points were not recorded.
  - Note (2026-11-26, CAD session): **about 1.40 m is now the figure to use.** The 1.34 m was the parts end to end:
    S6 320 − collar overlap 28 + inlet ring 40 + diffuser 175 + chamber 275 + contraction 250 + test section 310 =
    1,342 mm. With the diffuser drawn 189 long (note on D-026) and the fan socket drawn 27 deep (owner), the parts add
    to 1,357 mm. The screen frames and foam tape in the nine joints, which that sum left out, add about 38 mm more
    (5 frames × 4 + 9 tapes × about 2 squeezed; estimate). So about 1,395 mm, if the parts still to draw keep their
    sized lengths.

## D-028: Seal the load-cell box, with a gasketed access door for model changes

- Date: 2026-11-26
- Question: Barlow1999 (ch. 7) warns that air flowing through the gap around a support pushes on it. Should the box
  under the floor that holds the load cell be sealed, and how is the model then changed?
- Decision (owner: "sealed load cell box is fine", 2026-11-26, with the need to get in to change models):
  - The box is **airtight except for the gap around the sting**, which stays open so the sting touches nothing. Foam
    tape seals its joints and the joint with the tunnel floor; the cable leaves through a grommet or a hole sealed with
    silicone.
  - **An access door in the side of the box** (camera side, Proposed), gasketed with the foam tape and held by magnets
    or two thumb screws, lets the owner reach the sting lock to change the ball (3/4 in, 1 in) or, later, a cylinder or
    an airfoil on its own sting: top panel off, door open, loosen the lock, lift the sting out, fit the next one,
    tighten, close.
- Rationale: with every other path closed, the gap is a dead end; the box fills to the test section's pressure and the
  air in it stays still, so nothing flows along the sting (Barlow1999 notes, ch. 7, pp. 265 and 278). The still air
  also steadies the cell's temperature. A seal only matters during runs, so a door that opens is fine.
- Alternatives considered: an unsealed box (gap flow that changes from run to run); sealing the gap itself (would touch
  the sting and carry force); a sting-lock knob passed through the box wall on a sealed shaft (more parts).
- Evidence / source: 2026-11-22 proposal #2 (TODO P1); [Barlow1999 notes](resources/notes/Barlow1999.md); the drawing on
  the owner's private page "Test Section Layout" (https://claude.ai/artifact/8apGKDE8i8ndfXCnXVSCdT).
- Status: Accepted (owner, 2026-11-26). Door size, position and fastening are Proposed in the balance sheet.

## D-029: Measure the sting's tare and interference with an image sting

- Date: 2026-11-26
- Question: How is the drag of the sting showing below the ball (tare) and its effect on the flow round the ball
  (interference) found and removed?
- Decision (owner: "im fine with doing it", 2026-11-26): **the image method adapted for a sphere** (2026-11-22 proposal #1):
  - Run 1, normal: ball on its sting; the balance reads ball + T + I.
  - Run 2, with the image: a **dummy shield**, a mirror copy of the floor shield, hangs from a **spare printed top panel**
    (so its drag goes to the tunnel), and a **5 mm stub of sting is pressed into the top of the ball** (so its drag goes
    to the balance), entering the dummy shield's bore without touching. The balance reads ball + 2T + 2I.
  - Ball alone = Run 1 − (Run 2 − Run 1), at the same speed, runs back to back.
  - The stub needs a second hole, at the top, so **one spare ball of each size is drilled as the "image ball"**; the
    normal balls keep one hole. The ball-drilling jig drills both poles.
  - **The shield stops about 5 mm below the ball** (as planned since 2026-11-08), not closer.
- Rationale: the exposed sting is about 8–16 % of the 3/4 in ball's drag at 13 m/s (estimate), too large to ignore and
  too uncertain to estimate. Running the sting without the ball misses the interference (Barlow1999, pp. 264 and 271).
  A smaller gap would not remove the need: the interference remains at any gap, and Barlow advises ending shields well
  below the model, accepting a well-defined tare and measuring it, because a shield close to the model can drive flow
  along it (p. 278). Weakly2024 subtracted nothing for its sphere (63.5 mm ball, 1.6 mm sting), so it is no guide here.
- Alternatives considered: no correction (Weakly2024's sphere test); sting-alone subtraction (Weakly2024's wing tests;
  misses interference); a 2–3 mm gap (less tare, more interference risk, still needs the image runs).
- Evidence / source: [Barlow1999 notes](resources/notes/Barlow1999.md) ch. 7; [Weakly2024 notes](resources/notes/Weakly2024.md);
  the drawing on the owner's private page "Test Section Layout".
- Status: Accepted (owner, 2026-11-26). The image panel and stub are sized in the balance sheet.

## D-030: Calibration probe: a straight probe through the open exit, on a stand outside the tunnel

- Date: 2026-11-26
- Question: How does the total-pressure probe reach the model station for the flow map and the S − E calibration
  (open question 10; buy list §5)?
- Decision (owner, 2026-11-26, the agent's recommendation): **a straight 1/8 in brass probe, facing upstream, entering
  through the open exit** and held on a printed stand outside the tunnel, with a printed guide or grid so its tip can be
  set at known positions across the section. It is in the tunnel only for calibration and the flow map, never in force
  runs. Its static partner is the M taps (D-024).
- Rationale: no hole in the test section to plug and keep flush; no bend in the probe; easy to move for the flow map;
  out of the way during force runs. The probe stem lies downstream of its tip, where it barely affects the total
  pressure the tip reads.
- Alternatives considered: a port in the black wall at the ball's station with a bent probe and a flush plug for force
  runs; a bought pitot-static tube (Dwyer 166-6, not chosen 2026-11-08).
- Evidence / source: agent's idea of 2026-11-09 (TODO P1); [buy list](docs/buy_list.md) §5;
  [Barlow1999 notes](resources/notes/Barlow1999.md) ch. 4 (align within a few degrees; chamfer the tip).
- Status: Accepted (owner, 2026-11-26). The stand and guide are sized in the supports sheet
  ([cad/sizing/supports.md](cad/sizing/supports.md), "Probe stand"; corrected 2026-11-26: there is no separate calibration
  sheet).

## D-031: The repository is public (supersedes D-003's private visibility)

- Date: 2026-11-26
- Question: Should the GitHub repository stay private?
- Decision: **public** (the owner changed it before the 2026-11-26 session's second half: "i made the repo public just to
  showcase the project so recruiters can see what im working on"; checked with `gh repo view`: PUBLIC).
- Consequences (agent, 2026-11-26):
  - **Copyrighted PDFs.** `resources/` holds publisher PDFs that were kept only because the repository was private
    (resources/README.md; PROJECT_STATUS §9): at least Brown2003 (ASCE, "for personal use only"), Mehta1979 and
    Wieghardt1953 (Cambridge Core terms), Roos1971 (AIAA), Mehta1977 (Pergamon), Morel1975 (ASME); also to check:
    Abdelhamed2014, Anthoine2004, Bradshaw1964 (Crown copyright reprint), Maskell1963, Morrison2013 and Weakly2024. The
    NASA reports (Bell1988, Scheiman1981), AGARD's Cooper1998 ("no restrictions on its distribution") and the vendor
    datasheets are fine. The notes files are the project's own writing and stay. Removing a PDF from the current files
    does not remove it from the Git history; that needs a history rewrite and a force push, which only the owner can
    do. The owner's choice is pending.
  - Everything else in the repository is the owner's own work. Photos were stripped of GPS data (2026-11-18/23).
- Status: Accepted (owner, 2026-11-26). **The copyrighted PDFs: option (a), 2026-11-26 (note below).** Earlier: the
  handling of the copyrighted PDFs is open.
- **Note, 2026-11-26 (later session): the PDFs are handled by option (a)** (owner: "do a"). The agent untracked 13
  PDFs with `git rm --cached` and listed them in `.gitignore`, so they stay on the owner's machine:
  - Abdelhamed2014, Anthoine2004, Bradshaw1964, Brown2003, Maskell1963, Mehta1977, Mehta1979, Morel1975, Morrison2013
    (both files), Roos1971, Weakly2024 and Wieghardt1953.
  - The six marked "to check" went too, because none of the copies states a licence that allows redistribution.
    Bradshaw1964 says "Crown copyright", Weakly2024 "©American Society for Engineering Education, 2024". The
    Abdelhamed2014, Anthoine2004 and Morrison2013 copies say nothing. Maskell1963 has no text layer to search.
  - The index in `resources/README.md` links each one online instead: a DOI, a publisher or repository page, or
    "none found". Five links were found by web search on 2026-11-26 and not opened (Bradshaw1964 and Mehta1977 DOIs from
    the Scilit index, Maskell1963 on Cranfield's AERADE repository). The rest were already in the notes.
  - Still in Git: Bell1988 and Scheiman1981 (NASA), Cooper1998 (AGARD, "no restrictions on its distribution") and the
    datasheets (HX711, SDP8xx, Sensirion2024, TAL221, WaveshareBME280).
  - **Not done (options (b)):** the files remain in the Git history (every commit up to `f210b9e`), so they can still
    be downloaded from old commits on GitHub. Removing them from the history would need a rewrite and a force push by
    the owner.
  - A fresh clone has the notes but not these PDFs, like Barlow1999 and Ewald1998 (D-006). New papers follow the
    licence step in `resources/README.md`.

## D-032: The contraction's joint at x = 82 mm is glued with filament pins, not bolted

- Date: 2026-11-27
- Question: How are the contraction's inlet ring (x = 0–82 mm) and its one-piece part (x = 82–250 mm) joined? The
  flange sheet (Proposed, 2026-11-26) gave this joint (J220) the standard bolted flange: 12 M3 screws on a 237.7 mm
  square, their heads on the inlet ring's flange.
- Found (agent, 2026-11-27, measured on the owner's exported contraction): **those screws cannot be put in.** The inlet
  ring's wall leans outward toward the inlet, about 22–24° from the axis at the joint. Behind the flange its outside
  reaches the edge of a Ø5.5 screw head 1.4 mm back and the screw's own line 9 mm back, while an M3 × 12 needs about
  18 mm of straight room. The flange sheet had set the bolt line 6 mm outside the wall as on the straight sections and
  missed the slope. The bolts cannot move outward: the one-piece part prints whole on the 256 mm bed, which caps its
  flange at 249.7 mm, and screws far enough out to clear the wall need a flange about 264 mm wide.
- Decision (owner: "ok lets just glue it"): the two flanges at 82 mm (249.7 mm square, 6 mm thick each, no screw
  holes) are glued face to face with 5-minute epoxy, lined up by four 1.75 mm filament pins about 9.5 mm long in
  Ø2.0 × 5 mm holes at the corners (±118.85, ±118.85) of both flanges.
- Rationale: the joint holds no screen and never needs to come apart; the contraction still comes off whole at its two
  bolted ends (to C3, and to the test section); the joint sits at the slow end (about a fifth of the test-section
  speed), so a hair of misalignment barely matters; no extra parts.
- Alternatives considered: a separate four-piece clamp ring behind the one-piece part's flange, with screws further out
  (the owner's sketch, made printable: works, but an extra part and 12 longer screws); moving the cut to about 100 mm,
  where a 250 mm flange leaves about 20 mm of room behind the screws (the split redone); turning the screws round
  (their heads would sit under the one-piece part's top flange, which then needs support to print); printed Ø2 mm pegs
  instead of filament pins (the owner's idea, 2026-11-27; weaker and harder to fit than filament).
- Evidence / source: measurements in the
  [2026-11-27 session log](docs/sessions/2026-11-27-cad-checker-c2-c3-contraction.md) §6; the to-scale comparison of the
  joints at 0 and 82 mm (private page on claude.ai, "Contraction Joint at 82":
  https://claude.ai/artifact/CMmfsKheNZV3cRpVMLJkBj); [cad/sizing/flanges.md](cad/sizing/flanges.md) ("Screw room") and
  [cad/sizing/contraction.md](cad/sizing/contraction.md).
- Status: Accepted (owner, 2026-11-27). Replaces, for this one joint, D-013's bolted flange and the flange sheet's J220
  bolt pattern. The pin and hole sizes are Proposed (coupon C5).
- **Note, 2026-11-30:** glued with a slow (20–30 min) two-part epoxy instead of 5-minute epoxy (D-033): the 249.7 mm
  flange faces take about 14,000 mm² of glue, too much to coat and line up in a few minutes. The four filament pins stay.
- **Note, 2026-12-01:** the owner bought J-B Weld ClearWeld, a 5-minute epoxy, for every glued joint (D-033's note of
  2026-12-01). This joint is the largest, so rehearse it dry with a stopwatch first; if that is too slow, glue this
  joint with a slow epoxy (for example J-B Weld Original, which sets in 4–6 h).
- **Note, 2026-12-31:** coupon C5 no longer tests the Ø2.0 × 5 pin hole (note on D-033), so it needs its own small test
  before the contraction is printed.

## D-033: Corner-piece seams: a printed tongue and groove, glued with a slow two-part epoxy

- Date: 2026-11-30
- Question: Is glue strong enough for the corner pieces (D-023), which glue should it be, and how do the pieces line
  up? The flange sheet (Proposed, 2026-11-26) put 1.75 mm filament pins in drilled Ø2.0 holes, two in each flange of
  each seam face, and named 5-minute epoxy, as D-032 did for the joint at 82. The owner asked for a male and female
  feature on each side of a piece that also locks its orientation.
- Decision (owner: "B and the slow epoxy, record it"; option B on the page below):
  - Every corner piece carries a printed **tongue** on one seam face and a **groove** on the other, at the same end of
    every piece. The four pieces stay identical (one model printed four times), every seam gets one tongue and one
    groove, and a piece put in the wrong way meets tongue against tongue and does not close. Both run the full length
    of the seam, from the bed to the top as printed. They replace the filament pins in the corner-piece seams. The
    filament pins of the joint at 82 (D-032) stay.
  - Every glued joint (the corner-piece seams and the joint at 82) uses a **slow two-part epoxy that sets in about
    20–30 minutes** (for example Loctite Epoxy Plastic Bonder or Devcon 2 Ton), not 5-minute epoxy.
- Sizes (Proposed, agent, 2026-11-30; settled by coupon C5): tongue 1.0 wide and 1.5 out of the face, from 1.0 to 2.0
  out from the inside face; groove 1.3 wide and 1.8 deep, from 0.85 to 2.15. That leaves 0.15 each side and 0.3 at
  the tip for the epoxy, and 0.85 of plastic (two lines from a 0.4 mm nozzle) on each side of the groove.
- Consequences (geometry, not a choice): glue in two steps, two pairs and then the two halves. The last piece cannot
  be added to the other three, because its two seams would close in two directions at once and the tongues block
  that. Gluing procedure in [cad/sizing/flanges.md](cad/sizing/flanges.md) ("The corner pieces"), Proposed.
- Rationale (estimates, agent, 2026-11-30):
  - Strength: the air (about 100 Pa inside at 13 m/s) puts at most about 0.5 MPa on a seam's glue, treating the
    250 mm wall as a simply supported plank. The foam tape between two bolts 90 mm apart puts at most about 1.4 MPa
    on it, treating the 6 mm flange alone. Epoxy on printed PLA held about 5.6 MPa untreated, about 8.5 MPa after an
    isopropyl alcohol wipe, about 6 MPa sanded and about 3.5 MPa after acetone, in a pull-off test
    ([Parodo2025 notes](resources/notes/Parodo2025.md); one study). That is at least about four times the margin.
  - Tongue and groove over pins: no drilling (the pins need 160 holes drilled out and 80 pins across the 20 corner
    pieces of C1, C2, C3, D2 and the inlet ring). It lines up the inside faces along the whole seam, not only at the
    flanges. It prints without supports, because it runs along the print's height. The orientation lock comes built
    in. Its weak point is the 0.85 mm of plastic beside the groove, hence the C5 test.
  - Slow epoxy: time to coat a seam, line it up and wipe the squeeze-out off the inside. Fine Homebuilding notes slow
    epoxy is usually a little stronger as well.
- Alternatives considered: **A**, the flange sheet's filament pins, glued into one face first to make it the male
  face (kept as the fallback if C5 fails); printed pegs (the owner's idea of 2026-11-27, rejected in D-032: weak and
  hard to fit); 5-minute epoxy (too little working time); super glue (sets in seconds, fills no gaps, brittle);
  foaming polyurethane glue (swells and pushes parts apart).
- Evidence / source: the owner's private page "Gluing the Corner Pieces"
  (https://claude.ai/artifact/Lmf18f5T2Bmvg5LxAz6HUX), with to-scale drawings of both options, the estimates and the web
  sources (glue guides by Snapmaker and Qidi, an Instructables glue test, Hackaday 2023 on fins and slots, DigiKey
  Maker.io on keys in split prints, Fine Homebuilding on slow and quick epoxy, epoxy listings of 2026-11-30);
  [Parodo2025 notes](resources/notes/Parodo2025.md); the [2026-11-30 session log](docs/sessions/2026-11-30-corner-seam-gluing.md).
- Status: Accepted (owner, 2026-11-30) for the tongue and groove; **the glue is J-B Weld ClearWeld, a 5-minute epoxy**
  (bought by the owner 2026-11-30, recorded 2026-12-01; note below), used after a timed dry rehearsal and the C5 glue
  test. Earlier wording: Accepted (owner, 2026-11-30) for the tongue and groove and the slow epoxy. The sizes are
  Proposed (coupon C5). Supersedes, for the corner-piece seams, the flange sheet's filament pins and its 5-minute epoxy (both Proposed);
  changes D-032's epoxy (note there).
- **Note, 2026-11-30 (later the same day):** the example "Loctite Epoxy Plastic Bonder" above is wrong. Loctite sells
  item 1360788 as "Epoxy Plastic" and "Plastic Bonder", and its data sheet (revision 2018-04-26) gives a gel time of
  4–10 minutes: a 5-minute epoxy. The suggested glue is now Devcon 2 Ton (25 ml, item 14310): an epoxy, working time
  8–12 min and fixture 30–35 min at 23 °C, full cure 16 h (ITW data sheet, version 5, 07/2025). The owner also
  considered J-B Weld KwikWeld (sets in 6 min) and J-B Weld 50133 Plastic Bonder (a two-part urethane, sets in 15 min)
  and kept epoxy, as less likely to be a risk to the thin PLA (owner, 2026-11-30). The decision is unchanged: a slow
  two-part epoxy. Details in the [flange sheet](cad/sizing/flanges.md#the-corner-pieces-d-023).
- **Note, 2026-12-01: the glue bought is a 5-minute epoxy, not a slow one.** Devcon 2 Ton was hard to find on Amazon
  (its 25 ml listing showed as unavailable, 2026-11-30). The owner asked whether J-B Weld would work if they were quick;
  the agent's answer was yes, since any epoxy is several times stronger than the seams need, and the only risk is time
  at the halves step and the joint at 82. Gorilla's epoxies were also compared (Gorilla Epoxy sets in 5 min, Epoxy
  Ultimate in 10; Gorilla Glue's foaming original and super glue are unsuitable). The owner bought **J-B Weld ClearWeld 5
  Minute Epoxy, 50112-2, two 25 ml syringes** (Amazon, 2026-11-30, $11.38 listed; owner's screenshot). The package
  gives: set 5 minutes, cures in 1 hour, 3900 psi, dries clear, gap filling, most plastics. Conditions (Proposed,
  agent): rehearse the halves step and the joint at 82 dry with a stopwatch (under about 4 minutes is fine), mix a fresh
  batch for each step, push the tongues home within about 2 minutes of mixing, and glue the two C5 slices with it
  first. If a rehearsal is too slow, use a slow epoxy for that step (for example J-B Weld Original). Procedure in the
  [flange sheet](cad/sizing/flanges.md#the-corner-pieces-d-023).
- **Note, 2026-12-31: coupon C5 is now `Test 5`, a small wall strip (owner: "yes lets do the tiny test 5").** The owner
  asked why the slice was needed; it would have saved only about 15 % of the plastic of a whole C2 corner. Test 5 is a
  40 × 3 × 30 strip with the real tongue and groove, printed twice. The rest of C5's job goes to the first two real C2
  corners. The owner will probably try the strips dry, without glue, so the C5 glue test named in the Status line moves
  to a practice run before the first real chamber is glued. The sizes stay Proposed until Test 5's result. In settling
  chamber C3 the tongue goes on the seam nearest the pressure tap.
  [Test 5](cad/sizing/coupons.md#test-5-the-seam-strip-2026-12-31).

## D-034: Diffuser inlet Ø142, matched to the S6's measured collar

- Date: 2026-12-15
- Question: The S6 has arrived (D-025 note). Its collar measures 141 mm inside and 144.5–145 mm outside at its tip
  (owner, calipers, several times; a tape wrap gave 143.5 mm outside), widening toward the fan to about 147 mm over
  about 42 mm (owner's estimate). The diffuser was sized and drawn for the nominal 6 in outlet: Ø152 inside. The air
  would leave the collar at Ø141 and meet a Ø152 inlet, a 5.5 mm step all round. Keep the step, or match the
  diffuser to the collar?
- Decision (owner: "go with option A"): **the diffuser's inlet is Ø142 inside** (`fan_in_d` = 142), 1 mm over the
  collar's inside, so a small error leaves a small step down, never a lip facing the air (the rule used for the test
  section's 100.3). The fan inlet ring is redrawn to match: a socket for the collar whose floor steps in to the Ø142
  bore as a ledge for the collar's tip.
- Consequences (sizing, agent, 2026-12-15; `python cad/sizing/profiles.py`):
  - area ratio 3.44 → 3.95. Mehta1977's rule A < 1.14·K_sum + 1 needs K_sum ≥ 2.6 (was 2.1); three window screens
    give about 3.2 ([diffuser sheet](cad/sizing/diffuser.md));
  - Mehta's diffuser angle 2θ (straight lines from the inlet's edge to the outlet's, across the flats): 31.3° → 34.3°.
    His Fig. 5 (p. 69) allows about 48° at A ≈ 4.0 with three screens and about 43° with two (agent's reading of the
    page image, 2026-12-15, ±1°; the same method read about 0.5° above the 2026-11-02 readings at A = 3.4; owner check
    pending);
  - the steepest local wall: 22.8° → 24.8° each side across the flats, 40.8° → 42.2° along the diagonal;
  - loft rails: half-width 71 → 125 across the flats and 71 → 176.777 along the diagonal; check at x = 43.75: 79.438
    and 87.528 (points files regenerated);
  - the round flanges follow the standard flange (12 beyond the 3 mm wall, bolts 6 beyond it): Ø172 outside, 6 bolts on
    Ø160 (was Ø182 and Ø170; Proposed). D1's mid-section screw flange is 226 across the flats (was 231);
  - the ring and the whole diffuser exported on 2026-11-26 are at Ø152 and are redrawn, with screen 12a's frame
    (drawn, not exported). The diffuser had not been cut yet.
- Rationale: the sizing meant to match the collar from the start (`fan_in_d`: "match the S6 collar's inside diameter,
  so the air sees no step"). Before the diffuser is cut, the change costs one parameter and a re-export. The chart
  allows it with room.
- Alternatives considered: **B**, keep the diffuser at Ø152 and widen the ring's bore in a cone from 141 to 152 (about
  45–65 mm more length); **C**, keep the 5.5 mm step (under about 1 Pa of loss at 13 m/s, estimate, but a sharp edge
  just ahead of screen 12a).
- Evidence / source: the owner's measurements and sketch of 2026-12-15 (the session log of that day);
  [Mehta1977 notes](resources/notes/Mehta1977.md), Figs. 5 and 7; [diffuser sheet](cad/sizing/diffuser.md).
- Status: Accepted (owner, 2026-12-15). The round flanges are Ø178 with 6 bolts on Ø166, chosen by the owner on
  2026-12-16 (note below); the other flange details are Proposed. Before that: "The flange sizes are Proposed." How the
  socket grips the collar: D-035, decided the same day.
- Note 2026-12-16 (owner: "yes go with 166 and 178"): **the round joint's six bolts move out to a Ø166 circle and its
  flanges to Ø178 outside**, on the fan ring, the diffuser and screen 12a's frame (were Ø160 and Ø172 above). Found by
  the agent while checking the redrawn fan ring with `scripts/check_mesh.py`: the socket's outside (Ø156.5, 78.25 from
  the axis) stood 1.0 mm into the path of every M3 head (Ø5.5) on the Ø160 circle, so no screw could be put in from the
  fan side. The 2026-12-15 sizing above moved the bolts in from Ø170 without checking them against the socket (the
  agent's error). On Ø166 the heads clear the socket by 2.0 and its lip (Ø158.5) by 1.0, and the insert keeps 3.75 of
  plastic to the flange's edge, as on every other flange. With the heads clear, the ring's outside runs straight at
  Ø156.5 from the socket's mouth to its flange. The diffuser's chamfer under its round flange becomes 15 (Ø178 down to
  the wall). Alternatives weighed and not chosen: screws from the diffuser side (no flat seat under the chamfer), a
  1.5 mm socket wall (weak fingers), gluing the ring on (screen 12a could not come out).

## D-035: Fan inlet ring: a slotted socket held by one of the fan's own clamps

- Date: 2026-12-15
- Question: How does the printed fan inlet ring hold the S6's collar? The owner's design (2026-11-08) is the collar,
  wrapped in one layer of 1/16 in neoprene, sliding snugly into a printed socket, with duct tape over the joint. The
  collar tapers (144.5–145 mm at its tip, widening to about 147 mm over about 42 mm; D-034), and its size is known to
  about ±1 mm (calipers 145, a tape wrap 143.5), while a plain socket has to fit to about 0.5 mm.
- Decision (owner: "lets go with the slotted socket and one clamp"): the socket keeps the neoprene wrap and the duct
  tape, and gets slots, so one clamp around its outside squeezes it onto the collar. **The clamp is one of the circular
  duct clamps that came with the S6** (owner); the clamps the owner bought separately are for gluing. The owner checked
  that it opens and closes around the socket's outside (about 155–157 mm).
- Proposed details (agent, 2026-12-15):
  - the ring printed in PETG-CF, the material planned for clamped parts ([buy list](docs/buy_list.md) §2), so it does
    not creep under the clamp;
  - four slots about 3 mm wide, from the socket's mouth to about 5 mm above its floor, so the floor stays a whole ring;
  - socket inside: at the floor, the collar's tip (145) + 2 × 1.6 + about 0.3 = 148.5; at the mouth, the collar's
    outside 27 mm from its tip + 2 × 1.6 + about 0.5 (that diameter still to measure); a 3 mm wall; a lip about 1 mm
    high at the mouth so the clamp cannot slide off;
  - the floor is a ledge stepping in to the Ø142 bore, so the collar's tip rests on it (D-034);
  - coupon C7 becomes a full-depth slice of the socket with its slots, in PETG-CF, tried with the clamp.
- Rationale: it grips the tapered collar whatever its exact size within about ±1 mm, with a clamp already on hand and
  four slots of extra CAD. It keeps the neoprene between the fan and the tunnel, and the fan comes out by loosening one
  clamp.
- Alternatives considered: the plain socket (a fit to about 0.5 mm, likely several test rings); a flexible rubber
  sleeve from the collar to a printed stub, with two clamps (the best vibration isolation, but both clamps, a sleeve
  material not on hand and about 30–50 mm more length). The sleeve stays the upgrade if fan vibration shows in the
  wind-on readings.
- Also measured (owner, 2026-12-15, sketch): **the fan's axis is 110.5 mm above the bottom of its base**, replacing the
  first estimate of 90–93 mm. The base is 130 × 141 mm, 141 along the flow, with mounting holes (their size and spacing
  still to measure). So the fan stand's top sits 64.5 mm above the bench, bumper feet included
  ([supports sheet](cad/sizing/supports.md)).
- Evidence / source: the owner's messages and sketches of 2026-12-15 (the session log of that day); D-034;
  [diffuser sheet](cad/sizing/diffuser.md); [sizing README](cad/sizing/README.md).
- Status: Accepted (owner, 2026-12-15). The sizes are Proposed; since 2026-12-16 the socket is straight, Ø150.5
  inside, and needs no further collar measurement (note below). Before that: "the socket's mouth waits on the collar's
  outside diameter 27 mm from the tip."
- Note 2026-12-15 (later the same day): the base's holes were measured (four Ø11.49 and four 4.55 × 5.90, rows 80.3
  apart; [supports sheet](cad/sizing/supports.md)). The base is riveted to the fan, and **the owner chose to hold it on
  the stand with four printed pegs in its large holes** ("i think we just go with the simplest option"), over bolts
  through the small holes with nuts on top. Pegs 6 mm tall (owner, the same day, over the 4 first proposed); the
  other peg and platform sizes are Proposed.
- Note 2026-12-16: **the socket is drawn straight, not tapered.** The owner chose to edit the existing socket ("its
  easier just to fix it"); the agent gave the numbers: Ø150.5 inside and Ø156.5 outside, 27 deep, on a floor that steps
  in to the Ø142 bore. The outside runs straight at Ø156.5 down to the flange (D-034 note of the same day), with a lip
  Ø158.5 × 2 at the mouth and the four 3 mm slots, 22 long from the mouth. The owner's "about 147 over about 42" of
  2026-12-15 was estimated from a caliper reading (owner, 2026-12-16), so the collar is between 145 and 147 wherever the
  socket covers it. With the neoprene (2 × 1.6), Ø150.5 leaves about 0.3–1.0 of room near the mouth and about 2.3 at
  the tip, which the clamp closes through the slots. So the collar's outside 27 mm from its tip no longer needs
  measuring; coupon C7 is the test. Sizes Proposed.

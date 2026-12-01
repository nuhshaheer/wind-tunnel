# Parodo2025: Influence of Surface Treatments on the Pull-Off Performance of Adhesively Bonded PLA Specimens Manufactured by FDM

- Citation: G. Parodo, G. Moffa, A. Silvestri, L. Sorrentino, G. Testa, S. Turchetta, "Influence of Surface Treatments
  on the Pull-Off Performance of Adhesively Bonded Polylactic Acid (PLA) Specimens Manufactured by Fused Deposition
  Modeling (FDM)," *Materials* 18(17), 3965, 2025 (published 24 August 2025). doi:10.3390/ma18173965
- Copy in this folder: none. Read online as the publisher's HTML page,
  https://www.mdpi.com/1996-1944/18/17/3965/htm; no PDF downloaded.
- Reviewed: 2026-11-30, by an agent through a web fetch of that page. The fetch stopped at about 40,000 of 58,000
  characters, and the rest arrived as a machine summary. Table 1 (print settings) is an image and was not read.
  Section, table and figure numbers were not recorded. **Owner check pending** (checklist below).

## What they did

- PLA plates, 50 × 50 mm and nominally 2 mm thick, printed flat on a Prusa XL, with the bonded surface as the top
  layer.
- Four surface conditions, five specimens each:
  - untreated;
  - wiped with 99 % isopropyl alcohol on lint-free wipes;
  - sanded with P240 paper in circles, then blown clean with compressed air;
  - wiped with 99 % acetone.
- Pull-off test (ASTM D4541): 20 mm steel studs bonded with a two-part epoxy, 3M EC-9323 B/A, mixed 2:1 by weight and
  spread with a 100 µm notched applicator. Cured 24 h at room temperature, then post-cured 2 h at 60 °C.

## Key numbers (MPa, pull-off; the paper's approximate values, read from the text)

| Surface | Pull-off strength | Roughness Ra / Rq (µm) |
|---|---|---|
| Untreated | about 5.6 | about 13 / 15 |
| Isopropyl alcohol wipe | above 8.5 (the highest) | about 14 / 17 |
| Sanded, P240 | close to 6 | about 7 / 9 |
| Acetone wipe | about 3.5 (below untreated) | about 6 / 7 |

- The abstract's summary: "surface cleanliness plays a dominant role over morphological alterations in enhancing the
  adhesion of PLA-based 3D-printed joints".

## Limitations and caveats

- **Pull-off is not lap shear.** It loads the glue line in tension, straight off the face. The tunnel's seams are
  loaded mostly in bending and shear.
- **The paper contradicts itself.** Its Conclusions say the acetone samples had the highest pull-off strength. That
  disagrees with its Abstract, its Results and the measured 3.5 MPa. These notes use the measured values.
- **A small study.** It comes from one lab, with five specimens per condition and sanding by hand. No standard
  deviations or error bars appear in the text that was read.
- **Failure modes not reported.** Failures were classed as adhesive, cohesive or mixed, but the text read does not say
  which mode each condition showed.
- **A different epoxy and cure.** The adhesive was an industrial epoxy post-cured at 60 °C, which is near the
  temperature where PLA softens. A hardware-store epoxy cured at room temperature may differ.
- **Print settings unknown.** The filament brand and Table 1's print settings were not read.

## What it suggests for this project [Proposed]

- Epoxy on printed PLA holds several MPa. The seams' estimated stresses are at most about 0.5 MPa from the air and
  about 1.4 MPa from the foam tape between bolts (agent's estimates, [D-033](../../DECISIONS.md)), so there is a
  margin of about four times or more.
- Wipe seam faces with isopropyl alcohol before gluing, and don't use acetone. Sanding is there to make the faces fit,
  not to make the bond stronger ([flange sheet](../../cad/sizing/flanges.md), "The corner pieces").

## For the owner to check

On the MDPI page, confirm:

1. the four strengths in the table above (Results section);
2. the adhesive (3M EC-9323) and the post-cure at 60 °C (Methods);
3. that the Conclusions do say acetone was highest.

## References worth following up

- Single-lap, joggle and wavy joints of FDM parts bonded with epoxy, *Journal of the Brazilian Society of Mechanical
  Sciences and Engineering*, 2024 (https://link.springer.com/article/10.1007/s40430-024-04995-8). Not read. From the
  search summary: the single-lap joint failed at the glue interface, and the joggle and wavy joints failed in the
  adhesive itself.

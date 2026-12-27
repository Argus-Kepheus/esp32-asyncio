# Roadmap

Planned refactorings and improvements for this repository, in the `roadmap/`
folder used at the root of every Argus Kepheus project repository
(maintainer direction, 2026-12-20).

## Rule

1. Write each planned refactoring or improvement down here, one file per item
   (`roadmap/<area>.md`), with what is to be done, why and the date it was added,
   and add a row to the table below.
2. Work on it through the normal commits on `main`.
3. Once it is resolved, delete the item and its row; Git history keeps what was
   done.

This folder does not authorize a change by itself.

## Planned items

| Item | Status |
| --- | --- |
| 1. [Check the 2026-12-27 changes in Wokwi](wokwi-check.md) | Planned for 2026-12-29, local PC; do first |
| 2. [Immediate LED response to the speed buttons](led-speed-response.md) | Planned for 2026-12-29, local PC |
| 3. [Recovery after an OLED failure](oled-failure-recovery.md) | Planned for 2026-12-29, local PC |
| 4. [Lighter OLED graph drawing](oled-graph-scroll.md) | Planned for 2026-12-29, local PC; measure first |
| 5. [True scrolling on the TFT console](tft-console-scroll.md) | Planned for 2026-12-29, local PC; check Wokwi support first |
| 6. [New circuit image and report update](report-refresh.md) | Planned for 2026-12-29, local PC; do last |
| [Fill in the GitHub "About" section](github-about.md) | Planned for 2026-12-29; remind the maintainer at the start of the session and teach the steps |
| [Evaluate a Chinese version of the documentation](chinese-documentation.md) | Low priority; review about every three months, next at the end of March 2027 |
| [Future work for the physical hardware phase](../docs/EN/technical-specification.md#17-future-work-physical-hardware-phase-out-of-scope-here) | Out of scope of the simulation; kept in the specification |

## Working on the 2026-12-29 items

- Run `git pull` first: `main` changed on 2026-12-27.
- Do them in the order above, one commit per item, and delete each item and its
  row in the commit that resolves it.
- When behavior changes, update the EN, PT and ES documents and their shared
  `content_revision` (see [`docs/README.md`](../docs/README.md)).
- Before each push, run the checks listed in
  [`tools/README.md`](../tools/README.md). The GitHub workflow stays manual
  (maintainer decision, 2026-12-27).

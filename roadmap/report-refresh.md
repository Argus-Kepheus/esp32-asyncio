# New circuit image and report update

- **Added:** 2026-12-27
- **Planned for:** 2026-12-29, on the maintainer's local PC
- **Files:** `report/figures/circuito-wokwi.png`, `report/relatorio.tex`,
  `report/relatorio.pdf`
- **Do this last**, after the program improvements, so the image and the text
  show the final state.

## Why

- The circuit image is old: its TFT still shows OLED1 (CPU) and OLED2 (RAM),
  now OLED0 and OLED1. The root `README.md` uses the same image.
- The report was updated on 2026-12-27, before the planned improvements and
  before the Wokwi check.

## What

1. Capture the running simulation in Wokwi, with both graphs and the TFT console
   filled, and replace the image under the same file name.
2. In `relatorio.tex`:
   - remove the note about the old capture in the "Circuito simulado" section;
   - replace the statement that the 2026-12-27 changes have not run in Wokwi with
     the date and result of the check;
   - for each improvement completed, remove it from "Melhorias planejadas" and
     describe the new behavior in its own section (LED response, OLED
     failure, graph drawing, TFT scrolling);
   - update `\RevisionDate` and `\RevisionCommit`, and the firmware file and
     hash if the local firmware changed.
3. Build with `report/build.ps1` and check the PDF pages.

## Done when

The image, the text and the PDF match the program in `main`, and all three are
pushed.

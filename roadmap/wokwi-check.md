# Check the 2026-12-27 changes in Wokwi

- **Added:** 2026-12-27
- **Planned for:** 2026-12-29, on the maintainer's local PC
- **Do this first**, before any program improvement.

## Why

The speed buttons, their pull-down resistors and the CPU graph log line were
renamed on 2026-12-27. The automated tests pass, but the program has not run in
Wokwi since then.

## What

1. Run `git pull` on the local PC.
2. If the project on wokwi.com is a separate copy, update `main.py`,
   `diagram.json` and `lib/generated_config.py` there **together**. With only
   some of them updated, the program may not start.
3. Start the simulation and check:
   - the program starts and all six blue LEDs blink;
   - GPIO 34 (key `a`) shortens the interval and GPIO 35 (key `s`) lengthens it;
   - the TFT and the serial console show `OLED0 (CPU graph) refreshed` and
     `OLED1 (RAM graph) refreshed`.

## Done when

All the points above are confirmed. Record the date and result in the report
(see [`report-refresh.md`](report-refresh.md)).

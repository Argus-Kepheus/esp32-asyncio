# Immediate LED response to the speed buttons

- **Added:** 2026-12-27
- **Planned for:** 2026-12-29, on the maintainer's local PC
- **Files:** `main.py` (`blink_led()`, `apply_blink_speed_step()`)

## Why

`blink_led()` reads its interval and then sleeps for all of it. A press on a
speed button changes `entry[1]`, but each LED only notices after its current
sleep ends. At the slowest step that is up to 4000 ms (500 ms x 2^3), so the
button seems not to work.

## What

Make each LED apply a new interval within about 50 ms. Suggested approach:
record when the LED last toggled (`ticks_ms()`), sleep in slices of at most
50 ms, and toggle once `ticks_diff()` reaches the current `entry[1]`. Never
sleep past the remaining time, so short intervals keep their accuracy.

## Constraints

- Keep one independent task per LED (specification sections 7.1 and 19.3).
- Keep the natural phase drift between LEDs, which TC-11 expects: restart each
  LED's period at its actual toggle time and do not synchronize the LEDs.
- If the slice length becomes a setting, put it in `config/runtime.json` and
  regenerate `lib/generated_config.py`; do not hard-code a second policy.

## Done when

- From the slowest step, a decrease-interval press takes effect without waiting
  for the old interval to finish.
- TC-08 (limits) and TC-11 (drift) still pass in Wokwi.

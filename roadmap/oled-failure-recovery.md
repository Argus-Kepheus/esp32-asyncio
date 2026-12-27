# Recovery after an OLED failure

- **Added:** 2026-12-27
- **Planned for:** 2026-12-29, on the maintainer's local PC
- **Files:** `main.py` (`draw_usage_graph()`, `create_oled_display()`,
  `update_cpu_graph()`, `update_ram_graph()`)

## Why

- If an I2C write raises `OSError` while running, the graph task that made it
  ends and does not return until the program restarts.
- The exception also skips `_bus_busy_end()`, so `bus_idle_led` can stay off
  until another display write finishes.
- An OLED missing at startup becomes `None` and is never looked for again.

## What

1. Call `_bus_busy_end()` in a `finally` block, in `draw_usage_graph()` and in
   `console_log()`.
2. Catch `OSError` around the OLED write, log it once per failure (not on every
   sample) and mark that display unavailable.
3. Retry at a low rate, for example every 5 s, by creating the display again:
   a panel that lost power needs its initialization sequence, not just a new
   `show()`.
4. Log the recovery and continue the graph.

Keep sampling while the display is away: `print_status()` uses the same CPU and
RAM percentages.

## Constraints

- Catch `OSError` only; programming errors must stay visible.
- An I2C scan or write to a faulty bus also blocks. Measure how long a failed
  retry takes before choosing the interval.
- The TFT is out of scope: its link is write-only, so a missing panel cannot be
  detected (specification section 19.4).

## Done when

- With a fake display that raises `OSError` and then works, the task survives,
  logs one failure and one recovery, and `bus_idle_led` returns to on.
- TC-06 passes in Wokwi: the other OLED, the TFT, the LEDs and the button keep
  working.
- Specification section 11 describes the new behavior in EN, PT and ES.

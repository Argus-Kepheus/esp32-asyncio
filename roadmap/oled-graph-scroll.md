# Lighter OLED graph drawing

- **Added:** 2026-12-27
- **Planned for:** 2026-12-29, on the maintainer's local PC
- **Files:** `main.py` (`draw_usage_graph()`)

## Why

Each graph clears its buffer and draws up to 128 columns again on every sample,
about four times per second per OLED. Only one column is new.

## Decision this changes

Specification section 9 records the full redraw as **intentional**: the OLEDs
are part of the load that the CPU graph shows. The maintainer asked for this
improvement on 2026-12-27. Update section 9 in the same change, and expect
lower CPU graph readings.

## What

1. **Measure first.** With a full history, time the drawing loop and `show()`
   separately with `ticks_us()`. `show()` still sends the whole buffer over
   I2C, so this item can only reduce the drawing part.
2. If the gain is worthwhile, shift the image with `scroll(-1, 0)`, clear the
   last column and draw the new bar there.
3. If it is not, delete this item and record the measurement in section 9.

## Watch for

- The "CPU" / "RAM" label is in the same buffer and would move with the image.
  Clear its area, redraw the bars behind it from the history, then draw the
  label again.
- While there are fewer than 128 samples, the graph grows from left to right.
  Start scrolling only when the history is full, to keep that look.

## Done when

- Before and after times are recorded.
- The graph looks the same as today in Wokwi, including the label.

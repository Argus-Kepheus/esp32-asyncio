# True scrolling on the TFT console

- **Added:** 2026-12-27
- **Planned for:** 2026-12-29, on the maintainer's local PC
- **Files:** `ili9341.py`, `main.py` (`console_log()`)

## Why

When the screen is full (40 lines of 8 pixels), new lines overwrite the oldest
ones from the top. New and old messages are mixed and the latest is hard to
find.

## What

Use the controller's vertical scrolling, so no old line is sent again:

1. Add the commands `VSCRDEF` (0x33) and `VSCRSADR` (0x37) to `ili9341.py`,
   with a small method for each.
2. Define all 320 rows as the scrolling area.
3. Fill the screen as today; once full, write the new line over the oldest one
   and move the start address by `CHAR_HEIGHT`, so the newest is at the bottom.

## Check first

Wokwi's page for this part does not say whether these commands are simulated
(<https://docs.wokwi.com/parts/wokwi-ili9341>, read on 2026-12-27). Try them
with a short script in `diagnostics/` style before changing `main.py`. Also
confirm the scroll direction with the current `MADCTL` value (0x48).

If Wokwi does not support them, stop and decide with the maintainer. Redrawing
all 40 lines per message would block the other tasks for longer; a cheaper
option is to keep the wrap and leave a blank line after the newest message.

## Done when

- After more than 40 messages, the newest line is at the bottom and the lines
  above it are in order.
- Every message still goes to the serial console.
- Specification section 19.4 ("no true scrolling") and the comments in `main.py`
  are updated.

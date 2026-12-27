# Fill in the GitHub "About" section

- **Added:** 2026-12-27
- **Planned for:** 2026-12-29, with the maintainer
- **Where:** repository settings on GitHub, not a file in this repository

## Instructions for the local agent

The maintainer asked to be **reminded** of this and **taught** how to do it.
At the start of the 2026-12-29 session, bring it up, then guide the maintainer
through the steps below, one at a time, in Portuguese. Let the maintainer do it;
do not change the settings for them unless they ask.

## Why

The description, website and topics were empty on 2026-12-27. GitHub search uses
the description and topics, so filling them in helps people find the project.
The session that improved the README could not change repository settings.

## Steps

1. Sign in to GitHub and open
   <https://github.com/Argus-Kepheus/esp32-asyncio>.
2. On the right side of the page, find **About** and click the gear icon next to
   it. On a narrow window, widen it if the section is not visible.
3. In **Description**, paste:

   ```text
   ESP32 MicroPython asyncio example: cooperative multitasking with LEDs, debounced buttons, two SSD1306 OLED displays (I2C) and an ILI9341 TFT (SPI). Runs in the Wokwi simulator.
   ```

4. In **Website**, paste:

   ```text
   https://wokwi.com/projects/471528241540407297
   ```

5. In **Topics**, add these, typing a space after each one:

   ```text
   esp32 micropython asyncio wokwi ssd1306 ili9341 oled-display tft-display i2c spi embedded-systems cooperative-multitasking iot python esp32-devkitc
   ```

6. Click **Save changes**.

## Alternative from the terminal

If the maintainer prefers it, with the GitHub CLI signed in to their account:

```text
gh repo edit Argus-Kepheus/esp32-asyncio --description "<text of step 3>" --homepage "<link of step 4>" --add-topic esp32,micropython,asyncio
```

Put all the topics of step 5 in `--add-topic`, separated by commas.

## Done when

The three fields appear on the repository page. This command shows them:

```text
gh repo view Argus-Kepheus/esp32-asyncio --json description,homepageUrl,repositoryTopics
```

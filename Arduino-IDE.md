# For update firmware with Arduino IDE:

To update a previous version, click on Electronic Cats SAM  Core for Arduino in Boards Manager, then click Update.

Note: The Electronic Cats Core requires Arduino IDE 1.6.7 or above (including 1.8.x).

1. Go to Arduino IDE>File>Preferences.
2. Click on the button next to the _Additional Boards Manager URLs_ field.
3. Add `https://electroniccats.github.io/Arduino_Boards_Index/package_electroniccats_index.json`.
4. Save preferences, then go to Arduino IDE>Tools>Board>Boards Manager.
5. Install the **Arduino SAMD Boards (32-bits ARM Cortex-M0+)** package. Use version 1.6.2 or higher.
6. Install the **Electronic Cats SAMD Boards Core** package.
7. Close Boards Manager, then go to Tools>Board>Electronic Cats SAMD (L)(C) Core for Arduino>Electronic Cats CatWAN USB Stick.
8. Plug in the board. The blink sketch should be running.
9. Select the correct port by clicking on Tools>Port.
11. You can now upload your own sketch.
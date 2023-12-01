# Using Arduino IDE

## For update firmware with Arduino IDE:

To update a previous version, click on Electronic Cats SAMD Core for Arduino in Boards Manager, then click Update.

Note: The Electronic Cats Core requires Arduino IDE 1.6.7 or above (including 1.8.x).

1. Go to Arduino IDE>File>Preferences.
2. Click on the button next to the _Additional Boards Manager URLs_ field.
3. Add `https://electroniccats.github.io/Arduino_Boards_Index/package_electroniccats_index.json`.
4. Save preferences, then go to Arduino IDE>Tools>Board>Boards Manager.
5. Install the **Arduino SAMD Boards (32-bits ARM Cortex-M0+)** package. Use version 1.6.2 or higher.
![image](https://github.com/ElectronicCats/CatWAN_USB_Stick/assets/44976441/d085f74a-2517-4bc0-abc5-6ad957ea217d)

6. Install the corresponding core according to the version of your board:
   * For CatWAN USB Stick SAMD version install the **Electronic Cats SAMD Boards Core** package.
![image](https://github.com/ElectronicCats/CatWAN_USB_Stick/assets/44976441/e2a912fc-4f6e-425a-9b8e-f564ee5021ff)


   * For CatWAN USB Stick RP2040 version install the **Electronic Cats Mbed OS RP2040 Boards Core** package.
![image](https://github.com/ElectronicCats/CatWAN_USB_Stick/assets/44976441/8fa82917-03b8-469f-b9ec-43251a804679)


7. Close Boards Manager, then go to Tools>Board>Electronic Cats SAMD (L)(C) Core for Arduino>Electronic Cats CatWAN USB Stick.
8. Plug in the board. The blink sketch should be running.
9. Select the correct port by clicking on Tools>Port.
11. You can now upload your own sketch.
# SAMD21 Hardware Variant

The SAMD21 variant pairs Microchip’s low-power ARM architecture with native USB capabilities, turning the stick into a highly predictable, hardware-level packet observer. 

The powerful SAMD21 microcontroller is responsible for carrying out all the processing and obtaining information from the RFM95W chip. Running at 48 MHz with native USB 2.1 support, this configuration provides 256 KB of Flash memory for programming and maintains complete compatibility with both the Arduino IDE and CircuitPython environment.

## Bootloader Mode

Use bootloader mode whent the board is not listed as a COM port.

1. Remove the protective enclosure.
2. Find the RESET button on the board 
3. **Double-tap** directly on the reset button. As soon as the double-tap gesture is registered successfully, the stick re-enumerates on your operating system as a standard Mass Storage Volume (USB Drive). 

4. Download the `.uf2` file compatiible with the SAMD21 variant from the [releases section](https://github.com/ElectronicCats/CatWAN_USB_Stick/releases). Compatible files are version 2.X.
5. Drag and drop it directly onto the virtual CatWAN disk drive window. The hardware will flash automatically and restart into its newly updated operation mode.

> [!Note] 
> To abandon bootloader operation and return the device to its normal user runtime execution, simply execute a **single press** on the same reset button.

## Deploy customized firmware

Same as with the RP2040 variant, it is required to install the Arduino IDE and the corresponding libraries. The main differences in this process lie in the installation and selection of the correct board package.

1. Install Arduino IDE, refer to the official documentation: [Download and install Arduino IDE
](https://support.arduino.cc/hc/en-us/articles/360019833020-Download-and-install-Arduino-IDE)

2. Open Arduino IDE.

3. Navigate to **File > Preferences** within the Arduino IDE menu loop.

4. Locate the **Additional Boards Manager URLs** input row and click the adjacent window button.

5. Append the following structural JSON URLs to the configuration dialog box:

   ```bash 
   https://electroniccats.github.io/Arduino_Boards_Index/package_electroniccats_index.json
   ```

6. Save the changes.

7. Navigate to  **Tools > Board > Boards Manager**.

8. Inside the **Boards Manager**, type "Arduino SAMD Boards (32-bits ARM Cortex-M0+)" into the search bar.

9. Find the package maintained by **Arduino** and select **Install**.

10. Inside the **Boards Manager**, type "Electronic Cats" into the search bar.

11.  Find the "**Electronic Cats SAMD Boards**" package maintained by **Electronic Cats** and select **Install**.

<img width=35% src="https://github.com/user-attachments/assets/0b8f67f6-caaf-4e75-8270-4f98fef4ff5e" />

12. Exit the manager. Direct your board configuration pointer by clicking **Tools > Board > Electronic Cats SAMD Boards > Electronic Cats CatWAN USB Stick**.

13. Select the correct port under **Tools > Port**.

Now the board is ready. Continue with the libraries installation: [**CatWAN USB Stick - Library Installation**](https://github.com/ElectronicCats/CatWAN_USB_Stick/wiki/3.-Set-up-CatWAN-USB-Stick#library-installation).

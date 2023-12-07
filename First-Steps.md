Before starting to use our CatWAN USB Stick, you only need to install the core for your board and some libraries.

# Downloading and installing Arduino IDE

Click [here](https://support.arduino.cc/hc/en-us/articles/360019833020-Download-and-install-Arduino-IDE) to read the “Download and install Arduino IDE” article.

After installing the Arduino IDE you should see the next window.

<a>
 <p align="center">
  <img src="https://user-images.githubusercontent.com/107638696/216461501-4e53cdaa-5579-4f11-9d7f-d41db0e1a244.png" height="600" />
 </p>
</a>

After installing the Arduino IDE, it will be required to install the libraries needed to start with the CatWAN Arduino LoRa Shield.


# Installing CatWAN USB Stick Cores

To update a previous version, click on Electronic Cats SAMD Core for Arduino in Boards Manager, then click Update.

Note: The Electronic Cats Core requires Arduino IDE 1.6.7 or above (including 1.8.x).

To use the Electronic Cats boards it is necessary to add the Electronic Cats boards reference to your Arduino IDE
1. Go to Arduino IDE>File>Preferences.
2. Click on the button next to the _Additional Boards Manager URLs_ field.
3. Add `https://electroniccats.github.io/Arduino_Boards_Index/package_electroniccats_index.json`.
4. Save preferences, then go to Arduino IDE>Tools>Board>Boards Manager.
 
## For SAMD21 version
1. Install the **Arduino SAMD Boards (32-bits ARM Cortex-M0+)** package. Use version the latest version.
<a>
 <p align="center">
  <img src="https://github.com/ElectronicCats/CatWAN_USB_Stick/assets/44976441/dc4a5985-e33a-47c2-b807-4523f4c56f2e" width="70%"/>
 </p>
</a>

2. Install the latest version of the **Electronic Cats SAMD Boards** package.

<a>
 <p align="center">
  <img src="https://github.com/ElectronicCats/CatWAN_USB_Stick/assets/44976441/4f756f2a-4906-4de5-9b81-fe099b38ac95" width="70%"/>
 </p>
</a>

3. Close Boards Manager, then go to Tools>Board>Electronic Cats SAMD (L)(C) Core for Arduino>Electronic Cats CatWAN USB Stick.

<a>
 <p align="center">
  <img src="https://github.com/ElectronicCats/CatWAN_USB_Stick/assets/44976441/4189886d-05b1-4c07-aeb5-339026f5b033" width="80%"/>
 </p>
</a>

4. Plug in the board. The blink sketch should be running.

5. Select the correct port by clicking on Tools>Port.

6. You can now upload your own sketch.

## For RP2040 version
1. Install the **Arduino Mbed OS RP2040 Boards** package. Use the latest version.
<a>
 <p align="center">
  <img src="https://github.com/ElectronicCats/CatWAN_USB_Stick/assets/44976441/c9dc1de5-661b-444c-9994-64b5fa336a3e" width="70%"/>
 </p>
</a>

2. Install the latest version of the **Electronic Cats Mbed OS RP2040 Boards** package.
<a>
 <p align="center">
  <img src="https://github.com/ElectronicCats/CatWAN_USB_Stick/assets/44976441/2046a320-f166-4785-a5db-26233b572d24" width="70%"/>
 </p>
</a>

3. Close Boards Manager, then go to Tools>Board>Electronic Cats Mbed OS RP2040 Boards>Electronic Cats CatWAN USB Stick 2040.
<a>
 <p align="center">
  <img src="https://github.com/ElectronicCats/CatWAN_USB_Stick/assets/44976441/981e4b4b-fa30-44ad-93aa-4feff4b8fa47" width="80%"/>
 </p>
</a>

4. Plug in the board. The blink sketch should be running.

5. Select the correct port by clicking on Tools>Port.

6. You can now upload your own sketch.

# Installing LoRa library

To do this, it is necessary to move your mouse to the menu and select “_Sketch_”, select “_Include Library_” from the list, and click on “_Manage Libraries_”.

<a>
 <p align="center">
  <img src="https://user-images.githubusercontent.com/40640735/217382478-458c47f1-1b9a-4551-8ed2-8d8387a30f3f.png" height="500" />
 </p>
</a>


A new window will open; write “**LoRa**”.

<a>
 <p align="center">
  <img src="https://github.com/ElectronicCats/CatWANShield/assets/44976441/c49e102a-2f19-4b4e-ad6f-5f02fb155179" height="400" />
 </p>
</a>


The library you must look for is the one from “_by Sandeep Mistry_”, as in the following image.

<a>
 <p align="center">
  <img src="https://github.com/ElectronicCats/CatWANShield/assets/44976441/eac58008-01c8-45d2-a0c7-2183f92c910b" height="100" />
 </p>
</a>

After finding the library, it is necessary to press the button “_**Install**_”. 

# Installing LoRaWAN library

Download the latest version of the library from the repository: [Arduino LoRaWAN Library](https://github.com/mcci-catena/arduino-lorawan)

<p align="center">
    <img src="https://github.com/ElectronicCats/CatWAN_USB_Stick/assets/44976441/bb851572-c51b-4301-af57-a146653f5a45" width="85%">
</p>

Once you download the library go to Arduino IDE-> Sketch-> Include Library-> Add .ZIP Library...
<p align="center">
    <img src="https://github.com/ElectronicCats/CatWAN_USB_Stick/assets/44976441/f681c2df-15a5-484b-b5ff-0daced0c5ae1" width="50%">
</p>

Select the downloaded file and finish the process, once this process is finished the library will be installed.

# Installing Arduino-SerialCommand
Download the latest version of the library from the repository: [Arduino-SerialCommand](https://github.com/kroimon/Arduino-SerialCommand)
<p align="center">
    <img src="https://github.com/ElectronicCats/CatWAN_USB_Stick/assets/44976441/3662c312-1ec4-40db-9f1e-3d17e15219bd" width="85%">
</p>

Once you download the library go to Arduino IDE-> Sketch-> Include Library-> Add .ZIP Library...
<p align="center">
    <img src="https://github.com/ElectronicCats/CatWAN_USB_Stick/assets/44976441/f681c2df-15a5-484b-b5ff-0daced0c5ae1" width="50%">
</p>

Select the downloaded file and finish the process, once this process is finished the library will be installed.



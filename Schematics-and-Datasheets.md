# Schematics
The CatWAN USB Stick comes equipped with a special firmware image, transforming it into a versatile LoRa sniffer. It enables you to effortlessly capture data exchanges in LoRa networks, supporting packet modes like LoRa® package mode or LoRaWAN™ Class A, B, and C. While the firmware is currently open source, allowing you to find it in our repository alongside the schematic, the device is also easily reprogrammable through Arduino IDE and its USB port or via a J-Link, ATMEL-ICE, or a DIY SWD programmer.

This device features a SAMD21 ARM Cortex microcontroller at 48Mhz with native USB 2.1, boasting 256Kb for programming and compatibility with Arduino and Circuit Python.

## SAMD21 Version

<p align="center">
    <img src="https://github.com/ElectronicCats/CatWAN_USB_Stick/assets/44976441/f25e1314-8031-4bf8-a729-8e9f34a6458f" width="100%">
    <br><strong>SAMD21 version Schematic</strong>
</p>

### SAMD21 Microcontroller:
The powerful SAMD21 microcontroller is responsible for carrying out all the processing and obtaining the information obtained from the RFM95W chip.

<p align="center">
    <img src="https://github.com/ElectronicCats/CatWAN_USB_Stick/assets/44976441/86b92461-4b89-4c8e-a1bd-7321de4dd469" width="40%">
    <br><strong>SAMD21 Microcontroller</strong>
</p>


### Radio Frequency chip (RFM95W):
The heart of the CatWAN USB Stick is the RFM95W chip, a radio frequency (RF) module specifically designed for long-range communication applications, commonly found in systems based on LoRa technology.

<p align="center">
    <img src="https://github.com/ElectronicCats/CatWANShield/assets/44976441/24af425f-1acd-4ccb-becc-37a798a1a18c" width="80%">
    <br><strong>RFM95W Radio Frequency chip</strong>
</p>

## LEDs indicators:


<p align="center">
    <img src="https://github.com/ElectronicCats/CatWAN_USB_Stick/assets/44976441/81dfda85-9023-482c-b234-c96759102258" width="30%">
    <br><strong>LEDs indicators</strong>
</p>

## Power Supply Stage:

The shield includes a dedicated power supply stage, optimizing the energy requirements for efficient operation. This stage is designed to provide stable power, contributing to the overall reliability of the LoRa communication.

<p align="center">
    <img src="https://github.com/ElectronicCats/CatWANShield/assets/44976441/2fab9490-a152-4324-873e-aec2879dab7c" width="70%">
    <br><strong>Power Supply Stage</strong>
</p>



## RP2040 Version

### RP2040 Microcontroller:
The RP2040 is also a powerful microcontroller that is responsible for carrying out all the processing and obtaining the information obtained from the RFM95W chip.

<p align="center">
    <img src="https://github.com/ElectronicCats/CatWAN_USB_Stick/assets/44976441/9e018fe1-2cfb-4838-99ec-9a1b777a677d" width="40%">
    <br><strong>SAMD21 Microcontroller</strong>
</p>

### Radio Frequency chip (RFM95W):
The heart of the CatWAN USB Stick is the RFM95W chip, a radio frequency (RF) module specifically designed for long-range communication applications, commonly found in systems based on LoRa technology.

<p align="center">
    <img src="https://github.com/ElectronicCats/CatWANShield/assets/44976441/24af425f-1acd-4ccb-becc-37a798a1a18c" width="80%">
    <br><strong>RFM95W Radio Frequency chip</strong>
</p>

## LEDs indicators:


<p align="center">
    <img src="https://github.com/ElectronicCats/CatWANShield/assets/44976441/8c6eccd6-f563-499a-aa15-68450877c6f1" width="70%">
    <br><strong>Level Shifter</strong>
</p>


## Power Supply Stage:

The shield includes a dedicated power supply stage, optimizing the energy requirements for efficient operation. This stage is designed to provide stable power, contributing to the overall reliability of the LoRa communication.

<p align="center">
    <img src="https://github.com/ElectronicCats/CatWANShield/assets/44976441/2fab9490-a152-4324-873e-aec2879dab7c" width="70%">
    <br><strong>Power Supply Stage</strong>
</p>



# Datasheets

## SAMD21 Datasheet
[Download SAMD21 Datasheet](https://ww1.microchip.com/downloads/aemDocuments/documents/MCU32/ProductDocuments/DataSheets/SAM-D21-DA1-Family-Data-Sheet-DS40001882H.pdf)

## RP2040 Datasheet
[Download RP2040 Datasheet](https://datasheets.raspberrypi.com/rp2040/rp2040-datasheet.pdf)

## Radio Frequency chip (RFM95W) Datasheet
[Download Datasheet](https://cdn.sparkfun.com/assets/learn_tutorials/8/0/4/RFM95_96_97_98W.pdf)

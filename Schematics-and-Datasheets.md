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
    <img src="https://github.com/ElectronicCats/CatWAN_USB_Stick/assets/44976441/917dd005-4487-4f1f-9c3c-6c7de27d48ba" width="70%">
    <br><strong>Power Supply Stage</strong>
</p>

## RP2040 Version

### RP2040 Microcontroller:
The RP2040 is also a powerful microcontroller that is responsible for carrying out all the processing and obtaining the information obtained from the RFM95W chip.

<p align="center">
    <img src="https://github.com/ElectronicCats/CatWAN_USB_Stick/assets/44976441/353ea464-bfa8-4344-844e-77d4e30da63a" width="40%">
    <br><strong>SAMD21 Microcontroller</strong>
</p>


### Radio Frequency chip (RFM95W):
The heart of the CatWAN USB Stick is the RFM95W chip, a radio frequency (RF) module specifically designed for long-range communication applications, commonly found in systems based on LoRa technology.

<p align="center">
    <img src="https://github.com/ElectronicCats/CatWAN_USB_Stick/assets/44976441/97a667e5-fe4f-4b3e-ad94-da9bb4857d0c" width="80%">
    <br><strong>RFM95W Radio Frequency chip</strong>
</p>



## LEDs indicators:

<p align="center">
    <img src="https://github.com/ElectronicCats/CatWAN_USB_Stick/assets/44976441/117fc9ad-e8b8-474d-937e-a45b6ba37dbc" width="70%">
    <br><strong>LEDs indicators</strong>
</p>


## Power Supply Stage:

The shield includes a dedicated power supply stage, optimizing the energy requirements for efficient operation. This stage is designed to provide stable power, contributing to the overall reliability of the LoRa communication.

<p align="center">
    <img src="https://github.com/ElectronicCats/CatWAN_USB_Stick/assets/44976441/2bd3fef8-e411-4161-a87b-2786711bb081" width="50%">
    <br><strong>Power Supply Stage</strong>
</p>

## Flash memory

<p align="center">
    <img src="https://github.com/ElectronicCats/CatWAN_USB_Stick/assets/44976441/1ab840a0-8ef5-4f3f-85f8-9dd22794f4f6" width="50%">
    <br><strong>Flash memory</strong>
</p>

# Datasheets

## SAMD21 Datasheet
[Download SAMD21 Datasheet](https://ww1.microchip.com/downloads/aemDocuments/documents/MCU32/ProductDocuments/DataSheets/SAM-D21-DA1-Family-Data-Sheet-DS40001882H.pdf)

## RP2040 Datasheet
[Download RP2040 Datasheet](https://datasheets.raspberrypi.com/rp2040/rp2040-datasheet.pdf)

## Radio Frequency chip (RFM95W) Datasheet
[Download Datasheet](https://cdn.sparkfun.com/assets/learn_tutorials/8/0/4/RFM95_96_97_98W.pdf)

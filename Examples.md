Catwan Arduino LoRa Shield supports LoRa and LoRaWAN technologies. In the following section, we will explore how to utilize each of these technologies with different examples.

For the following examples, we will use two CatWAN USB Sticks, one to send information and the other to sniff it.

<div align="center">
   <table>
        <tr>
           <td><img src="https://github.com/ElectronicCats/CatWANShield/assets/44976441/639792f4-facc-4369-91e2-9b4c5dc6a7dc" alt="Imagen 0" height= 350>  
               <div align="center"><sup><sub>CatWAN USB Stick SAMD21 915 MHz version</sub></sup></div>
            </td>
            <td><img src="https://github.com/ElectronicCats/CatWANShield/assets/44976441/639792f4-facc-4369-91e2-9b4c5dc6a7dc" alt="Imagen 1" height=350>  
               <div align="center"><sup><sub>CatWAN USB Stick RP2040 915 MHz version</sub></sup></div>
            </td>
        </tr>
   </table>
</div>

Remember that to use this module you need to have the "_LoRa library by Sandeep Mistry_" installed. If you have not installed it yet, check the section: [Install the Library](https://github.com/ElectronicCats/CatWANShield/wiki/First-Steps#install-the-library).

# Using LoRa

The LoRa technology, on its own, is ideal for applications that require long-range communication and low energy consumption. Its main uses include sending and receiving information over considerable distances, as well as remote control.

In the LoRa examples, we will show seamless communication between two boards using LoRa technology. To achieve this we will need two CatWAN USB Sticks that have LoRa technology.

In this case, we will use a CatWAN USB Stick RP2040 version and a CatWAN USB Stick SAMD version.


## Example Device-to-device communication

For this first example, we will use the basic examples from the repository, for the examples from the CatWAN USB Stick SAMD version you can find them in the [LoRa examples folder](https://github.com/ElectronicCats/CatWAN_USB_Stick/tree/master/Fw/LoRa_PHY).

In the case of using a CatWAN USB Stick RP2040 version, you must download the examples directly from the [Latest Release](https://github.com/ElectronicCats/CatWAN_USB_Stick/releases/tag/v3.0)

So, we will upload the "[LoRaReceiver example code](https://github.com/ElectronicCats/CatWAN_USB_Stick/tree/master/Fw/LoRa_PHY/LoRaReceiver)" to our CatWAN USB Stick SAMD version.

Then, we will upload the "[lorasender.uf2](https://github.com/ElectronicCats/CatWAN_USB_Stick/releases/download/v3.0/lorasender.uf2)" to our CatWAN USB Stick RP2040 version.

<p align="center">
    <img src="https://github.com/ElectronicCats/CatWAN_USB_Stick/assets/44976441/134830a3-0e72-4e5e-b4f7-f53e9217c487" width="60%">
    <br><strong>CatWAN USB Stick RP2040 Release</strong>
</p>

After this, our boards should start communicating and now we will be able to see the values we receive through the serial port:

<p align="center">
    <img src="https://github.com/ElectronicCats/CatWAN_USB_Stick/assets/44976441/cb170d00-bbd4-4b95-80ab-a11cf3124ee7" width="60%">
    <br><strong>Serial Output</strong>
</p>

# Using LoRaWAN

For the following examples, we will use only a CatWAN Arduino LoRa Shield and an Arduino UNO R4 WiFi
<p align="center">
    <img src="https://github.com/ElectronicCats/CatWANShield/assets/44976441/64db546f-d8b2-4ba0-8793-94cda0bf51e7" width="80%">
    <br><strong>Using a CatWAN Arduino LoRa Shield + Arduino UNO R4 WiFi</strong>
</p>

## LoRaWAN with ABP Class C using the Beelan LoRaWAN library

For this example, we will use the "**class-C-ABP**" example from the Beelan LoRaWAN library, which you can find by going to Arduino IDE->Examples->Beelan LoRaWAN->class-C-ABP.

<p align="center">
    <img src="https://github.com/ElectronicCats/CatWANShield/assets/44976441/43ccf27d-7390-48cb-b5da-adc72286611c" width="60%">
    <br><strong>Finding the class-C-ABP example</strong>
</p>


Before continuing, in order to carry it out you need to have an end device configured. In our case, we use [TTN](https://www.thethingsnetwork.org) for this application and configure an ABP Class C device.

Once you configured your end device, you should look for:
* DevAddr
* NwkSKey
* AppSKey

These are essential data to configure the device and then replace the values in the example code.

<p align="center">
    <img src="https://github.com/ElectronicCats/CatWANShield/assets/44976441/2922c626-0f6a-4d63-a5d7-1a8d5332a0b7" width="60%">
    <br><strong>Configuring our device</strong>
</p>

As Beelan is a general-purpose library, we must modify the pins so that the Arduino UNO R4 WiFi communicates correctly with the CatWAN Arduino LoRa Shield. For this, you have to look for the section of code where it is declared "const sRFM_pins RFM_pins".

<p align="center">
    <img src="https://github.com/ElectronicCats/CatWANShield/assets/44976441/b5c4a14c-334e-4c02-a538-527f85eeb2e3" width="30%">
    <br><strong>Setting the data pins</strong>
</p>

Now, when we open the serial port we can see that we are sending data.

<p align="center">
    <img src="https://github.com/ElectronicCats/CatWANShield/assets/44976441/f3829137-ff79-41ed-a53d-234c2c532559" width="80%">
    <br><strong>Serial output</strong>
</p>

To verify that your board is configured correctly and that it now transmits through LoRaWAN, we will check in the LoRaWAN device manager (in our case TTN) that the information is received correctly.


<p align="center">
    <img src="https://github.com/ElectronicCats/CatWANShield/assets/44976441/d3060365-6e4b-4115-b132-14c7c92cac29" width="150%">
    <br><strong>Data Received</strong>
</p>



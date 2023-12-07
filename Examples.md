CatWAN Arduino LoRa Shield supports LoRa and LoRaWAN technologies. In the following section, we will explore how to utilize each of these technologies with different examples.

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

Remember that to use your CatWAN USB Stick you need to have different libraries installed. If you have not installed it yet, check the section: [Install the Libraries](https://github.com/ElectronicCats/CatWAN_USB_Stick/wiki/First-Steps#installing-lora-library).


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



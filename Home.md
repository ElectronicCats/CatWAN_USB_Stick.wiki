# CatWAN USB Stick

<p align=center>
    <img src="https://github.com/ElectronicCats/CatWAN_USB_Stick/assets/44976441/51508bc4-9d92-4624-85f6-da037400540e" width="85%">
</p>

<p align=center>
    <a href="https://electroniccats.com/store/catwan-usb-stick">
        <img src="https://github.com/ElectronicCats/flipper-shields/assets/44976441/0c617467-052b-4ab1-a3b9-ba36e1f55a91" width="200" height="104" />
    </a>
</p>

The **CatWAN USB Stick** is an outstanding open-source tool designed to unlock the power of seamless LoRa troubleshooting and development. It transforms into your go-to debugging companion, offering a unique blend of versatility and non-intrusiveness. Additionally, it serves as your **hardware-level probe**, **logic analyzer**, **oscilloscope**, and **JTAG**, all packed into one sleek, highly portable package.

CatWAN USB Stick features utilize its advanced radio capabilities to effortlessly monitor LoRaWAN data packages and analyze traffic between multiple LoRa radio nodes. Experience the convenience of non-intrusive debugging, allowing your software or hardware system to operate seamlessly as if the stick is not even there. You can integrate it into your current workflow without needing to alter your existing communication software—simply plug it in and gain unparalleled insights.

## Key Features

* **Universal Compatibility:** Works seamlessly with any PC, Raspberry Pi, BeagleBone, or even a smartphone or tablet.
* **LoRa & LoRaWAN Support:** Supports standard packet mode LoRa® as well as LoRaWAN™ Class A, B, and C configurations.
* **Network Ready:** Compatible with The Things Network (TTN) and other standard LoRaWAN networks.
* **Visual Feedback:** Built-in RX LED acts as a reception indicator and remains fully user-programmable.
* **Easy Reprogramming:** Fully open-source hardware, completely compatible with Arduino IDE and CircuitPython.
* **Advanced Monitoring:** Works natively with standard packet sniffing utilities and the dedicated *LoRa Sniffer* App.

## Product variants

4 variants of the CatWAN USB Stick are available. Select the appropriate frequency band based on the regulations accepted in your region:

| Microcontroller | Frequency Band |
| --------------- | -------------- |
| **SAMD21**      | 915 MHz        |
| **SAMD21**      | 868 MHz        |
| **RP2040**      | 915 MHz        |
| **RP2040**      | 868 MHz        |

> [!Important] 
> For more information about which frequency band you should use, visit [Understanding LoRaWAN Frequencies](https://wifivitae.com/2021/06/29/lorawan-freq/).

## Technical Specs

<table>
  <thead>
    <tr>
      <th colspan="4">Board</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Name</td>
      <td colspan="3">CatWAN USB Stick</td>
    </tr>
    <tr>
      <td colspan="4"><b>Microcontroller Variants</b></td>
    </tr>
    <tr>
      <td>SAMD21 Variant</td>
      <td colspan="3"><a href="https://ww1.microchip.com/downloads/aemDocuments/documents/MCU32/ProductDocuments/DataSheets/SAM-D21-DA1-Family-Data-Sheet-DS40001882H.pdf">Microchip SAMD21 (ARM Cortex-M0+)</td>
    </tr>
    <tr>
      <td>RP2040 Variant</td>
      <td colspan="3"><a href="https://datasheets.raspberrypi.com/rp2040/rp2040-datasheet.pdf">Raspberry Pi RP2040 (Dual ARM Cortex-M0+)</td>
    </tr>
    <tr>
      <td colspan="4"><b>USB Connector</b></td>
    </tr>
    <tr>
      <td>Type</td>
      <td colspan="3">USB-A (USB 2.1 Connectivity)</td>
    </tr>
    <tr>
      <td colspan="4"><b>Connectivity & Radio Performance</b></td>
    </tr>
    <tr>
      <td>LoRa Module</td>
      <td colspan="3"><a href="https://cdn.sparkfun.com/assets/learn_tutorials/8/0/4/RFM95_96_97_98W.pdf">RFM95 / RFM95W-868S2</td>
    </tr>
    <tr>
      <td>Supported Bands</td>
      <td colspan="3">868 MHz / 915 MHz (Depending on version selected)</td>
    </tr>
    <tr>
      <td>Receiver Sensitivity</td>
      <td colspan="3">Down to -146 dBm</td>
    </tr>
    <tr>
      <td>TX Power</td>
      <td colspan="3">Adjustable up to +18.5 dBm</td>
    </tr>
    <tr>
      <td>Estimated Range</td>
      <td colspan="3">Up to 15 km (Suburban) / Up to 5 km (Urban areas)</td>
    </tr>
    <tr>
      <td>Interface</td>
      <td colspan="3">None (Uses Serial over USB only)</td>
    </tr>
    <tr>
      <td colspan="4"><b>Electrical Characteristics</b></td>
    </tr>
    <tr>
      <td>Power Consumption</td>
      <td colspan="3">140 mA (Typical TX) / 20 mA (Idle with Power LED)</td>
    </tr>
    <tr>
      <td colspan="4"><b>Clock Speed</b></td>
    </tr>
    <tr>
      <td>SAMD21</td>
      <td colspan="3">48 MHz</td>
    </tr>
    <tr>
      <td>RP2040</td>
      <td colspan="3">Up to 133 MHz</td>
    </tr>
    <tr>
      <td colspan="4"><b>Memory</b></td>
    </tr>
    <tr>
      <td>SAMD21 Flash / RAM</td>
      <td colspan="3">256 KB Flash / 32 KB SRAM</td>
    </tr>
    <tr>
      <td>RP2040 Flash / RAM</td>
      <td colspan="3">External Flash (16MB) / 264 KB SRAM</td>
    </tr>
  </tbody>
</table>

## Downloadable Resources

<table>
  <thead>
    <tr>
      <td style="padding-right: 20px;"><a href="https://github.com/ElectronicCats/CatWAN_USB_Stick/tree/master/Hw"><b>CAD Files</b></a></td>
    </tr>
  </thead>
</table>
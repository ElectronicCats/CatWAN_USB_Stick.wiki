# Working with CircuitPython

>[!Important]
> This procedure is only compatible with SAMD CatWAN USB Stick variants.

**CircuitPython** is an open-source Python implementation designed to simplify experimentation and development on small microcontroller modules. It mounts onto your desktop environment directly as a virtual flash drive, eliminating the need for compiler setups or localized IDE installations for fast prototyping workflows.

## Direct Firmware Installation
You can easily pick up a pre-compiled, stable binary image built explicitly for your needs straight from the official engineering repository:

- [**Download CircuitPython Release Binaries**](https://github.com/adafruit/circuitpython/releases)

>[!Note]
> It is recommended to use a stable version of CircuitPython

## CircuitPython manual compilation

If you prefer to assemble a customized CircuitPython core binary targeting the CatWAN USB Stick architecture from scratch, follow the instructions below.

Requirements:
- Python
- Git
- Make

1. Open a new terminal console.

2. Navigate to the path where the files will be saved.

3. Pull the Environment Repositories

```bash
git clone https://github.com/adafruit/circuitpython.git 
# Note: No needed if you have downloaded the release

cd circuitpython
git submodule sync
git submodule update --init --recursive
```

4. Compile Cross-Platform prerequisites

```bash
make -C mpy-cross
```

1. Initialize the Target Board Build Sequence
Navigate into the structural architecture folder and build the specific board configuration:

```bash
cd ports/atmel-samd
make BOARD=catwan_usbstick
```

> [!Note]
> **Optional**: To compile a native internationalized language translation version (e.g., Spanish), inject the language string argument directly into your compiler call:
>
>```bash
>make BOARD=catwan_usbstick TRANSLATION=es
>```

6. Upon a successful build cycle, the terminal output will confirm compilation targets:

```bash
Wrote 485888 bytes to catwan_usbstick/firmware.uf2.
```

7. Double-tap the reset button on the PCB to set the board in boo

8. Copy the newly generated file manually onto your device volume structure:

```bash
cp build-catwan_usbstick/firmware.uf2 /media/yourname/CATWAN
```

> [!NOTE]
> If your changes involve file inclusion modifications or adjustments to `QSTR` global constant mappings, always run `make clean BOARD=catwan_usbstick` before initiating a fresh compilation step[cite: 4].

### CircuitPython examples

#### LoRa example communication

Necessary libraries:

- [Adafruit CircuitPython RFM9x](https://github.com/adafruit/Adafruit_CircuitPython_RFM9x)
- [Adafruit CircuitPython BusDevice](https://github.com/adafruit/Adafruit_CircuitPython_BusDevice)

```bash
# Simple demo of sending and receiving data with the RFM95 LoRa radio.
# Author: Tony DiCola
import board
import busio
import digitalio
 
import adafruit_rfm9x
 
# Define radio parameters.
RADIO_FREQ_MHZ   = 915.0  # Frequency of the radio in Mhz. Must match your
                          # module! Can be a value like 915.0, 433.0, etc.
 
# Define pins connected to the chip, use these if wiring up the breakout according to the guide:

CS    = digitalio.DigitalInOut(board.RFM9X_CS)
RESET = digitalio.DigitalInOut(board.RFM9X_RST)
 
# Initialize SPI bus.
spi = busio.SPI(board.SCK, MOSI=board.MOSI, MISO=board.MISO)
 
# Initialze RFM radio
rfm9x = adafruit_rfm9x.RFM9x(spi, CS, RESET, RADIO_FREQ_MHZ)
 
# Note that the radio is configured in LoRa mode so you can't control sync
# word, encryption, frequency deviation, or other settings!
 
# You can however adjust the transmit power (in dB).  The default is 13 dB but
# high power radios like the RFM95 can go up to 23 dB:
rfm9x.tx_power = 23
 
# Send a packet.  Note you can only send a packet up to 252 bytes in length.
# This is a limitation of the radio packet size, so if you need to send larger
# amounts of data you will need to break it into smaller send calls.  Each send
# call will wait for the previous one to finish before continuing.
rfm9x.send('Hello world!\r\n')
print('Sent hello world message!')
 
# Wait to receive packets.  Note that this library can't receive data at a fast
# rate, in fact it can only receive and process one 252 byte packet at a time.
# This means you should only use this for low bandwidth scenarios, like sending
# and receiving a single message at a time.
print('Waiting for packets...')
while True:
    packet = rfm9x.receive()
    # Optionally change the receive timeout from its default of 0.5 seconds:
    #packet = rfm9x.receive(timeout_s=5.0)
    # If no packet was received during the timeout then None is returned.
    if packet is None:
        print('Received nothing! Listening again...')
    else:
        # Received a packet!
        # Print out the raw bytes of the packet:
        print('Received (raw bytes): {0}'.format(packet))
        # And decode to ASCII text and print it too.  Note that you always
        # receive raw bytes and need to convert to a text format like ASCII
        # if you intend to do string processing on your data.  Make sure the
        # sending side is sending ASCII data before you try to decode!
        packet_text = str(packet, 'ascii')
        print('Received (ASCII): {0}'.format(packet_text))
        # Also read the RSSI (signal strength) of the last received message and
        # print it.
        rssi = rfm9x.rssi
        print('Received signal strength: {0} dB'.format(rssi))

```

Based on the tutorial of [**adafruit**](https://learn.adafruit.com/building-circuitpython/build-circuitpython).

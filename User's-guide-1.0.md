## General Description

![image](https://github.com/SequentMicrosystems/16inpind-rpi/assets/63238534/884d7b9e-628e-487d-a3ee-6542a9c98b30)

The 16 - INPUTS card is a stackable expansion card for Raspberry Pi. It is compatible with all Raspberry Pi
versions from Zero to 5. It offers a compact and inexpensive solution for adding up to 128 universal
inputs to your Raspberry Pi project. Optically isolated inputs can process signals from 3V to 24V, or from
120 V to 240V, AC or DC.

Pluggable connectors make the card easy to use when multiple cards are stacked up.

Each input has a corresponding LED installed on the long side of the card which turns on when the input
is activated. A LED also shows when power is applied to the board. A pushbutton permits the user to
issue a command to Raspberry Pi or to shut it down (a script is required for the desired application).

The card has also an RS485 driver which can communicate with other industrial equipment using the
MODBUS protocol.

Mechanically, the 16 - INPUTS card adheres to the Sequent Microsystems Modular Industrial format. It
can be installed in the free 3D printable stackable enclosure. All the cards in this format have the same
mechanical specifications.


## Features

- Eight universal optically-isolated inputs
- Read 3V-24V AC/DC signals
- Eight layer stackable to 128 inputs
- LED Indicators on each group of 8 inputs
- Pluggable connectors ( 26 - 16AWG wires) on all inputs
- RS485 Port with TVS protection
- Command Line, Node-RED and Python Drivers

Up to eight cards can be stacked on top of one Raspberry Pi. The 16 - INPUTS cards share a serial I2C bus
using only two of the Raspberry Pi’s GPIO pins to manage all eight cards. This feature leaves the
remaining 24 GPIOs available for the user.


## What's in Your Kit

1. 16 - INPUTS card for Raspberry Pi

![image](https://github.com/SequentMicrosystems/16inpind-rpi/assets/63238534/64d62970-67de-45cd-80e5-137fd2ff4aa6)

2. Mounting hardware

    - Four M2.5x18mm male-female brass standoffs
    - Four M2.5x5mm brass screws
    - Four M2.5 brass nuts

![image](https://github.com/SequentMicrosystems/16inpind-rpi/assets/63238534/811753a4-f81c-4045-8248-c2ce16dab4f7)

3. Two jumpers.

![image](https://github.com/SequentMicrosystems/16inpind-rpi/assets/63238534/ce8726c6-d284-423a-962d-2cbcbabe24fe)

> You do not need the jumpers when using only one card. See STACK LEVEL JUMPERS section if you plan to use multiple cards

4. All the required female mating connectors.

![image](https://github.com/SequentMicrosystems/16inpind-rpi/assets/63238534/b0d927ea-08e5-4ce1-8d4a-fdd1b57e2c5a)


## Quick Start-UP Guide

1. Plug your 16 - INPUTS card on top of your Raspberry Pi and power up the system.
2. Enable I2C communication on Raspberry Pi using raspi-config.
3. Install the 4-RELAYS software from github.com:
```bash
cd
git cone https://github.com/SequentMicrosystems/16inpind-rpi.git
cd 16inpind
sudo make install
```
4. Run the software:
```bash
16inpind
```
> The program will respond with a list of available commands.


## Board Layout

![image](https://github.com/SequentMicrosystems/16inpind-rpi/assets/63238534/26640f31-2a3f-40f5-9bb1-5d2d66d317d9)

The 16 - INPUTS card comes with appropriate mounting hardware. Up to eight cards can be stacked on
top of one Raspberry Pi.

Eight LEDs indicate the status of their respective inputs. A LED is lit when the corresponding input is
active. Groups of 8 inputs (1- 8 or 9-16) can be connected to the eight LEDs by installing the LED-SEL
jumper on the J2 connector, or by toggling pin 29 (GPIO05) of the Raspberry Pi GPIO connector.

The General Purpose Pushbutton GPB is connected to pin 37 of the Raspberry Pi GPIO connector
(GPIO26). In order to use the pushbutton you need to write a shell script to accomplish the desired
function.

The three middle positions of the J2 jumper are used for selecting the stack level (see next section). The
left position is used for the RS485 port. The port is driven by the serial pin of Raspberry Pi. Install the
jumper if you want to use the RS485 port. Remove the jumper if the serial port of Raspberry Pi is used
for another purpose.


## Stack Level Jumpers

The 16 - INPUTS card is controlled by Raspberry Pi using only the I2C interface. The card occupies the
address space 0xXX - 0xXX. The local address can be configured using the Stack Level Jumpers. Two
jumpers are provided for your convenience. A maximum stack of eight cards requires a total of 1 2
jumpers.

Cards can be installed on Raspberry Pi in any order. The 3 position jumper is selecting the stack level of
the card, as follows:

![image](https://github.com/SequentMicrosystems/16inpind-rpi/assets/63238534/ff985c1d-6a78-4c29-81fd-25bd1d77c129)

## RS-485 Communication

The 16 - INPUTS cards card contains a standard RS485 transceiver which can be accessed by the serial
port of the Raspberry Pi. In order to enable communication, the jumper labeled RS485EN on J
connector needs to be installed.


## Power Requirements

The 16 - INPUTS card requires +5V power, supplied either from the Raspberry Pi expansion bus, or from
its own pluggable connector. The on-board relays are powered by the +5V (See Schematic).

**Raspberry Pi** current consumption: 250 mA @ +5V (could be as high as 2A)

**16 - INPUTS Card** current consumption: 10 mA @ +5V

The connector which powers the card can supply up to 4 A and is protected by a 3 A resettable fuse. We
recommend using a 5V regulated power supply rated at 3A or higher. The 16 - INPUTS card can be
stacked up to eight levels. A multi-stack configuration can be powered from any of the cards.


## Mechanical Specifications

![image](https://github.com/SequentMicrosystems/16inpind-rpi/assets/63238534/7a1a3786-9e5b-4eba-aa5e-190a83816609)

The card is compatible with any card manufactured by Sequent Microsystems and can be mounted in
any order. You may also intermix cards from other vendors, assuming they do not use the same I2C
address. It can be installed in the 3D-printable modular enclosure available for download from our
website.


## Software Setup

The 16 - INPUTS card occupies the I2C addresses from 0x 38 to 0x3F.

1. Have your Raspberry Pi ready with the latest OS.

2. Enable I2C communication:

```bash
sudo raspi-config
```

![2023-12-04_19-56](https://github.com/SequentMicrosystems/ioplus-rpi/assets/63238534/9d883c0b-9eb9-4902-ad96-d86923c84aef)

![2023-12-04_19-57](https://github.com/SequentMicrosystems/ioplus-rpi/assets/63238534/b8744097-1821-44a4-ba3f-3cfb5255c7c2)

![2023-12-04_19-58](https://github.com/SequentMicrosystems/ioplus-rpi/assets/63238534/49451b08-fef6-4bb4-95df-2ae1f0ce5b5c)

2. Install CLI from github:

```bash
cd
git clone https://github.com/SequentMicrosystems/16inpind-rpi.git
cd 16inpind-rpi
sudo make install
```

3. Run the software:
```bash
16inpind
```

> The program will respond with a list of available commands.

- After installing the software, you can update it to the latest version with the commands:

```bash
cd ~/16inpind-rpi
git pull
sudo make install
```
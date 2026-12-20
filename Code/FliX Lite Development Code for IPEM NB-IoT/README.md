# FliX - DitroniX Power Energy Monitor Firmware

## Project files

<!-- ditronix-project-tree -->
```text
FliX Lite Development Code for IPEM NB-IoT/
├── include/
│   ├── ATM90E3x.h
│   └── Hardware.h
├── src/
│   ├── ATM90E3x.cpp
│   └── main.cpp
├── Example Output E36.md
├── platformio.ini
└── README.md
```
<!-- /ditronix-project-tree -->

**PlatformIO environment** · `esp32c5` (board `esp32-c5-devkitc-1`). Use this project’s `platformio.ini`. Build with `pio run -e esp32c5`, then add `-t upload` to upload.

## Reference documents

- [IPEM SIX — Board devices and functions](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/Board-Devices-and-Functions)
- [IPEM Plus — Board devices and functions](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/wiki/Board-Devices-and-Functions)
- [IPEM NB-IoT — Board devices and functions](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor/wiki/Board-Devices-and-Functions)
- [IPEM PiHat — Board devices and functions](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/Board-Devices-and-Functions)

- **IPEM NB-IoT** · [ATM90E36 register reference](https://ditronix.github.io/projects/ipem-nb-iot/ATM90E36-Registers)

**Current sensing and calibration** · [CT Clamps](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---CT-Clamps) · [Rogowski Coils](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---Rogowski-Coils) · [ATM90E36A firmware example values](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor/wiki/ATM90E36A-firmware-example-values) · [100–500 A CT firmware table](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor/wiki/ATM90E36A-firmware-example-values#high-current-ct-clamps-100500-a)

<!-- ditronix-code-index -->
## Example index

Read the chosen example’s README, configuration and source header before building or flashing. Match its board or hardware revision, dependencies, upload port and serial settings to your setup.

### Firmware and reference

| Example or folder | What it provides |
| --- | --- |
| [include](include/) | Header files for the parent project. |
| [lib](lib/) | Project library files and library-directory guidance. |
| [src](src/) | Implementation files for the parent project. |

### Files in this folder

- [.gitignore](.gitignore)
- [Example Output E36.md](Example%20Output%20E36.md)
- [platformio.ini](platformio.ini)
<!-- /ditronix-code-index -->

## FliX Lite Development Code for IPEM NB-IoT

This purpose of this release of FLiX Lite is to test the **IPEM NB-IoT** board main GPIO's and ATM90E36, on reading data and outputting.

All **IPEM NB-IoT** boards are tested using this firmware, in order to have a baseline test prior to shipping.  

Powering up the board, will see LEDs flashing and the display, if connected, display the test text.

The code will read the ATM90E36 registers on power up and display status information via the serial port (USB).

The code will read the ATM90E36 Voltage and Current registers and display readings.

In addition, an output is also made to the RS485 port.

No configuration, transmission or setup from the NB-IoT is provided in this test firmware. This is separate code, so as to no complicate the examples.

### Example Code 

Please see the [GitHub Code Folder for examples](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor/tree/main/Code)
 

### FliX Development Code - IPEM NB-IoT [ATM90E36]

  

-  **[IPEM NB-IoT Power Energy Monitor](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor)**

  

- [**Wiki Pages**](https://ditronix.github.io/projects/ipem-nb-iot/).

-  [**ATM90E36-Block-Diagram**](https://ditronix.github.io/projects/ipem-nb-iot/ATM90E36-Block-Diagram.html)

-  [**ATM90E36-Registers**](https://ditronix.github.io/projects/ipem-nb-iot/ATM90E36-Registers.html)

## **Test Setup**

  

The test setup is an **IPEM NB-IoT** board, either with, or without an OLED display plugged in.

 - Connect one, two or three CT Clamps, Input 1-3.  
 - Placed on a single phase. known resistive load live connection.  
 - The test baseline is using the YHDC SCT013000 100A / 50mA

My test lab setup uses 300W Resistive loads and a DAT01 Mains Bell transformer, using the 12V AC output.  This providing approximately 18V AC RMS. 

The Single Phase jumpers are inserted, so the 12V AC voltage on input one, is also connected to input 2 and 3.

## **Jumpers**

It is important to ensure the 2mm jumpers are inserted as shown below.

[Jumper Positions](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor/wiki/Jumper-Configurations)

The [Single Phase](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor/wiki/Jumper-Configurations#single-phase) is the ideal default baseline for your testing.

  

## **The Code**

  

The code is developed using PlatformIO.

Launch PlatformIO and open the FLiX Lite folder found in the code direcrtory.

Platform IO setup information can be found in the [Wiki](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor/wiki/PlatformIO-ESP32%E2%80%90C5)
 

## **Options**

  

In the FLIX Lite Code, you have some initial test options.

  

**Switches**

  

- Hardware.h

-  **EnableBasicLoop**

*- Set to true to display, in Serial Monitor, loop readings and displaying only one per reset cycle. Default false.*

-  **EnableDisplayBoardConfiguration**

*- Set to true to display, in Serial Monitor, board software configuration Information if DisplayFull is true. Default true.*

-  **EnableOLEDLoop**

*- Set to true to enable OLED Display in Loop. Over-ride via I2C Scan. Check OLED Instance below, for OLED Selection.* Default true.

  

**OLED**

If you connect an OLED Display, the firmware should automatically detect this in the I2C Scan and enable the OLED 'driver'.

  

**Current Clamp Inputs**

By Default the IPEM NB-IoT is setup for standard YHDC SCT013000 100A / 50mA

  
  

## SDK Boards

  

The **[IPEM NB-IoT](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor)** Development Code contains a number of features, which may be either used purely for development, a basis for your own firmware, or with features enabled (via software switches), provide a complete firmware solution, publishing to the outside World.

  

This firmware has evolved over time and although originally was purely for bring-up testing, it has expanded into much more. It has developed way past its original bring-up task and is now quite comprehensive. It is though, still work in progress and free to be adapted and used.

  

This test code is OPEN SOURCE and formatted for easier viewing. It may be freely used, or modified as needed. You may use as is, use for bring-up development, simply use the bits you like! final use and for full IoT publishing. It is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.

  

## **FLiX Updates**

- 260704 - Initial 260527 Release for IPEM NB-IoT ATM90E36
  

**Continual Development**

  

Due to the nature of this firmware, all variants of FLiX remain under development and is subject to change, improvements and additions.

During any development, the firmware is carefully tested on the range of supported boards. However, should you notice a gremlin, please feel free to let us know!

**Acknowledgements**

 - Base 90E36 register formulation is based on the original excellent
   ground work from Tisham Dhar, whatnick \| ATM90E36 Energy Monitor
   Core. This then being adapted over time where needed.

 - VSCode / Platform IO base, ATM90E36 Registers/Code Merged, Adapted,
   Updated, Software Logic/Routines, Bring Up Firmware, Comprehensive
   Functions and Wi-Fi integration such as OTA, Domoticz Integration
   etc. by Date Williams.

[Project README](https://github.com/DitroniX/FLIX-DitroniX-Power-Energy-Monitors-Firmware#readme)

## Further information

| Project resources | Community and support |
| --- | --- |
| [Code examples](https://github.com/DitroniX/FLIX-DitroniX-Power-Energy-Monitors-Firmware/tree/main/Code) for firmware and sketches | [Discussions](https://github.com/DitroniX/FLIX-DitroniX-Power-Energy-Monitors-Firmware/discussions) for questions and feedback |
| [Project README](https://github.com/DitroniX/FLIX-DitroniX-Power-Energy-Monitors-Firmware#readme) for project background | [Issues](https://github.com/DitroniX/FLIX-DitroniX-Power-Energy-Monitors-Firmware/issues) for bug reports and fixes |
| [Files and Code Folders](https://ditronix.github.io/repositories.html) for the repository directory | [Contact DitroniX](https://ditronix.net/pages/contact) |
| [Code documentation](https://ditronix.github.io/code/FLIX-DitroniX-Power-Energy-Monitors-Firmware/) | [Other DitroniX projects](https://github.com/DitroniX?tab=repositories) |

[Hackster](https://www.hackster.io/DitroniX) · [X / Twitter](https://twitter.com/DitroniX) · [LinkedIn](https://www.linkedin.com/in/g8puo/) · [Support the STEM projects](https://www.buymeacoffee.com/DitroniX)

**Dave Williams · Maidstone, UK**

Electronics engineer, software developer, R&D support, RF engineering, product certification and testing, and STEM ambassador.

## STEM

**Supporting [STEM Learning](https://www.stem.org.uk/)**

Life is one long exciting learning curve, help others by setting the seed to knowledge.

<p align="center"><a href="https://www.stem.org.uk/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Learning.png" alt="DitroniX supporting STEM Learning" width="49%"></a> <img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Ambassadors%20Volunteer.png" alt="STEM Ambassadors Volunteer" width="49%"></p>

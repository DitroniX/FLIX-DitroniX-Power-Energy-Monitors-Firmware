# FliX - DitroniX Power Energy Monitor Firmware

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

  

- [**Wiki Pages**](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor/wiki).

-  [**ATM90E36-Block-Diagram**](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor/wiki/ATM90E36-Block-Diagram)

-  [**ATM90E36-Registers**](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor/wiki/ATM90E36-Registers)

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

  

## **Further Information**

  

Additional information, and other technical details on this project, may be found in the related repository pages.

  

**Repository Folders**

  

-  **Code**  *(Code examples for Arduino IDE and PlatformIO)*

-  **Datasheets and Information**  *(Component Datasheets, Schematics, Board Layouts, Photos, Technical Documentation)*

-  **Certification**  *(Related Repository Project or Part, Certification Information)*

  

**Repository Tabs**

  

-  **Wiki**  *(Related Repository Wiki pages and Technical User Information)*

-  **Discussions**  *(Related Repository User Discussion Forum)*

-  **Issues**  *(Related Repository Technical Issues and Fixes)*

  

***

  

We value our Customers, Users of our designs and STEM Communities, all over the World . Should you have any other questions, or feedback to share to others, please feel free to:

  

* Visit the related [Project](https://github.com/DitroniX?tab=repositories) *plus the related*  **Discussions** and **Wiki** Pages. See tab in each separate repository.

*  **Project Community Information** can be found at https://www.hackster.io/DitroniX

* [DitroniX.net Website - Contact Us](https://ditronix.net/contact/)

*  **Twitter**: [https://twitter.com/DitroniX](https://twitter.com/DitroniX)

* [Supporting the STEM Projects - BuyMeACoffee](https://www.buymeacoffee.com/DitroniX)

*  **LinkedIN**: [https://www.linkedin.com/in/g8puo/](https://www.linkedin.com/in/g8puo/)

  

***Dave Williams, Maidstone, UK.***

  

Electronics Engineer | Software Developer | R&D Support | RF Engineering | Product Certification and Testing | STEM Ambassador

  

## STEM

  

**Supporting [STEM Learning](https://www.stem.org.uk/)**

  

Life is one long exciting learning curve, help others by setting the seed to knowledge.

  

![DitroniX Supporting STEM](https://hackster.imgix.net/uploads/attachments/1606838/stem_ambassador_-_100_volunteer_badge_edxfxlrfbc1_bjdqharfoe1_xbqi2KUcri.png?auto=compress%2Cformat&w=540&fit=max)

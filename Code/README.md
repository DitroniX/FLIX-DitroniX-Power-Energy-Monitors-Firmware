<!-- ditronix-code-index -->
## Example index

\r\n### Getting started\r\n\r\nOpen the selected example folder, review its README and configuration, then select the matching board, libraries, port and serial settings before uploading.\r\n\r\n## Reference documents

<!-- ditronix-code-introduction -->
Use this folder to explore the code and firmware for **FliX Firmware**. Choose an example for your hardware, read its README, and check its dependencies and configuration before building or uploading.
<!-- /ditronix-code-introduction -->

<!-- ditronix-guide-links -->
## Find a guide

[Project overview](https://docs.ditronix.net/projects/flix/) · [Project updates](https://docs.ditronix.net/projects/flix/Updates) · [Discussions](https://github.com/DitroniX/FLIX-DitroniX-Power-Energy-Monitors-Firmware/discussions)
<!-- /ditronix-guide-links -->

- **IPEM SIX** · [ATM90E32 register reference](https://ditronix.github.io/projects/ipem-six/ATM90E32-Registers)
- **IPEM Plus** · [ATM90E36 register reference](https://ditronix.github.io/projects/ipem-plus/ATM90E36-Registers)
- **IPEM NB-IoT** · [ATM90E36 register reference](https://ditronix.github.io/projects/ipem-nb-iot/ATM90E36-Registers)

- **IPEM PiHat** · [ATM90E36A register reference](https://ditronix.github.io/projects/ipem-s3-ai/ATM90E36A-Registers)

Read the chosen example’s README, configuration and source header before building or flashing. Match its board or hardware revision, dependencies, upload port and serial settings to your setup.

### Metering and calibration

Choose the hardware profile for the fitted meter. Each board’s CT and Rogowski guides cover the input settings. The firmware guides include the standard **100 A / 50 mA reference** and the **100–500 A CT** register and readout examples.

- **IPEM SIX** · [CT Clamps](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---CT-Clamps) · [Rogowski Coils](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---Rogowski-Coils) · [ATM90E32AS firmware example values](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/ATM90E32AS-firmware-example-values) · [100–500 A CT firmware table](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/ATM90E32AS-firmware-example-values#high-current-ct-clamps-100500-a)
- **IPEM Plus** · [CT Clamps](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---CT-Clamps) · [Rogowski Coils](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---Rogowski-Coils) · [ATM90E36A firmware example values](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/wiki/ATM90E36A-firmware-example-values) · [100–500 A CT firmware table](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/wiki/ATM90E36A-firmware-example-values#high-current-ct-clamps-100500-a)
- **IPEM NB-IoT** · [CT Clamps](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---CT-Clamps) · [Rogowski Coils](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---Rogowski-Coils) · [ATM90E36A firmware example values](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor/wiki/ATM90E36A-firmware-example-values) · [100–500 A CT firmware table](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor/wiki/ATM90E36A-firmware-example-values#high-current-ct-clamps-100500-a)
- **IPEM PiHat / PiHat Lite** · [CT Clamps](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/AC-Current-and-Power---CT-Clamps) · [Rogowski Coils](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/AC-Current-and-Power---Rogowski-Coils) · [ATM90E36A firmware example values](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/ATM90E36A-firmware-example-values) · [100–500 A CT firmware table](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/ATM90E36A-firmware-example-values#high-current-ct-clamps-100500-a)

| Example or folder | What it provides |
| --- | --- |
| [FliX Development Code](FliX%20Development%20Code/) | Metering firmware example for this board or chip variant. Follow its own build and calibration notes. |
| [FliX Lite Development Code - IPEM PiHat on ESPuno Pi Zero](FliX%20Lite%20Development%20Code%20-%20IPEM%20PiHat%20on%20ESPuno%20Pi%20Zero/) | Metering firmware example for this board or chip variant. Follow its own build and calibration notes. |
| [FliX Lite Development Code for IPEM NB-IoT](FliX%20Lite%20Development%20Code%20for%20IPEM%20NB-IoT/) | Metering firmware example for this board or chip variant. Follow its own build and calibration notes. |
| [FliX Lite Development Code for IPEM Plus](FliX%20Lite%20Development%20Code%20for%20IPEM%20Plus/) | Metering firmware example for this board or chip variant. Follow its own build and calibration notes. |
| [FliX Lite Development Code for IPEM SIX](FliX%20Lite%20Development%20Code%20for%20IPEM%20SIX/) | Metering firmware example for this board or chip variant. Follow its own build and calibration notes. |
<!-- /ditronix-code-index -->

**FliX and FliX PiHat - DitroniX Power Energy Monitors Firmware**

Also FliX Development Code - IPEM PiHat - ESPuno Pi Zero

------------

This folder supports **FliX** and **FLiX PiHat**, which are Integrated Firmware Development Code for DitroniX Power Energy Monitor SDK Boards

  ESP32 Based
  - Set the BOARD to ESP32, 'WEMOS D1 MINI ESP32' DEV Module (or similar).
  - You may set the BAUD rate to 921600 to speed up flashing.
  - The SDK boards do NOT need external power to flash.  It will take Power from the USB 5V.

  ESP32-C6 Based
  - IPEM PiHat with ESPuno Pi Zero Interposer (ESP32-C6-MINI-1)
  - Set the BOARD to ESP32-C6 DEV MODULE (or similar).  
  - Either of the Type C Interfaces can be used.  The UART interface is also Serial Logging
  - You may set the BAUD rate to 921600 to speed up flashing.
  - The SDK boards do NOT need external power to flash.  It will take Power from the USB 5V.
  
Note: In the default state, upon first power up and during reset, the Green LED may be partially lit. Once programmed and the GPIO defined, the Green LED will go off after power up.

This test code is OPEN SOURCE and formatted for easier viewing. It may be freely used, or modified as needed. You may use as is, use for bring-up development, simply use the bits you like! final use and for full IoT publishing. It is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.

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

<!-- codex-code-tree -->
## Code tree

```text
Code/
├── FliX Development Code/
├── FliX Lite Development Code - IPEM PiHat on ESPuno Pi Zero/
├── FliX Lite Development Code for IPEM NB-IoT/
├── FliX Lite Development Code for IPEM Plus/
├── FliX Lite Development Code for IPEM SIX/
```

This tree lists the firmware and example areas in this repository.
<!-- /codex-code-tree -->


## Firmware tree

```text
Code/
├── FliX Development Code/
├── FliX Lite Development Code - IPEM PiHat on ESPuno Pi Zero/
├── FliX Lite Development Code for IPEM NB-IoT/
├── FliX Lite Development Code for IPEM Plus/
├── FliX Lite Development Code for IPEM SIX/
```

## Reference documents

- [IPEM SIX — Board devices and functions](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/Board-Devices-and-Functions)
- [IPEM Plus — Board devices and functions](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/wiki/Board-Devices-and-Functions)
- [IPEM NB-IoT — Board devices and functions](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor/wiki/Board-Devices-and-Functions)
- [IPEM PiHat — Board devices and functions](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/Board-Devices-and-Functions)

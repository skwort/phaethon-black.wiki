# System Overview

This project is designed to harness SDR to track and visualize the ADS-B transponders of aircraft. We will develop a system capable of identifying aircraft in a selected area of the sky, focusing on real-time data acquisition and display.

## Equipment

The project utilizes a variety of equipment for the tracking and display of ADS-B transponder signals:

- **SDR Units**:
  - RTL-SDR (USB 2.0 TV Receiver DAB FM RTL2832U R828D SDR RTL A300U)
  - Lime SDR Mini

- **Localization and Directional Tools**:
  - GPS sensors
  - Magnetometer sensors

- **Computing and Communication Platforms**:
  - Embedded Linux board (e.g., Raspberry Pi)
  - NRF52840 DK board for Bluetooth connectivity

- **Display Devices**:
  - Mobile device (e.g., tablet or M5 stack core 2 board)
  - VGA monitor

For a detailed list of project equipment, refer to [Equipment Details](Equipment-Details.md).

## Key Performance Indicators

## Project Limitations

Several constraints should be taken into account:

1. **SDR Reception Quality**: Dependence on the quality of the SDR reception, which can be influenced by geographic and atmospheric conditions.

2. **Sensor Range**: GPS/magnetometer sensor range and accuracy limitations could affect the precision of the aircraft location data.

3. **Display Resolution**: The resolution of the display device may limit the detail in which the transponder data can be visualized.

4. **Connectivity**: Reliance on stable Bluetooth/Wi-Fi/Ethernet connections for data transmission between components.


---

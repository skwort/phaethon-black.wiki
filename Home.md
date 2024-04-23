# Project Overview: ADS-B Aircraft Transponder Tracking

## Introduction

This project aims to create a system that can track and display ADS-B transponders of nearby aircraft within a designated portion of the sky. By harnessing the capabilities of Software Defined Radio (SDR) and embedded systems, the goal is to provide real-time transponder data including aircraft IDs and other relevant details.

## System Components

- **SDR Unit**: Utilizes either RTL-SDR (USB 2.0 TV Receiver DAB FM RTL2832U R828D SDR RTL A300U) or Lime SDR mini for receiving ADS-B signals from aircraft.
- **Sensors**: Incorporates GPS and magnetometer sensors to define the specific segment of the sky for monitoring.
- **Embedded Linux Board**: Leverages a board such as Raspberry Pi for processing the data. The board should connect via ethernet, wifi, or Bluetooth.
- **Broadcasting Unit**: Utilizes NRF52840 DK board to transmit the processed information to mobile devices via Bluetooth.
- **Display**: A mobile device or an M5 stack core 2 board will be used for visualizing the information from transponders.

## Teams and Responsibilities

- **Team A**: Focuses on the integration of the NRF52840 DK board for broadcasting the ADS-B data to mobile devices.
- **Team B**: Engages in setting up the SDR and sensors, ensuring that the data is accurately captured and processed.

## System Operation

1. **Signal Capture**: The SDR unit captures ADS-B signals transmitted by aircraft within the selected sky segment.
2. **Data Processing**: The embedded Linux board processes the captured signals, extracting crucial information.
3. **Transmission**: The processed data is transmitted via the NRF52840 DK board to a display unit.
4. **Visualization**: The data is visualized on a mobile device or an M5 stack core 2 board, enabling real-time tracking of aircraft.

## Additional Information

- For detailed component specifications and purchasing links, please refer to our [Components List](Components-List.md).
- Implementation details can be found within the [Technical Documentation](Technical-Documentation.md).
- Team communication and updates are regularly posted on our [Project Updates](Project-Updates.md) page.

Remember, this is a collaborative effort. Let's keep our skies observed and our signals strong!

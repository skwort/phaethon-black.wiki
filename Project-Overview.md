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

## DKIW Pyramid
The DIKW (Data-Information-Knowledge-Wisdom) pyramid for this project can be structured as follows:
1. **Data**: 
   - Raw ADS-B transponder signals received by the SDR.
   - Timestamps of aircraft signals.
   - Geographic coordinates and altitude of aircraft.
   - Mote accelerometer data.
   - Mote magnetometer data.
   - Base GPS data.

2. **Information**:
   - Processed and formatted transponder signals.
   - Aircraft identification codes extracted from signals.
   - Real-time aircraft positions and trajectories.
   - Calculated heading of mote.
   - Localisation of base.

3. **Knowledge**:
   - Correlations between aircraft movements and identifiers.
   - Filtering and categorization of aircraft based on mote heading and base location.
   - Trends and insights derived from aggregated data.

4. **Wisdom**:
   - Predictive flight path capabilities based on historical data.
   - Decision-making for air traffic monitoring and safety.
   - Optimization of airspace usage and navigation strategies.

## Key Performance Indicators

Broadly, the project has been chunked into four sections, SDR ADSB processing on the dongle/pi (Flynn), data structures and system control on the nrf52840dk (Sam), location sensor integration for azimuth/range selection (Sam), and data actualisation/visualisation on the M5core2 display/PC interface (Flynn and Sam). Subsequently, the following KPI's can be attained:

1. **System Performance** The system should be able to track and visualise transponder data of aircraft in selected directional window in real time.

2. **User Interface and Experience** The visual display of transponder information should refresh at once per second. The user interface options (ie iterate button) should be actioned in at least 50ms. 

3. **Sensor 'Sky-Selection' Accuracy** The use of magnetometer and GPS sensing modules will enable accurate detection of transponder enabled aircraft in a given sector defined by sensors. This will be accurate to XY DEGREES!

4. **Connectivity and Communication** The system should reliably connect and communicate in the vicinity of a WiFI network, utilising MQTT networking protocol between the nrf and the interfacing/visualisation devices (pc and m5core2). If this is unreliable, a more reliable networking protocol such as bluetooth should be utilised.

5. **Deployability and Scaleability** The system is easily deployable via clear user instruction documentation along with intuitive protocol between relevant hardware. Moreover, it should be outlined how this system can be scaled up to a larger statewide/nationwide tracking scale (ie. MQTT networking for Brisbane airport and Sydney Airport regions, etc.)



- [ ] **Bluetooth Reliability**: 
- [ ] **Data Throughput**: The system should support a data throughput rate sufficient to handle Q data points per unit time without loss.


## Project Limitations

Several constraints should be taken into account:

1. **SDR Reception Quality**: Dependence on the quality of the SDR reception, which can be influenced by geographic and atmospheric conditions.

2. **Sensor Range**: GPS/magnetometer sensor range and accuracy limitations could affect the precision of the aircraft location data.

3. **Display Resolution**: The resolution of the display device may limit the detail in which the transponder data can be visualized.

4. **Connectivity**: Reliance on stable Bluetooth/Wi-Fi/Ethernet connections for data transmission between components.


---

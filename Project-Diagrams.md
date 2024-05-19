## System Block Diagram
The figure below shoes a basic hardware system overview.

![4011projBlock](https://github.com/skwort/phaethon-black/assets/125840688/a4f2c6bb-1bd5-4df8-9fb5-de7a276d5da6)


## Message Protocol Diagram
The figure below shows the current messaging sequence utilised by the project.

![Message Protocol Diagram](https://github.com/skwort/phaethon-black/assets/38467760/c0c7ec01-27a8-4014-b274-1515c8112a45)


## System Flow Charts
### High Level SDR Parsing 
The below diagram reflects a broad overview of what occurs on Pi / Testing PC which utilises the dump1090 library as a sub process and then sends over UART to the base node (nrfDK) utilising Sams DLT protocol.
![IMG_0095](https://github.com/skwort/phaethon-black/assets/125840688/675f485a-5dc7-44a3-b27d-2f80119c4ae2)

### nrfDK Base Node Implementation
![IMG_0094](https://github.com/skwort/phaethon-black/assets/125840688/86c14229-1457-4d4f-b9da-3bd1cce32afa)

### M5Stack Core2 BLE Central Implementation
![IMG_0093](https://github.com/skwort/phaethon-black/assets/125840688/e62ac8e7-9bbb-47cd-b0ad-11ae53a254fa)

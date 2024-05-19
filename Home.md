# Project Homepage: ADS-B Aircraft Transponder Tracking (PHAETHON-BLACK)

## Introduction

This project aims to create a system that can track and display ADS-B transponders of nearby aircraft within a designated portion of the sky. By harnessing the capabilities of Software Defined Radio (SDR) and embedded systems, the goal is to provide real-time transponder data including aircraft IDs and other relevant details.

## Final Proof of Concept Video
[https://youtu.be/sCdQtdMZH74](https://youtu.be/sCdQtdMZH74)

## Team Members

1. **Sam Kwort**
Sam will be utilising Zephyr enabled nrf52840DK to control the system of the project, including processing ADSB packets and networking the relevant data, along with interfacing sensors for specific regional tracking.

![samGitimage](https://github.com/skwort/phaethon-black/assets/125840688/79657e90-cd46-4919-b8d5-f6325d4445ae)



2. **Flynn Kelly**
Flynn will be utilising Raspberry Pi and M5core2 to first parse ADSB packets via RTL-SDR and then visualising networked data.

![000001450018_A_24](https://github.com/skwort/phaethon-black/assets/125840688/ce678966-4f51-4bf9-b6fe-3a9772285796)


## Repo Structure
```
phaethon-black
├── pi
│ ├── [sub-folder or file]
│ └── [sub-folder or file]
├── pc
│ ├── [sub-folder or file]
│ └── [sub-folder or file]
├── nrf52840dk
│ ├── [sub-folder or file]
│ └── [sub-folder or file]
├── m5core
│ ├── [sub-folder or file]
│ └── [sub-folder or file]
└── thingy52
├── [sub-folder or file]
└── [sub-folder or file]
```


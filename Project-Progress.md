# Group Progress Flow

This page is a live document, detailing the current implementation progress and flow:

## 23/04/2024
Initialised this GitHub repo and wiki enabling creation of KPI's and deliverables.

## 26/04/2024
Setup shared development environment for Zephyr. Revised protocol and system block diagrams to
use BLE instead of MQTT.

### Sky Patch (Sam)
To determine the sky patch we can use the MPU9250 sensor (IMU) located on the Thingy52. The sensor
is 9DOF and can be used to accurately determine a header. [This repo](https://github.com/ap-tech/MPU-9250)
is details a method for a low overhead sensor fusion algorithm for generating pitch, roll, and yaw, using
the MPU data.

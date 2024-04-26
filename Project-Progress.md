# Group Progress Flow

This page is a live document, detailing the current implementation progress and flow:

## 23/04/2024
Initialised this GitHub repo and wiki enabling creation of KPI's and deliverables.

## 26/04/2024
Setup shared development environment for Zephyr. Revised protocol and system block diagrams to
use BLE instead of MQTT.

### Sky Patch (Sam)
To determine the sky patch we can use the MPU9250 sensor (IMU) located on the Thingy52. The sensor
is 9DOF and can be used to accurately determine a heading. [This repo](https://github.com/kriswiner/MPU9250)
is details a method for a low overhead sensor fusion algorithm for generating pitch, roll, and yaw, using
the MPU data. I can probably port this to Zephyr and transmit the pitch roll and yaw using iBeacon packets.

I have written a basic test program which reads values from the MPU9250. The next steps are fusing the data
into pitch, roll, and yaw values, and streaming the data to the base node, likely using BLE SPP.

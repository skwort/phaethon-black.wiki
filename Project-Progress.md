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

## 28/04/2024
### Sky Patch (Sam)
The IMU readings from the Thingy52 are now fused into pitch, roll and yaw values. The yaw is further converted
into a compass heading. The calculated values are quite accurate (assuming no EMI) to +/- 3 degrees. The
fused sensor values are now suitable for use by the base to determine a **sky patch**. The diagram below shows
the current axes orientations.

![image](https://github.com/skwort/phaethon-black/assets/38467760/92bad0ce-d0e7-40bc-afff-33509b60f8f6)

Sensor fusion is achieved using a Madgwick filter. The implementation was adapted from [Kriswiner's MPU9250 driver][1].
The magnetometer can also be calibrated on the fly to mitigate soft and hard iron distortions.

[1]:https://github.com/kriswiner/MPU9250/tree/master

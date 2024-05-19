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


## 29/04/2024
### Thingy52 and NRF52840DK Link (Sam)
Did a preliminary investigation into maintaining a BLE connection between the Thing52 and NRF52840DK. I don't
want to use a Beacon for this project, so I've been investigating GATT peripheral as a method for streaming near
real-time from the Thingy52 to the NRF52840DK. It will probably work; the only issue might be establishing the
connection, which might require console access to both the devices. Ideally, I can disable authentication on
the Thingy52 end. This [Zephyr sample][2] is a good GATT reference.

I can define an IMU service and have a characteristic for each pitch, roll, and yaw. I haven't investigated
how to handle receiving data on the Central end yet.

### Setup of RTL-SDR Software on Pi and dump1090 Library (Flynn)

Configured RPi3 with bullseye image(32bit) and proceded to sample ADS-B signals through antenna - unable to capture RSSI signals with RPi3 only RPi4 so will need to Kalman filter the latitude and longitude? In the version of dump1090 - https://github.com/antirez/dump1090, the following data will need to be / can be sent to local server / protobuffed - HEX ID, flight #, altitude, speed, lat/lon

## 30/04/2024
### Thingy52 and NRF52840DK Link (Sam)
I have setup a link using the iBeacon protocol between the Thingy52 and NRF52840DK. Pitch, roll and yaw values are now available
on the base node. The next steps involve interfacing with a GPS sensor and receiving ADS-B packets for the RPi.

### GPS Research (Sam)
We received a GPS module (Sparkfun Titan X1 GNSS). Zephyr has some support for GNSS systems, but not the supplied board. The Sparkfun board wraps the GNSS interface with I2C, so we will need to write a custom interface for interacting with the device. Ideally we can integrate it with the GNSS driver provided by Zephyr but this may not be feasible. The Adafruit driver is [here][3].

## 31/04/2024
### PC Visualisation and Data Transfer (Sam)
We had the practical today and Matt discussed some technologies that could make the implementation of the NRFDK interface more interesting.
Specifcally, WebUSB seems like a great candidate technology to use for the PC visualisation, rather than a bespoke GUI. I can write a basic web-server that leverages WebUSB to interface with the NRFDK board via UART. Data can be `protobuf` encoded as before. WebBluetooth could also be used to interface with the M5Core2. I think this a good opportunity to try out something new, rather than the PySerial/Qt6 stack I'm used to. Zephyr has WebUSB example [here][4].

## 02/05/2024
### SSH Creation and Git Repo Access on RPi3 (Flynn)
Was able to setup SSH link to pi enabling remote access and sampling of the RTL-SDR, can also now push to the git appropriately.

### RTL-SDR Data Investigation (Sam)
Did a small investigation into dump1090 to figure out how we can pull out data and push it to the NRFDK. When run in `--net` mode, `dump1090` exposes a web-server at `localhost:8080`. The data used to render the web-page is available in a JSON format at `localhost:8080/data.json`. A sample is:
```
[
{"hex":"7c7aa6", "flight":"VOZ333  ", "lat":-27.447418, "lon":153.327631, "altitude":9125, "track":2, "speed":297},
{"hex":"7c5984", "flight":"RXA367  ", "lat":-27.579780, "lon":153.125434, "altitude":9950, "track":200, "speed":285}
]
```

With these insights, the process for passing data to the NRFDK is quite simple; write a small python program which;
1. forks and execs a child process of `dump1090 --net`
2. main process periodically (50ms?) queries server for JSON data
3. main process encodes JSON data into protobuf format and sends to NRFDK via UART.

### Thingy52 and NRF52840 Link (Sam)
My current link uses extended advertising with one beacon for each pitch roll and yaw. I don't like this because it causes mismatched readings
and BLE processing overhead. My plan is to migrate to a single beacon and implement a proprietary protocol based on the iBeacon protocol. My plan is to merge the last few bytes of the UUID with the Major and Minor bytes into a single data section. This means all pitch, roll and yaw values are sent in a single packet. I can also include a sequence number to prevent sequencing issues.

## 04/05/2024
### Thingy52 and NRF52840 Link (Sam)
Today I refactored the BLE link to support two modes: EXT and STD. The EXT link is the previous implementation which uses
extended advertising, i.e. one beacon per pitch roll and yaw. The STD link uses a single beacon for all the data. Mode
selection is acheived using `#defines`.

To achieve the STD link I modified the iBeacon format, merging the last few bytes of the UUID with the Major and Minor bytes
into a single data section, 14 bytes long. The first two bytes represent a sequence number (currently unused) and remaining
bytes are used for pitch, roll and yaw (4 byte floats). The STD link is better as it ensures IMU data is correctly timed.

I also finally added the code for the NRF52840DK receiver. It supports both the STD and EXT methods.

### ADSB Reader (Sam)
I implemented a basic ADS-B packet reader using the RTL-SDR and dump1090 in Python. I based my implementaion on the notes I
described two days ago:
1. main process and execs child process of `dump1090 --net`
2. main process periodically (50ms?) queries server for JSON data

The reader implements caching; cached data only changes when the position and altitude of the aircraft changes.
The protobuf encoding of data is not yet implemented. I'll try have that done tomorrow.

### WebUSB Data Visualisation (Sam)
I've been digging into the Zephyr WebUSB sample to figure out what changes I need to make. The driver level stuff shouldn't
need modification, as the sample works perfectly on my computer.

The sample implementation is a modified USB CDC-ACM, i.e. get data, echo data. The chain of read and writes kicks off below:
```c
static void webusb_dev_status_cb(struct usb_cfg_data *cfg,
				 enum usb_dc_status_code status,
				 const uint8_t *param)
{
	...

	/* Check the USB status and do needed action if required */
	switch (status) {
        ...
	case USB_DC_CONFIGURED:
		LOG_DBG("USB device configured");
		webusb_read_cb(cfg->endpoint[WEBUSB_OUT_EP_IDX].ep_addr,
			       0, cfg);
		break;
        ...
}
```
As soon as the USB device is configured, we trigger the `webusb_read_cb` function. This function has endpoint, size and priv.
```c
static void webusb_read_cb(uint8_t ep, int size, void *priv)
{
	struct usb_cfg_data *cfg = priv;

	LOG_DBG("cfg %p ep %x size %u", cfg, ep, size);

	if (size <= 0) {
		goto done;
	}

	usb_transfer(cfg->endpoint[WEBUSB_IN_EP_IDX].ep_addr, rx_buf, size,
		     USB_TRANS_WRITE, webusb_write_cb, cfg);
done:
	usb_transfer(ep, rx_buf, sizeof(rx_buf), USB_TRANS_READ,
		     webusb_read_cb, cfg);
}
```

If the size of the read is non-zero, we execute a `usb_transfer` of type write to echo back the data. Then,
we start the cycle again by calling `usb_transfer` of type read.  Nothing too complex here. It's important
to remember that the `usb_*_cb` functions are asynchronous.

For my implementation, it's a matter of integrating this with a HCI message system. The NRF base is
going to receive HCI message from two endpoints, the PC and the Pi. I need to think of a good way
to handle this.
- the connection to the Pi is primarily Pi->NRF, with the NRF just responding with ACKs
- the connection to the PC is primarily NRF->PC, with the PC just responding with ACKs

The first thing that comes to mind is a topic based Mailbox implementation. Similar to my AHU.
1. NRF receives UART messages from the Pi.
2. NRF processes HCI message into structs and fwds to a main thread. if message is well formed, send back an ACK
   and continue. else send NACK and stop
3. NRF main thread actions the new message.

It might need to be more robust to handle multiple data endpoints.

For the PC NRF link we can use a `usb_transfer` write based implementation, where the write callback
does a `usb_transfer` of type read, and the read callback processes the ACK or forwards the response to the main HCI
thread for processing there.

Each NRF->PC transfer should trigger a write `usb_transfer`, but it should only occur according to some synchronisation
rules, using some kind of Lock or Semaphore; only send a message if the last ACK was received.

Shouldn't be super tricky, just a matter of getting the synchronisation working, and having a well-structured HCI thread
which handles communication. I can adapt my DMA UART driver as a starting point.

## 05/05/2024
### Device Link Transfer Protocol (Sam)
I developed a data agnostic protocol and Python library based on the CSSE4011 HCI protocol. This kind of serialisation tool is
something I use quite a lot, at uni and personally, so I tried to formalise the implementation in a meaningful and reusable
manner.

What resulted was transfer API for interfacing devices using any backend--currently only serial backends are supported.
The DLT interface is data agnostic, meaning that users of the library need to write their own parsing code for validating
and invalidating data.

I've called the Python module Device Link Transfer (DLT). I wrote unit tests to validate the implementation.
There are some quirks, but I'm planning on ironing those out later; my ultimate goal is to make it `pip`
package that I can install on any machine I use.

### Protobuf Spec (Sam)
I worked on the protobuf spec for the NRF->Pi link. It's pretty straightforward, just ADSBData, and Acknowledge for
now. I can add IMUData messages later.

## 06/05/2024
### DLT API C Implementation (Sam)
I spent some time working on my DLT implementation for Zephyr. I ran into some hiccups related to mailbox message transfer.
Specifically, when using the async mailbox send API, the user needs to provide a buffer. The message with contain junk
when received otherwise--by the time the kernel takes over to handle message transfer, the pointer to the data defined
in a function scope is invalid.

I ended up changing the structure of the API a little bit so that it supports a one-to-many mapping between a Device and Links.
Links are basically endpoints that transfer data in and out of the system, while a Device generate and processes data.
There's a lot of good documentation in the README.

### DLT UART Endpoint (Sam)
I adapted my HCI DMA driver from the pracs to support the new API.

## 07/05/2024
### DLT (Sam)
Finally ironed out all the bugs in the DLT driver.

## 08/05/2024
### NRFDK and Pi integration (Sam)
Today I integrated the Pi adsb_reader with the nrfdk board. ADS-B packets are now received via UART and sent to the
NRFDK's main thread via the DLT interface. Packets are then decoded using `nanopb`.

There were some challenges related to string handling initially, but I discovered that you can circumvent these by
specifying a maximum size for string types in a `nanopb` options file.

I also integrated the Thingy52 and NRFDK so pitch roll and yaw data can now be received in the main thread. I didn't
use my DLT for this as data is not shared between Thingy52 and NRFDK using the DLT protocol. I used a message queue.

Now that we are receiving data, we can setup some internal state variables, i.e. a list to track the planes and
struct to record the current `compass` pitch, roll and yaw values

### ADS-B Packet Filtering (Sam)
I've investigated some algorithms for filter our ADS-B Packet list based on our current position and bearing. [This site][5] gives
a good overview of the spherical geometry and calculation involved.

Since we plan on displaying the final results on a map, I think it makes the most sense to do a Rhumb line method. A Rhumb line
is a path of constant bearing on a Mercator projection. For latitudes and longitudes in radians, the required algorithm is:

1. Calculate the 'projected' latitude difference (Δψ):
   - Let φ1 and φ2 be the latitudes of the two points
   - Calculate Δψ using the formula:
     Δψ = ln( tan(π/4 + φ2/2) / tan(π/4 + φ1/2) )

2. Adjust the difference in longitudes (Δλ):
   - If the absolute value of Δλ is greater than π (180 degrees):
     - If Δλ is positive, set Δλ to -(2π - Δλ).
     - If Δλ is negative, set Δλ to (2π + Δλ).

3. Calculate the bearing (brng):
   - Use the atan2 function to calculate the angle between Δλ and Δψ.
   - Convert the result from radians to degrees:
     brng = atan2(Δλ, Δψ) * 180/π

### NRFDK -> M5Core2 BLE Link Research (Flynn)
Briefly shopping around for options to link the NRFDK and the M5Core2, including NimBLE which runs off arduino, or GATT which is more native to zephyr (which is what will be implemented on the M5), work in progress and research / examples will be logged accordingly ...

## 09/05/2024
### Establishing i2c Interface with SparkFun TitanX1 GPS Module (Flynn)
Have successfully made initial i2c connection with the module, being able to write dummy value to the i2c address, am now attempting to read meaninful values - getting stuck with NACK returns from the module (as seen through logic analyser). At a large scale the goal is to provided thread compatible interface functions which read from module and place GPS values (lat and long) in a MessageQueue to the main base node thread.

## 10/05/2024
### Parsing NMEA Sentences from SparkFun TitanX1 GPS Module (Flynn)
Successfully been communicating with the GPS module via i2c protocol from the Nucleo_l496zg Board (including reading), accessing the tx buffer on the TitanX1. The 255 byte packets implement a range of NMEA sentence protocol including GNGGA, GPGSA, GLGSA, GNRMC, GNVTG - these configurations all refer to different/combinations of positioning systems such as GPS, Glonass, Beido, etc. I will aim to utilise specifically GNRMC (reccomended minimum specific GNSS data), due to its lightweight and reduced nature. This task must is providing harder than originally thought, one must imagine sisyphus happy ... 

### Transition to nrf52840_dk Interfacing for GPS Module (Flynn)
Taking longer than anticipated, reading over bare NMEA packets and working on parsing.

## 12/05/2024
### GPS Interface Testing / Deveoplement with nrfDK (Flynn)
Was able to commence reading from the TitanX1 module with updated i2c structuring tailored specifically to the nrfDK board, need to now implement structure / formatting according to this spec sheet, it seems that this implementation will need to be a customised interface.
https://cdn.sparkfun.com/assets/parts/1/2/2/8/0/GTOP_NMEA_over_I2C_Application_Note.pdf

Successfully reading packets in to file and viewing on screen as seen below, however, the GPS module is not actually picking up any meaningful lat / long values. It could be something to do with needing to configure the actual chip with PMTR packets, will explore provided titan X1 manufacuturer documentation.

```
[00:02:53.475,036] <inf> gps_module: GPS data processed successfully.
GPS Data: M,,M,,*53
$GPGSA,A,1,,,,,,,,,,,,,,,*1E
$GLGSA,A,1,,,,,,,,,,,,,,,*02
$GNRMC,005259.086,V,,,,,0.00,0.00,120524,,,N*56
$GNVTG,0.00,T,,M,0.00,N,0.00,K,N*2C
$GNGGA,005300.086,,,,,0,0,,,M,,M,,*5E
$GPGSA,A,1,,,,,,,,,,,,,,,*1E
$GLGSA,A,1,,,,,,,,,,,,,,,*02

```

## 13/05/2024
### Configuring TitanX1 Chip with PMTK Packets (Flynn)
Performed cold reset on chip through a cold restart, this has enabled the 'GPGSV' string to not be empty, allowing visualisation of how many satellites the receiver can observe:

```
$GPGSV,3,1,12,31,78,099,,21,51,307,,02,51,280,,28,47,136,*77
$GPGSV,3,2,12,03,30,218,,26,28,048,15,04,24,266,,32,17,121,*73
$GPGSV,3,3,12,10,16,063
[01:48:15.045,593] <inf> gps_module: GPS data processed successfully.
GPS Data: ,,16,09,017,,25,02,137,,193,,,*7A
```
I now need to figure out the PMTK packet to configure a fix and then parse the 'GNRMC' packets.

### FINALLY a TitanX1 Lat / Long Read (Flynn)
After hours of configurations and manipulations, it was necessary to configure the TitanX1 module to use the onboard antenna through a PMTK packet, furthermore, after 'viewing' satellites as seen in the section above, it was necessary to move outside to clear patch of sky where the module could obtain a lock. Below shows a `GNRMC` packet (reccommended minimum data)

```
$GNRMC,234042.000,A,2729.7905,S,15259.7095,E,1.00,262.90,120524,,,A*64

```
This is accurate and represents my location in St Lucia. NOTE - the status of the GPS lock is positive if the PPS LED blinks blue.

### Completion of GPS Interface Driver Files (Flynn)
Completed threadable implementation of GPS periphery, essentially a thread which polls the TitanX1 and then parses the NMEA sentence, before packaging and sending the relevant data (satellite lock status, latitude, longitude) through to the control thread via a message queue. This has been git pushed as `base_gps.h` & `base_gps.c`.

## 14/05/2024
### Completion of Back End Testing and Sensor Integration (Flynn & Sam)
All the back end sensing and fusion was tested and completed, the GPS module was well integrated with the magnetometer, and ADSB packets were well read in. Now I just need to identify the raspberry pi IO pins. Also need to initialise communication via Bluetooth NUS between the m5stack core 2 and nrfDK, this will emulate UART protobuf tranmsission, allowing meaninful data samples to be visualised.

## 15/05/2024
### nrfDK -> m5stack core2 Link Initiation (Flynn)

Working on providing a link between nrf and m5 through nordic uart service (NUS), which is an instance of GATT service, have been successful in connecting the devices, need to work through protocol to actually communicate meaningful data.

## 15/05/2024
### nrfDK -> m5stack core2 NUS Configuration (Flynn)
Have successfully discovered NUS service, through a GATT discovery callback, working through some bugs in code and then should be good.

### nrfDK -> m5stack core2 Front End Display Configuration(Flynn)
Setting up the display to represent the BLE received data from the base node. Will be a simple front end reflecting the proof of concept nature of the project. Using the LVGL library, and screen GPIO, can toggle between displays of planes.

## 16/05/2024
### NRFDK and M5Core2 Link (Sam)
Investigated the issues Flynn was having with the NUS link implementation and developed a
working solution (see nus-sam branch). Now we need to integrate with DLT and write the NRFDK
peripheral service.

## 18/05/2024
### M5Core2 Display (Flynn)
Using Sams DLT API able to streamline the data fetch process over NUS from the nrf base node, ADSB_data structs are then stored as nodes in linked lists which can be toggled between using `prev_plane` and `next_plane` buttons (configured with interrupt callbacks).

## 19/05/2024
### Final Testing and Implementation (Sam and Flynn)
Ran into some issues with M5 stack core 2 RAM overflow, circumvented problem through using generic LCD display with testing nrfDK board.

[1]:https://github.com/kriswiner/MPU9250/tree/master
[2]:https://github.com/zephyrproject-rtos/zephyr/tree/main/samples/bluetooth/peripheral_ht
[3]:https://github.com/sparkfun/SparkFun_I2C_GPS_Arduino_Library/tree/master
[4]:https://docs.zephyrproject.org/latest/samples/subsys/usb/webusb/README.html
[5]:https://www.movable-type.co.uk/scripts/latlong.html
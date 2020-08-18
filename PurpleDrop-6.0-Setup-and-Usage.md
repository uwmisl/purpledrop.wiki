# Hardware Setup

## Powering the PurpleDrop

The PurpleDrop has two power inputs: The micro-USB connector and a 2.1x5.5mm barrel connector for AUX power. The AUX power is wired by diode-OR, so that when the voltage at the AUX input exceeds the USB voltage by more than about about 0.3V, it will be used as the power source. This can be useful for monitoring the power draw (e.g. on a benchtop power supply), or when high current draw is necessary (e.g. when driving heaters). 

The nominal power draw of the PurpleDrop is about 100mA @ 5V, which can be readily supplied by a USB port. However, when using the heater outputs, the current draw can be up to 1.9A, which will exceed the capabilities of many USB ports. When using the heater, it is recommended to connect a 5.5 to 6V power supply to the AUX power connector. 

**The PurpleDrop is a high voltage device and must be treated with care**. The high voltage is enabled by throwing the toggle switch on the board to the HV_ON position. Whenever the high voltage is on, you should be cautious about handling the PurpleDrop as it can give you a shock if you touch the wrong conductors. When you need to handle the device, e.g. to adjust or replace the top plate, first switch off the high voltage. The toggle switch has an LED, and will glow red when the high voltage supply is on. 

## Selecting the top-plate output pin

One of the HV507 high voltage outputs is used to drive the top-plate, and this pin is connected to additional circuitry for current sensing. 
Steering resistors (R1-R6) can be used to choose between two options for this pin: 

- Config A (R1, R5, R6) selects pin 97 (used with electrode board v4)
- Config B (R2, R3, R4) selects pin 15 (used with electrode board v3)

Only one set of resistors should be populated. 

> Note that on rev6 of the PurpleDrop (to be fixed in 6.1) the silkscreen incorrectly labels Config A as pin 93

# Software Setup

The PurpleDrop can be plugged into any computer's USB port, and the [pdserver](https://github.com/uwmisl/purpledrop-driver) program that controls it is written in python and should work on any OS. However, it is primarily developed and tested on linux. A Raspberry Pi can make a very good gateway for the PurpleDrop. It provides a controlled/consistent environment to run the software, and the Raspi camera module can be used to provide overhead video. 

[[/images/rpi4_connection_graphic.png|Connecting to PurpleDrop via Raspberry PI]]

The details given here are for an Ubuntu based linux distro. Other platforms may require some tweaking, but the overall process will be similar. For simplicity, URIs in this document assume that the server is running on localhost, but of course can be adapted to connect to a remote host as well. For example, you can use [Zero Tier](https://www.zerotier.com/) for reliable networking between your computer and the Raspberry PI regardless of your network setup. 

## Installation

### Install the driver

This assumes you have a python3 environment setup, with pip. 

```
git clone https://github.com/uwmisl/purpledrop-driver.git
cd purpledrop-driver
pip install .
```

### Plug in the PurpleDrop and test for connectivity

The PurpleDrop should enumerate itself as a USB device with VID/PID of 0x1209/0xCCAA. The purpledrop python package installs a command line tool, `pdcli`, which can be used to test communications and see what version of software is on your device: 

```
$ pdcli info
Connecting to /dev/ttyACM0
Serial number: 355434653039
Software version: v0.2.0-1-g8c22c12-dirty 2020-08-11 15:42
```

If you get a message like this, then that means your PurpleDrop connected successfully. If the reported software version is not up-to-date, you can update the software according to [[Bootloading the PurpleDrop using DFU]]. 

### Install pdcam (optional)

If you are using the Raspberry Pi camera as an overhead camera for the purpledrop, install pdcam:

```
git clone https://github.com/uwmisl/pdcam.git
cd pdcam
pip install .
```

pdcam uses fiducial tags in the image to locate the electrode board. When running pdcam, a reference file has to be provided which describes the location of the fiducials for a particular electrode board. If you are using the MISL v4 electrode board, a reference file is provided. `pdcam calibrate` also provides a GUI tool for generating fiducial coordinates to calibrate a board by clicking in an image. 

To launch the pdcam server: `pdcam server --reference /path/to/pdcam/repo/board_v4.json`

pdcam provides an HTTP interface for accessing images and the transform used to located the electrode board in the images. For most uses, pdcam only provides a gateway for pdserver to use to access the camera. However, some extra routes are available for making sure everything is working: 
- `localhost:5000/latest` provides an single captured image. 
- `localhost:5000/latest?markup=1` will provide the same image with detected fiducials highlighted. 
- `localhost:5000/video?markup=1` will display an MJPEG video stream with markup of detected fiducials. 

### Launching pdserver

Simply run `pdserver`. This will launch a daemon task which will attempt to connect to a PurpleDrop device and provide an HTTP interface on port 7000. It will automatically disconnect and reconnect if the PurpleDrop is unplugged and plugged back in, or if it is plugged in after started pdserver. 

### Connect to UI and configure parameters

Open up a web browser, and connect to port 7000 on the host running the `pdserver` gateway, e.g. `http://localhost:7000/` if running locally. 

[[/images/UI_example.png|UI Example Screenshot]]

The main feature of the UI is a live display of the overhead camera, with a diagram of the electrodes overlayed, showing which electrodes are active and allowing the electrodes to be controlled interactively with mouse and keyboard. You can also use the UI for changing some board settings, by clicking the "Parameters" button at the top. The parameters can be changed, and they can be saved to persistent flash by clicking the "Save to Flash" button on the parameters dialog. 

The first time you operate your PurpleDrop, you should make sure that a few key settings are at the correct value before turning on the high voltage: 

- *HV Voltage Setting* - This can be set at any value from 60-300V. If it is set too low, it may not be strong enough to control drops, and if it is set too high it is possible to damage the dielectric. When using a 6um mylar film dielectric, 240V is recommended.
- *Top Plate Pin* - This must be set to the pin number which is connected to the top plate. For the MISL electrode board v4, this should be 97. For the MISL electrode board v3, it should be 15. You should never need any other value here, unless you have designed your own electrode board and wired it appropriately to the PurpleDrop (see schematics). 
- *HV Control Enabled* - This boolean must be set to enable the high voltage regulator.

### Scripted control via API

You can control the PurpleDrop -- via the pdserver gateway -- using the JSON-RPC interface at `http://localhost:7000/rpc`. For a complete list of available rpc calls, see `http://localhost:7000/rpc/map`. 

If you are using python, the [pdclient](https://github.com/uwmisl/pdclient) library provides utilities for controlling the PurpleDrop, including client-side feedback control of heater temperature.


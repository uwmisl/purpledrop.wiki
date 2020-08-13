# Hardware Setup

## Powering the PurpleDrop

The PurpleDrop has two power inputs: The micro-USB connector and a 2.1x5.5mm barrel connector for AUX power. The AUX power is wired by diode-OR, so that when the voltage at the AUX input exceeds the USB voltage by more than about about 0.3V, it will be used as the power source. This can be useful for monitoring the power draw (e.g. on a benchtop power supply), or when high current draw is necessary (e.g. when driving heaters). 

The nominal power draw of the PurpleDrop is about 100mA @ 5V, which can be readily supplied by a USB port. However, when using the heater outputs, the current draw can be up to 1.9A, which will exceed the capabilities of many USB ports. When using the heater, it is recommended to connect a 5.5 to 6V power supply to the AUX power connector. 

## Selecting the top-plate output pin

One of the HV507 high voltage outputs is used to drive the top-plate, and this pin is connected to additional circuitry for current sensing. 
Steering resistors (R1-R6) can be used to choose between two options for this pin: 

- Config A (R1, R5, R6) selects pin 97 (used with electrode board v4)
- Config B (R2, R3, R4) selects pin 15 (used with electrode board v3)

Only one set of resistors should be populated. 

> Note that on rev6 of the PurpleDrop (to be fixed in 6.1) the silkscreen incorrectly labels Config A as pin 93

# Software Setup

The PurpleDrop can be plugged into any computer's USB port, and the [pdserver](https://github.com/uwmisl/purpledrop-driver) program that controls it is written in python and should work on any OS. However, it is primarily developed and tested on linux. A Raspberry Pi can make a very good gateway for the PurpleDrop. It provides a controlled/consistent environment to run the software, and the Raspi camera module can be used to provide overhead video. 

The details given here are for an Ubuntu based linux distro. Other platforms may require some tweaking, but the overall process will be similar.

## Installation

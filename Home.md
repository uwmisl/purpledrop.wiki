Welcome to the [PurpleDrop](https://purpledrop.io) documentation wiki. 

The PurpleDrop is an open source digital microfluidic (DMF) device designed at the [Molecular Information Systems Lab](https://misl.cs.washington.edu/) at the University of Washington. 

# Documentation

## Hydrophobic surface preparation

In addition to the electronics hardware, you will need a hydrophobic dielectric layer and top plate. These provide the surfaces on which the drops are actuated. See [[Hydrophobic Surface Preparation|]] for instructions on how to assemble these.

## PurpleDrop setup

See [[PurpleDrop 6.0 Setup and Usage]] for instructions on how to get started with the PurpleDrop hardware and software. 

# Links

## Hardware Designs

[PurpleDrop Main Board](https://github.com/uwmisl/purpledrop/tree/master/hardware) - The primary controller board with high voltage drivers and sensors

The drop actuation surface is provided by a removable cartridge board that installs onto the main board. Some examples of electrode board designs can be found here:
 
[Electrode Board v3](https://github.com/uwmisl/purpledrop/tree/master/cartridge) 

[Electrode Board v4](https://github.com/uwmisl/pd-electrodeboard-pcb-v4)

## Software Repositories

[purpledrop-stm32](https://github.com/uwmisl/purpledrop-stm32) - The embedded software which runs on the PurpleDrop microcontroller

[purpledrop-driver](https://github.com/uwmisl/purpledrop-driver) - The python driver/gateway for controlling a PurpleDrop

[pdclient](https://github.com/uwmisl/pdclient) - A python library for writing scripts to control PurpleDrop via the pdserver HTTP API

[puddle](https://github.com/uwmisl/puddle) - A high level system for reliably controlling microfluidic devices (puddle is not currently being actively maintained and requires some updates to work with the current PurpleDrop interfaces)
## Introduction to the Architecture
The first layer of abstraction, sblj.py, aims to turn turn LabJacks into objects which can then be manipulated in code. The architecture starts by defining a generic LabJack object using the LJM library. Upon this generic model, we branch off to specialized LabJack modules to accommodate the needs of the OVRO antennas and down-converters. In order to effectively detect and report errors, architecturally specialized errors are defined in the architecture. In attempt to keep the constants referenced, a constants file may be provided as necessary.

### Errors
**UnknownDeviceError**: Custom error for handling in upper wrapper. Takes the LJMError from the LabJack LJM Library and wraps it so that the device of question can be easily identified. This error should indicatesthat the parameters passed to initiate a StarburstLJ object do not correspond to any connected LabJacks.

**NoConnectionError**: Custom error for checking that a giving StarburstLJ object has a viable connection before trying to retrieve or send data.

**InvalidLOFreqError**: Custom error for checking that a given LO setting is valid when trying to change.

### LabJack Modules
**StarburstLJ**: Custom object that represents a single generic LabJack unit used in the Starburst project.

**LONoiseLJ**: Custom object that represents a LO/Noise Source LabJack control unit used in the Starburst project.

**AntennaLJ**: Custom object that represents a Antenna LabJack control unit used in the Starburst project.

## Instantiating and Connecting to LabJacks
In order to instantiate a LabJack module object, the following parameters must be given:
1. Identifier: a serial number, IP address, or a name (naming will be described further in detail under Naming).
2. Connection Type: a string representation of how the LabJack is connected to server/computer.
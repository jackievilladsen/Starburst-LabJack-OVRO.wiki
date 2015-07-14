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
In order to instantiate a LabJack module object, the following parameters must be given (the connection type is by default "ETHERNET" and device type "T7"):

1. Identifier: a string of a serial number, IP address, or a name (naming will be described further in detail under Naming). Use "ANY" to connect to any possible LabJack device given. 

2. Connection Type: a string representation of how the LabJack is connected to server/computer. Valid examples include "USB", "ETHERNET", and "TCP". 

3. Device Type: a string representation of the LabJack type. For the Starburst project, we are working with "T7" LabJacks.

Example code to instantiate LabJacks:

    import sblj    
    lj1 = sblj.StarburstLJ("470011557", "USB", "T7")
    lj2 = sblj.LONoiseLJ("470011557", "ETHERNET")
    lj3 = sblj.AntennaLJ("AntennaA")

When finished with connection to LabJacks, disconnect from them by calling the `disconnect()` function as such:

    lj3.disconnect()

## Naming LabJacks
It is possible to name LabJacks so that identifying them will be easier. An initial connection, however, is required to set up the name of each device. Using "ANY" as an identifier with one LabJack at a time can be used to achieve an initial connection. Once connected, change the name of each LabJack by calling the `setLJName(name)` method where `name` is the new designated name. 

Example:

    import sblj
    lj = sblj.AntennaLJ("ANY")
    lj.setLJName("AntennaA")

**Important**: Note that LabJack names can only contain up to 49 characters and cannot contain periods. If `name` does not satisfy these two requirements, a TypeError will be raised. Also, after calling the methods, the LabJack MUST be physically reset before the name change takes effect.
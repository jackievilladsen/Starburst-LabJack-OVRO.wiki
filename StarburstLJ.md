The StarbustLJ object is the generic implementation of a LabJack. It provides the common methods across all the modules. Specifically, it provides for connecting and disconnecting to the LabJacks, offers a way to set the names of the LabJacks, and query for physical parameters that are being monitored. 

## Connect/Disconnect
The `connect()` method is called at instantiation, and can be called again after `disconnect` to avoid creating an entirely new object in the case that a connection is needed again. When finished with a connection, it is best to disconnect before terminating a program to avoid leaks of any kind. 

## Setting Name
Refer to "Getting Started (Bottom Layer): Naming LabJacks" for explanation on how to name LabJacks. 

## getParams(list)
The `lj.getParams(list)` method is the query in order to retrieve physical data from the LabJacks. For different LabJack modules (StarburstLJ, LONoiseLJ, or AntennaLJ), different parameters are offered to query, with some common across all three modules. The parameter `list` to the method is a list of keys (as strings) as to which parameters are to be returned in a dictionary. By default, the `list` parameter includes all monitored values. The following table lists the common keys across all three modules and what they respectively return:

Key | Description
--- | ---
LJTEMP | Temperature of the CPU unit of the LabJack in Kelvin.
LJAIRTEMP | Temperature of the surrounding environment of the LabJack in Kelvin.
POW_24V | Voltage reading of the +24V input power in volts.
POW_15V | Voltage reading of the +15V input power in volts.
POW_12V | Voltage reading of the +12V input power in volts.
POW_5V | Voltage reading of the +5V input power in volts.
POW_S5V | Voltage reading of switched +5V input power in volts.
POW_N5V | Voltage reading of the -5V input power in volts.
NAME | Name of LabJack device. (Can be used as identifier.)

Example Usage:

    import sblj 
    lj = sblj.AntennaLJ("AntennaA")
    dict = lj.getParams(["LJTEMP", "POW_24V"])

Regardless of what keys are included in `list`, the dictionary returned will include a key "TIMESTAMP" with a string representation value of the UTC time when the method was called.
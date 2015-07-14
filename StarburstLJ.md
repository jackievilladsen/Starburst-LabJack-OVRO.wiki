The StarbustLJ object is the generic implementation of a LabJack. It provides the common methods across all the modules. Specifically, it provides for connecting and disconnecting to the LabJacks, offers a way to set the names of the LabJacks, and query for physical parameters that are being monitored. 

## Connect/Disconnect
The `connect()` method is called at instantiation, and can be called again after `disconnect` to avoid creating an entirely new object in the case that a connection is needed again. When finished with a connection, it is best to disconnect before terminating a program to avoid leaks of any kind. 

## Setting Name
Refer to "Getting Started (Bottom Level): Naming LabJacks" for explanation on how to name LabJacks. 


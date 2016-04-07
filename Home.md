# Starburst LabJack Python Wrapper
The Starburst LabJack Python Wrapper aims to provide an easy-to-use method for users to communicate with the Starburst LabJacks. The wrapper consists of two layer of abstraction, the first which communicates directly with the LabJacks reading and writing to both the digital and analog pins, and the second which handles the three LabJacks in the Starburst system together. The code was written by Loko Kung through the Caltech SURF program and is maintained by Jackie Villadsen.

## Python Dependencies 
The LJM Python Library found [here](http://labjack.com/support/ljm/examples/python) is the core third-party dependency of the Starburst LabJack Python Wrapper. The library is used to both read and write to the registers located on the LabJacks.  The LJM drivers are also required: [https://labjack.com/support/software/installers/ljm].

The Python wrapper is written for Python 2 only. The wrapper and tests are incompatible with Python 3. 

## LabJack Pin References
The LabJacks and daughterboards are documented [here](https://www.ovro.caltech.edu/ovro-technical/projects/eovsa-starburst/starburst/downconverter/labjack-monitor-and-control/labjack-index.html), including LabJack pin-outs and the daughterboard schematic.
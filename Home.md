# Starburst LabJack Python Wrapper
The Starburst LabJack Python Wrapper aims to provide an easy to use API for users to communicate with the LabJacks used in the Starburst project. The wrapper consists of two layer of abstraction, the first which communicates directly with the LabJacks reading and writing to both the digital and analog pins, and the second which handles the LabJack objects provided by the first layer to handle Starburst specific hardware. Written in compliance to object oriented architecture, the wrapper provides unit testing through the use of monkey patching dependencies drawn from the LJM Python library supplied from LabJack Corporation. The project is monitored under the Caltech SURF program and funded with the help of the Flintridge Foundation.

## Python Dependencies 
The LJM Python Library found [here](http://labjack.com/support/ljm/examples/python) is the core third-party dependency of the Starburst LabJack Python Wrapper. The library is used to both read and write to the registers located on the LabJacks.

The Python wrapper is also written Python 2 only. The wrapper and tests are incompatible with Python 3. 

## Project Supervision
The Starburst LabJack Python Wrapper project is supervised under:

**James Lamb**

**Anthony Readhead**

**Jackie Villadsen**

**Ryan Monroe**

## LabJack Pin References
The pin-outs of the LabJacks is documented [here](https://www.ovro.caltech.edu/ovro-technical/projects/eovsa-starburst/starburst/downconverter/labjack-monitor-and-control/Signal%20mapping%20and%20calibration.xlsx). The daughter board associated with the LabJack is also documented [here](https://www.ovro.caltech.edu/ovro-technical/projects/eovsa-starburst/starburst/downconverter/labjack-monitor-and-control/pcb/JWL-0067%20LabJack%20interface%20board.pdf). 
This is how you install MachLine.

# Prerequisites
* A Fortran compiler. We have developed MachLine using gfortran on Linux. No other compilers have been tested.
* We recommend ParaView for data visualization. It can be downloaded [here](https://www.paraview.org).

# Installation

## Linux
On Linux systems, open the terminal and navigate to the MachLine directory. Execute

```
make
```

## Windows
MachLine has not yet been tested on Windows systems.

## Mac
MachLine has not yet been tested on Mac systems.

# Testing the Installation
For unit tests, we use pytest. Information on installing Python and the pytest module may be found [here](https://docs.pytest.org/en/6.2.x/). Once pytest is installed, unit tests are run from the main MachLine directory simply by executing

```
py.test
```
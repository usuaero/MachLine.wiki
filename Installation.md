# Prerequisites
* A Fortran compiler. We have developed MachLine using [gfortran](https://gcc.gnu.org/fortran/) on Linux. No other compilers have been tested.
* OpenMP (usually comes with gfortran) and make.
* We recommend ParaView for data visualization. It can be downloaded [here](https://www.paraview.org).

# Installation

## Linux
On Linux systems, open the terminal and navigate to the MachLine directory. Simply execute

```
make
```

## Windows
MachLine has not yet been tested on Windows systems. Please try it out and let us know what (if any) issues you have.

## Mac
MachLine has not yet been tested on Mac systems. Please try it out and let us know what (if any) issues you have.

# Testing the Installation
For unit tests, we use pytest. Information on installing Python and the pytest module may be found [here](https://docs.pytest.org/en/6.2.x/). Once pytest is installed, unit tests are run from the main MachLine directory simply by executing

```
py.test test/
```
on Linux. The command is somewhat different on other operating systems. Please read the pytest documentation for more information.
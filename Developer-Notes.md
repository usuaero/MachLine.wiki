Here, we will document the inner workings of MachLine. Unfortunately, I don't think this will ever be comprehensive. However, this, along with the code comments, should ease the learning curve for new developers.

At this point, we don't have any plan for implementing community development. Development efforts will remain in-house for the time being.

## General Development Philosophy
MachLine is:

* Object-oriented *(using type-bound procedures)*
* Well-commented
* Easily-extensible
* Modular

You can read more about type-bound procedures [here](https://www.intel.com/content/www/us/en/docs/fortran-compiler/developer-guide-reference/2023-0/type-bound-procedures.html). They take a minimal amount of extra effort and are the right way to do things.

### Resources
For learning OpenMP, [this YouTube playlist](https://youtube.com/playlist?list=PLLbPZJxtMs4ZHSamRRYCtvowRS0qIwC-I) is extremely helpful.

[Here](https://www.youtube.com/playlist?list=PLpGzjcPNyBoAxRh2ATpsV_Xr2nSc8hDqs) is the series of videos made by Cory Goates to introduce members of the lab to Fortran.

[This webpage](https://fortranwiki.org/fortran/show/Tutorials) provides a pretty extensive list of Fortran tutorials.

## Source Code Exposition
On each of the following pages, we've tried to make notes about each of the modules present in the MachLine source code. The source code is divided between the ```src/``` and ```common/``` directories. The idea is to keep code unique to MachLine in ```src/``` and more generally-usable code in ```common/```.

### ```src/```
[Main Program](main)

[Panel Solver Module](panel_solver)

[Surface Mesh Module](surface_mesh)

[Panel Module](panel)

[Edge Module](edge)

[Vertex Module](vertex)

[Flow Module](flow)

[Wake Mesh Module](wake_mesh)

[VTK Module](vtk)

### ```common/```
[Helper Module](helpers)

[JSON Module](json)

[JSON Extension Module](json_xtnsn)

[Linked List Module](linked_list)

[Math Module](math)

## Unit Testing
MachLine utilizes unit tests for ensuring proper function of the code upon new installation. These tests are also implemented for regression testing. For notes on the unit tests, see [Unit Tests](Unit-Tests).

## Features on ```test``` Branch to be Added to Docs on Merge
the ```test``` branch is where all new features should be added, but the documentation reflects the ```main``` branch. Here is where we keep track of features added in test that will need to be added to the wiki as soon as ```test``` is merged into ```main```.

* Control point offset types
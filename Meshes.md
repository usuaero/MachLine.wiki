This page describes the types of meshes which can be used by MachLine and some tips for creating realiable meshes.

## General Tips
MachLine meshes should be watertight and represent solid bodies (no thin-wing representations). MachLine can only handle triangular panels. Mesh files containing higher-order polygons will be rejected. MachLine outputs all results files as .vtk files.

## Allowable Mesh Types

### VTK
MachLine can read in a .vtk mesh file. Certain types of .vtk files define multiple points per line in the ```POINTS``` section. MachLine does not detect this, and so such mesh files are not allowed. The .vtk file should have only on point defined per line.

### STL
MachLine can read in a .stl mesh file.

### TRI
MachLine can read in a .tri mesh file.
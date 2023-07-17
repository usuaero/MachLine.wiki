This page describes the types of meshes which can be used by MachLine and some tips for creating realiable meshes.

## General Tips
MachLine meshes should be watertight. One exception to this is in supersonic flow. Since influences do not propagate upstream in supersonic flow, aft-facing blunt faces (such as the base of a missile) may be left open (unpaneled), and the solution quality will not be negatively affected. In all other cases, supplying a non-watertight mesh to MachLine may result in poor results.

Currently, thin-wing representations are not possible in MachLine due to how Dirichlet boundary conditions function. Thus, all meshes should represent solid bodies with a clearly-defined interior. The interior direction is opposite the panel normal vector. The panel normal vector is oriented in the right-hand direction with respect to the ordering of the panel vertices in the mesh file.

MachLine can only handle triangular panels. Mesh files containing higher-order polygons will be rejected.

## Allowable Mesh Types
For all these mesh types, MachLine is only able to read in ASCII. Binary files are not allowed.

### VTK
MachLine can read in a .vtk mesh file. Certain types of .vtk files define multiple points per line in the ```POINTS``` section. MachLine does not detect this, and so such mesh files are not allowed. The .vtk file should have only one point defined per line.

### STL
MachLine can read in a .stl mesh file. The .stl files are the least efficient way to read in a mesh and will run slowest of the capabilities available in MachLine.

### TRI
MachLine can read in a .tri mesh file. There are known issues with .tri files which are currently being looked into.
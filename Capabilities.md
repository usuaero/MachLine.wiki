Here is a list of the capabilities currently implemented in MachLine:

| Category | Capability |
| -------- | ---------- |
| Freestream Condition | Incompressible, Compressible Subsonic (subcritical), Compressible Supersonic |
| Supersonic Surfaces | Subinclined only. |
| Boundary-Condition Formulation | Dirichlet (Morino, source-free) |
| Mesh Import | .vtk, .stl (single body), .tri |
| Singularity Distributions | Doublet: linear (recommended) or quadratic (in beta)); Source: constant (recommended) or linear (in beta) |
| Pressure Calculation | Incompressible, Isentropic, Second-Order, Slender-Body, Linear |
| Subsonic Pressure Corrections | Prandtl-Glauert, Karman-Tsien, Laitone |
| Wake Generation | Automatic straight wakes; automatic wake-shedding edge determination (limited) |
| Linear System Solver | GMRES, LU Decomposition, Block-Jacobi, Block-Successive-Overrelaxation, Purcell's Method |
| Off-Body Data | Potentials at user-supplied points |
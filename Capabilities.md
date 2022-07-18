Here is a list of the capabilities currently implemented in MachLine:

| Category | Capability |
| -------- | ---------- |
| Freestream Condition | Incompressible, Compressible Subsonic (subcritical), Compressible Supersonic |
| Supersonic Surfaces | Subinclined only. |
| Boundary-Condition Formulation | Dirichlet (Morino, source-free) |
| Mesh Import | .vtk, .stl (single body), .tri |
| Singularity Distributions | Doublet (linear (recommended), quadratic (in beta)), Source (constant (recommended), linear (in beta)) |
| Pressure Calculation | Incompressible, Isentropic, Second-Order, Slender-Body |
| Subsonic Pressure Corrections | Prandtl-Glauert, Karman-Tsien, Laitone |
| Wake Generation | Automatic straight wakes; automatic wake-shedding edge determination (limited) |
| Linear System Solver | LU Decomposition, Block-Jacobi, Block-Gauss-Siedel, Purcell's Method |
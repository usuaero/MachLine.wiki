This page discusses some aspects of flow modeling using panel methods

## Wakes
Wakes are sheets of vorticity shed aft of lifting surfaces. In potential flow, wakes are sheets of varying doublet strength (vorticity) representing the inviscid limit of the true viscous wake shed by the lifting surface. This shed vorticity is responsible for downwash on the lifting surface, which reduces lift and produces induced drag.

A doublet panel induces a jump in velocity potential between its two faces. This means that the velocity potential is discontinuous across the wake sheet. As such, the velocity potential on the outer surface of the body is discontinuous where the wake is shed from the body, typically sharp trailing edges. As the inner potential is continuous at such intersections, it is necessary for there to be a discontinuity in doublet strength at these intersections. At edges which shed wake panels, the strength of these wake panels is determined by the difference in doublet strength between the two panels forming that edge. This ensures that a line vortex is not formed at wake-shedding edges, even though the doublet strength on the body is discontinuous.

Within MachLine, wakes are generated automatically, but the user has some freedom in specifying how this should be done. For example, if the user desires to perform a nonlifting analysis, then they may specify that there be no edges on the body at which the doublet strength is discontinuous and no wake panels shed. The user may also specify the maximum flow-turning angle which is allowed on the surface before a wake is shed.

In supersonic flows, influences do not propagate upstream. Thus, in many cases, it is unnecessary to explicitly model the wake (for example, on a single straight wing with supersonic trailing edges). In this case, however, the doublet strength still must be discontinuous along edges from which the wake is shed, even though the wake itself is not present. This may be affected by specifying in the input file that a wake is present but it is not to be appended.

How exactly MachLine models the wake is set in the input file, described [here](Input-File-Structure#Geometry).

## Formulations
There are multiple different ways or formulations in which the mass-flux boundary condition may be enforced in potential flow methods, several of which are implemented in MachLine. The formulation is specified in the input file, described [here](Input-File-Structure#Solver).

### Morino Formulation
With the Morino formulation, the inner perturbation potential is chosen to be zero. From this, the source strengths are calculated explicitly as a function of the freestream velocity to satisfy the zero mass-flux boundary condition. A set of control points is then placed within the body and the doublet strengths are solved for such that the perturbation potential at each of these control points is zero.

### Source-Free Formulation
With the source-free formulation, the inner total potential is chosen to be zero. The choice means that the source strengths are all zero, meaning source contributions never have to be calculated. As with the Morino formulation, a set of control points is placed within the body and the doublet strengths are solved for such that the total potential at each of these control points is zero.

## Matrix Solvers
Application of the Morino or source-free formulation results in the formation of a linear system of equations, the solution of which entirely specifies the flow about the configuration. This linear system may be solved using a variety of matrix solvers. Those implemented in MachLine are described here. Broadly, we may subdivide them into direct and iterative solvers.

### Direct Solvers
MachLine has two direct solvers built in: LU decomposition ("LU" in the input) and Purcell's method ("PURC" in the input). Both use partial pivoting for numerical stability. Direct solvers provide an "exact" solution to the linear system of equations. However, they do so at the expense of computation time. Both LU decomposition and Purcell's method have O(N^3) complexity, making them particularly time-consuming for meshes with large numbers of panels.

### Iterative Solvers
MachLine has two iterative solvers built in: block-Jacobi ("BJAC" in the input) and block-symmetric-successive-overrelaxation ("BSOR" in the input). These are standard block-iterative methods which provide an approximate solution to the linear system of equations. However, for large systems of equations, they are much faster than direct methods.

In testing MachLine, we have found that these iterative solvers perform well for nonlifting flows (i.e. no wake). However, for flows where wakes are present, they fail to converge to an acceptable level of error. As such, we recommend caution when using these iterative methods.

## Pressure Rules
MachLine is capable of using various approaches when calculating the pressure distribution over a given mesh. The incompressible rule must be ran with the other pressure rules deselected; however, if the incompressible rule is deselected, all other pressure rules may be ran together, and the results will all be output to the identified location.

With the incompressible rule, the flow is assumed to be incompressible which has shown to have small effects on the results when the Mach number is less than 0.3. For Mach numbers greater than or equal to 0.3, you can select a subsonic pressure correction to account for compressibility in the flow. Several subsonic pressure corrections are implemented in MachLine. The current options available are the Prandtl-Glauert, Karman-Tsien, and Laitone corrections. These corrections all solve the flow as being incompressible and then alter the results afterwards by applying correction factors. These correction factors implement a coordinate transformation using a 'correction Mach number' and the incompressible pressure coefficient solutions. You can select any and all of these pressure corrections, and MachLine will output the results from each selected pressure correction to the identified location.

All other pressure rules have been shown to produce valid predictions of flow in subsonic and supersonic flow regimes. The subsonic results have shown to be more accurate than the subsonic pressure corrections discussed in the previous paragraph.


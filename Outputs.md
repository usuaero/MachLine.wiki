MachLine can be configured to produce several different outputs once the flow solution has been computed. These outputs are specified in the [Output](Input-File-Structure##Output) section of the input file. There are essentially four types of output from MachLine: body results, control point results, wake results, and slice results. Each are discussed in the following sections.

## Body Results
MachLine will output singularity strengths, velocities, pressures, etc. on the surface of the body being analyzed. If the mesh is being mirrored and the freestream flow is not symmetric with the mesh, then the calculated results on the mirrored half of the mesh may also be exported.

## Control Point Results
To solve the Dirichlet formulations, MachLine places a number of control points inside the configuration and enforces certain conditions at these control points. If specified, MachLine will output the potentials calculated at each of these control points, as well as the control point placement. This may be useful for debugging modeling issues. As with the body, if the mesh is mirrored and the freestream flow is not symmetric, then the results on the set of mirrored control points may also be exported.

## Wake Results
For lifting flows, MachLine will generate a wake mesh emanating from sharp trailing edges. This mesh is separate from the body mesh and so is exported separately. MachLine will export the shape of the wake and the doublet strength on the wake. Due to the nature of the wake, only one wake is ever generated, regardless of mesh mirroring and flow symmetry.

## Slice Results
To view off-body results, the user has the option to have MachLine generate a set of points on a given slice on which the velocity potentials (freestream, total, source-induced, doublet-induced, induced) are calculated. The user selects which plane the slice should be parallel to, the offset in this parallel direction, and the limits in other directions. The user can also select how many points to distribute in each direction. The slice data will be written out to a csv file and may then be rendered using data analysis software.
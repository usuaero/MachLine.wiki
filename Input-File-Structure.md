Currently, MachLine is run through the command line only. When the executable is run, the user must give an input file which specifies the geometry, flow condition, solver options, etc. This page describes the structure of the input file and the options available to the user.

## Units and Coordinates
Before proceeding, we should note that MachLine is ignorant of any units of measure. It assumes that the user has given the inputs and will parse the results using a coherent unit system.

MachLine also has no native coordinate system. It simply uses the coordinates the mesh uses.

## Example Input
MachLine uses the common JSON file format for input. JSON files have a nested dictionary structure, where information is stored in key-value pairs. A basic MachLine input file looks like the following:

example_input.json
```javascript
{
    "flow": {
        "freestream_velocity": [ 100.0, 0.0, -10.0 ]
    },
    "geometry": {
        "file": "my_swept_wing.vtk",
        "wake_model": {
            "wake_shedding_angle": 90.0,
            "trefftz_distance": 100.0,
            "N_panels": 1
        },
        "reference": {
            "area": 1.0
        }
    },
    "solver": {
        "formulation": "morino"
    },
    "output": {
        "body_file": "swept_wing_result.vtk",
        "wake_file": "wake_result.vtk",
        "control_point_file": "control_point_result.vtk"
    }
}
```

## Input Specification
As shown above, MachLine input files have four main parts: flow, geometry, solver, and output. We will describe each of these and the options available in turn.

### Flow
The flow section describes the freestream flow into which the mesh is inserted. It is structured as follows:

```json
{
    ...
    "flow" : {
        "freestream_velocity" : [<X VELOCITY>, <Y VELOCITY>, <Z VELOCITY>],
        "gamma" : <GAMMA>,
        "freestream_mach_number" : <MACH>
    },
    ...
}
```
The available options for each of these parameters are as follows:

| Key | Value Type | Required? | Default Value | Description |
| --- | ---------- | --------- | ------------- | ----------- |
| freestream_velocity | list of floats | yes | N/A | Oncoming freestream velocity described in the mesh coordinate system. |
| gamma | float | no | 1.4 | Freestream ratio of specific heats. |
| freestream_mach_number | float | no | 0.0 | Freestream Mach number. From this and the freestream velocity, MachLine will infer the freestream speed of sound and all other relevant flow variables. |
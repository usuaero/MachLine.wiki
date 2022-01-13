# Input File Structure
Currently, MachLine is run through the command line only. When the executable is run, the user must give an input file which specifies the geometry, flow condition, solver options, etc. This page describes the structure of the input file and the options available to the user.

MachLine uses the common JSON file format for input. JSON files have a nested dictionary structure, where information is stored in key-value pairs. A basic MachLine input file looks like the following:

example_input.json
```json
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
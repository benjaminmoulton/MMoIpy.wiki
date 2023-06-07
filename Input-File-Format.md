# Input File Format

### Coordinate System
The coordinate systems used in MMoIpy are the same as those used in [Moulton and Hunsaker](https://doi.org/10.2514/6.2023-2432). Generally, the aircraft coordinate frame is used, with the *x*-axis out the nose, the *y*-axis out the right wing, and the *z*-axis out the bottom. In the case of the cylinder and rotor the long axis is aligned with the *x*-axis. For more information, see Moulton and Hunsaker.

### JSON Format
A JSON file format is used for the input structure. The input structure can be read in as a JSON file or as a python dictionary.

## Example Input File
```json
{
    "components" : {
        "main" : {
            "ID" : 1,
            "type" : "symmetric_airfoil",
            "side" : "both",
            "connect_to" : {
                "ID" : 0,
                "location" : "tip",
                "dx" :  0.0,
                "dy" :  0.0,
                "dz" :  0.0,
                "y_offset" : 0.0
            },
            "mass" : 1.0,
            "semispan" : 4.95968499764999,
            "sweep" : 40.5,
            "dihedral" : 10.0,
            "chord" : 2.75,
            "thickness" : 0.12
        },
        ...
    }
}
```

## General Format
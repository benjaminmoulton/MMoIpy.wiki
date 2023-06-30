# Input File Format

<!--- commented out --->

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
        "sphere" : {
            "ID" : 2,
            "type" : "ellipsoid",
            "connect_to" : {
                "ID" : 1,
                "location" : "root",
                "dx" :  -1.0,
                "dy" :  0.0,
                "dz" :  0.5
            },
            "mass" : 0.25,
            "outer_semi_x_axis" : 0.12,
            "inner_semi_x_axis" : 0.06
        },
        ...
    }
}
```

## General Format
As shown above, each component in the input file has a format
```json
        "component_name" : {
            "ID" : ...,
            "type" : ...,
            "connect_to" : {
                "ID" : ...,
                "location" : ...,
                "dx" :  ...,
                "dy" :  ...,
                "dz" :  ...,
                "y_offset" :  ...
            },
            <mass or density> : ...,
            "orientation" : ...,
            ...
        }
```
Descriptions for these general parameters are given below:
| key | type | description | allowable values | required | default value |
| ---- | ---- | ---- | ---- | ---- | ---- |
| `"component_name"` | string | Unique name for the component. Used in reporting to the screen. | - | required | - |
| `"ID"` | int | Unique id number for the part. Used to reference components to each other | >=1 | required | none |
| `"type"` | string | The component type. Used to determine which set of equations to use. | "symmetric_airfoil", "diamond_airfoil", "rotor", "cylinder", "sphere", "cuboid" | required | none |
| `"connect_to"` | dict | Dictionary of connection parameters. | - | optional | empty |
| `"mass"` or `"density"` | float | The mass or density of the component. If both mass and density are specified, density is used. | float | required | - |
| `"orientation"` | list of floats | Orientation of the component as euler angles in degrees, as [phi, theta, psi]. | - | optional | [0.0, 0.0, 0.0] |

with `"connect_to"` parameters:
| key | type | description | allowable values | required | default value |
| ---- | ---- | ---- | ---- | ---- | ---- |
| `"ID"` | int | ID number of the component to which the part should be connected. | >=0 | optional | 0 |
| `"location"` | string | Location to which to connect to part specified from `"ID"`. Note, specified part location only applies to wing components, all other components "tip" = "root". | "tip", "root" | optional | "tip" |
| `"dx"` | float | Shifting positional value for the component coordinate frame origin with respect to the system coordinate frame in the *x*-direction. Positive is forward. | float | optional | 0.0 |
| `"dy"` | float | Shifting positional value for the component coordinate frame origin with respect to the system coordinate frame in the *y*-direction. Positive is to the right. | float | optional | 0.0 |
| `"dz"` | float | Shifting positional value for the component coordinate frame origin with respect to the system coordinate frame in the *z*-direction. Positive is downward. | float | optional | 0.0 |
| `"y_offset"` | float | A displacement between the root of each wing from the origin. Only used for wing components. Where only one side of the wing is specified, treated as an addition to the `"dy"` input. | float | optional | 0.0 |

## Symmetric Airfoil Wing Component
A symmetric airfoil wing component is visualized as

![Symmetric Airfoil Wing](https://github.com/benjaminmoulton/MMoIpy/blob/main/docs/wing.png) 

and has an input format
```json
        "component_name" : {
            ...general properties...,
            "type" : "symmetric_airfoil",
            "thickness_distribution_coefficients" : ...,
            "side" : ...,
            "semispan" : ...,
            "chord" : ...,
            "thickness" : ...,
            "sweep" : ...,
            "dihedral" : ...
        }
```
with the following unique properties:
| key | type | description | allowable values | required | default value |
| ---- | ---- | ---- | ---- | ---- | ---- |
| `"thickness_distribution_coefficients"` | string or list of floats | The five airfoil coefficients used to define the symmetric airfoil thickness distribution defined by Abbott and Von Doenhoff (*Theory of Wing Sections*, 1959). If "open_trailing_edge" specified, [2.969, -1.260, -3.516, 2.843, -1.015]. If "closed_trailing_edge" specified, [2.969, -1.260, -3.516, 2.843, -1.036]. If "closed_hunsaker" specified, [2.980, -1.320, -3.286, 2.441, -0.815]. | "open_trailing_edge", "closed_trailing_edge", "closed_hunsaker", or list of five floats | optional | "open_trailing_edge" |
| `"side"` | string | Which side of the wing to include. | "left", "right", or "both" | optional | "right" |
| `"semispan"` | float | Semispan of the wing.  | float | optional | 1.0 |
| `"chord"` | float or 2D list of floats | Chord of the wing. | - | optional | 1.0 |
| `"thickness"` | float or 2D list of floats | Thickness in percent chord of the wing. | - | optional | 0.1 |
| `"sweep"` | float or 2D list of floats | Shearing quarter-chord sweep of the wing, in degrees. | - | optional | 0.0 |
| `"dihedral"` | float or 2D list of floats | Dihedral angle of the wing with respect to the system coordinate frame, in degrees. | - | optional | 0.0 |

The "hunsaker_closed" terms were developed by Hunsaker et. al. ( [*Geometric Definition and Ideal Aerodynamic Performance of Parabolic
Trailing Edge Flaps*](https://doi.org/10.35840/2631-5009/7526), 2019 ).

Those properties that can be specified as a float or a 2D list of floats may be specified with the first column as span fractions, and the second column as values at the specified span fraction, as
```json
            "property" : [
                [0.0, <value_at_wing_root>],
                [<some_span_fraction>, <some_value>],
                ...
                [<some_span_fraction>, <some_value>],
                [1.0, <value_at_wing_tip>]
            ]
```
For more information on this, see the documentation for the USU AeroLab tool MachUpX [here](https://machupx.readthedocs.io/en/latest/creating_input_files.html#:~:text=%E2%80%9Ctwist%E2%80%9D%20%3A%20float%2C%20array,in%20radians.). Because of this, a linear distribution can be specified for sweep and dihedral though the method only works for constant sweep and dihedral angles. If linear distributions for sweep and/or dihedral are given, MMoIpy will determine requisite constant values for each discrete section of the component so the quarter-chord locations of each wing segment align.

## Diamond Airfoil Wing Component
The diamond airfoil wing component is visualized as

![](https://github.com/benjaminmoulton/MMoIpy/blob/main/docs/diamond_wing.png) 

and can be specified almost exactly as the symmetric airfoil wing component. The only difference is rather than specifying a `"thickness_distribution_coefficients"` list, you must specify a `"max_thickness_location"`, as:
| key | type | description | allowable values | required | default value |
| ---- | ---- | ---- | ---- | ---- | ---- |
| `"max_thickness_location"` | float | Max thickness location of the diamond airfoil in percent chord. | - | optional | 0.5 |

## Rotor
A rotor component is visualized as

![](https://github.com/benjaminmoulton/MMoIpy/blob/main/docs/propeller.png) 

and has an input format
```json
        "component_name" : {
            ...general properties...,
            "type" : "rotor",
            "thickness_distribution_coefficients" : ...,
            "number_of_blades" : ...,
            "diameter_hub" : ...,
            "diameter_rotor" : ...,
            "rotation_rate" : ...,
            "chord" : ...,
            "thickness" : ...
        }
```
with the following unique properties:
| key | type | description | allowable values | required | default value |
| ---- | ---- | ---- | ---- | ---- | ---- |
| `"thickness_distribution_coefficients"` | string or list of floats | The five airfoil coefficients used to define the symmetric airfoil thickness distribution defined by Abbott and Von Doenhoff (*Theory of Wing Sections*, 1959). If "open_trailing_edge" specified, [2.969, -1.260, -3.516, 2.843, -1.015]. If "closed_trailing_edge" specified, [2.969, -1.260, -3.516, 2.843, -1.036]. If "closed_hunsaker" specified, [2.980, -1.320, -3.286, 2.441, -0.815]. | "open_trailing_edge", "closed_trailing_edge", "closed_hunsaker", or list of five floats | optional | "open_trailing_edge" |
| `"number_of_blades"` | int | Number of blades of the rotor.  | whole number | optional | 2 |
| `"diameter_hub"` | float | Diameter of the hub of the rotor. Note, this component does not have a hub cylinder, this value is merely used to specify the root location of the rotor blades..  | - | optional | 1.0 |
| `"diameter_rotor"` | float | Diamter of the rotor blade tips.  | float | optional | 2.0 |
| `"rotation_rate"` | float | Rotation rate of the rotor.  | float | optional | 0.0 |
| `"chord"` | 2D list of floats | Chord of each rotor blade, specified at the root and the tip. | - | optional | [[0.0, 1.0], [1.0, 1.0]] |
| `"thickness"` | 2D list of floats | Thickness in percent chord of each rotor blade, specified at the root and the tip. | must have zero and 1 in the first column. | optional | [[0.0, 0.12], [1.0, 0.12]] |

## Cylinder
A cylinder component is visualized as

![](https://github.com/benjaminmoulton/MMoIpy/blob/main/docs/cylinder.png) 

and has an input format
```json
        "component_name" : {
            ...general properties...,
            "type" : "cylinder",
            "length" : ...,
            "base_outer_semi_y_axis" : ...,
            "base_outer_semi_z_axis" : ...,
            "base_inner_semi_y_axis" : ...,
            "base_inner_semi_z_axis" : ...,
            "top_outer_semi_y_axis" : ...,
            "top_outer_semi_z_axis" : ...,
            "top_inner_semi_y_axis" : ...,
            "top_inner_semi_z_axis" : ...
        }
```
with the following unique properties:
| key | type | description | allowable values | required | default value |
| ---- | ---- | ---- | ---- | ---- | ---- |
| `"length"` | float | The length of the cylinder. Note, the cylinder is aligned so the length is in the *x*-direction before orientation changes. | - | optional | 1.0 |
| `"base_outer_semi_y_axis"` | float | The outer semi-*y*-axis of the ellipse that forms the base of the cylinder. | - | optional | 1.0 |
| `"base_outer_semi_z_axis"` | float | The outer semi-*z*-axis of the ellipse that forms the base of the cylinder. | - | optional | `"base_outer_semi_y_axis"` |
| `"base_inner_semi_y_axis"` | float | The inner semi-*y*-axis of the ellipse that forms the base of the cylinder. | - | optional | 0.0 |
| `"base_inner_semi_z_axis"` | float | The inner semi-*z*-axis of the ellipse that forms the base of the cylinder. | - | optional | `"base_inner_semi_y_axis"` |
| `"top_outer_semi_y_axis"` | float | The outer semi-*y*-axis of the ellipse that forms the top of the cylinder. | - | optional | `"base_outer_semi_y_axis"` |
| `"top_outer_semi_z_axis"` | float | The outer semi-*z*-axis of the ellipse that forms the top of the cylinder. | - | optional | `"top_outer_semi_y_axis"` |
| `"top_inner_semi_y_axis"` | float | The inner semi-*y*-axis of the ellipse that forms the top of the cylinder. | - | optional | `"base_inner_semi_y_axis"` |
| `"top_inner_semi_z_axis"` | float | The inner semi-*z*-axis of the ellipse that forms the top of the cylinder. | - | optional | `"top_inner_semi_y_axis"` |

## Half-Cylinder
The half-cylinder component is visualized as

![](https://github.com/benjaminmoulton/MMoIpy/blob/main/docs/half_cylinder.png) 

and can be specified exactly as the cylinder component. The only difference is rather than specifying the type as `"type" : "cylinder"`, you must specify the type as `"type" : "half_cylinder"`. The half-cylinder is the part of the cylinder that lies in the +*y*-region. The orientation can be specified to rotate it to a desired orientation.

## Ellipsoid
An ellipsoid component is visualized as

![](https://github.com/benjaminmoulton/MMoIpy/blob/main/docs/ellipsoid.png) 

and has an input format
```json
        "component_name" : {
            ...general properties...,
            "type" : "sphere",
            "outer_semi_x_axis" : ...,
            "outer_semi_y_axis" : ...,
            "outer_semi_z_axis" : ...,
            "inner_semi_x_axis" : ...,
            "inner_semi_y_axis" : ...,
            "inner_semi_z_axis" : ...
        }
```
with the following unique properties:
| key | type | description | allowable values | required | default value |
| ---- | ---- | ---- | ---- | ---- | ---- |
| `"outer_semi_x_axis"` | float | The outer semi-*x*-axis of the ellipsoid. | - | optional | 1.0 |
| `"outer_semi_y_axis"` | float | The outer semi-*y*-axis of the ellipsoid. | - | optional | `"outer_semi_x_axis"` |
| `"outer_semi_z_axis"` | float | The outer semi-*z*-axis of the ellipsoid. | - | optional | `"outer_semi_y_axis"` |
| `"inner_semi_x_axis"` | float | The inner semi-*x*-axis of the ellipsoid. | - | optional | 0.0 |
| `"inner_semi_y_axis"` | float | The inner semi-*y*-axis of the ellipsoid. | - | optional | `"inner_semi_x_axis"` |
| `"inner_semi_z_axis"` | float | The inner semi-*z*-axis of the ellipsoid. | - | optional | `"inner_semi_y_axis"` |

## Half-Ellipsoid
The half-ellipsoid component is visualized as

![](https://github.com/benjaminmoulton/MMoIpy/blob/main/docs/half_ellipsoid.png) 

and can be specified exactly as the ellipsoid component. The only difference is rather than specifying the type as `"type" : "ellipsoid"`, you must specify the type as `"type" : "half_ellipsoid"`. The half-ellipsoid is the part of the ellipsoid that lies in the +*x*-region. The orientation can be specified to rotate it to a desired orientation.

## Cuboid
A cuboid component is visualized as

![](https://github.com/benjaminmoulton/MMoIpy/blob/main/docs/cuboid.png) 

and has an input format
```json
        "component_name" : {
            ...general properties...,
            "type" : "cuboid",
            "x_length" : ...,
            "x_hollow_length" : ...,
            "y_length" : ...,
            "y_hollow_length" : ...,
            "z_length" : ...,
            "z_hollow_length" : ...
        }
```
with the following unique properties:
| key | type | description | allowable values | required | default value |
| ---- | ---- | ---- | ---- | ---- | ---- |
| `"x_length"` | float | The length of the cuboid in the *x*-direction. | - | optional | 1.0 |
| `"x_hollow_length"` | float | The inner length of the cuboid in the *x*-direction. | - | optional | 0.0 |
| `"y_length"` | float | The length of the cuboid in the *y*-direction. | - | optional | 1.0 |
| `"y_hollow_length"` | float | The inner length of the cuboid in the *y*-direction. | - | optional | 0.0 |
| `"z_length"` | float | The length of the cuboid in the *z*-direction. | - | optional | 1.0 |
| `"z_hollow_length"` | float | The inner length of the cuboid in the *z*-direction. | - | optional | 0.0 |

## Additional Information

### Units
As you have probably noticed, there are no units specified in MMoIpy. Thus, it is up to the user to ensure consistency in all dimensional units given the code. For example, use all one length unit, one mass unit, and one time unit. If a rotor is specified with lengths in meters, rotation rate in radians per second, and a mass in kilograms, then the reported mass will be in kilograms, the center of mass in meters, the moments of inertia in kilograms-meters^2, and the angular momentum in kilograms-meters^2/seconds.

### Mass/Density of Entire System
A single mass or density can be assigned to the entire system. This is done as
```json
{
    "mass" : 10.0,
    "components" : {
    ...
    }
}
```
or
```json
{
    "density" : 0.5,
    "components" : {
    ...
    }
}
```
If both `"mass"` and `"density"` are given, as noted above, . Note, we do not generally recommend this application of mass or density as it overrides any mass or density properties given for individual components.
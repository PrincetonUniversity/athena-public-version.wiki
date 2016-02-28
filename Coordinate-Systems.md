### Select a Coordinate System
Currently the following coordinate systems are available:
* Cartesian (default; x, y, z)
* Cylindrical coordinates (r, phi, z)
* Spherical polar coordinates (r, theta, phi)

To select a coordinate system, configure the code with the --coord [coord] option.

    > python ./configure.py --prob sphtorus --coord spherical_polar 

The names of coordinate systems are corresponding to the file names in src/coordinates, and are listed in the help message (use the -h option).

### Mesh Spacing
By default, the cell size is simply set evenly; $ \Delta x = L / N_x $.
```math
 \left( \sum_{k=1}^n a_k b_k \right)^{!!2} \leq
 \left( \sum_{k=1}^n a_k^2 \right) \left( \sum_{k=1}^n b_k^2 \right)
```



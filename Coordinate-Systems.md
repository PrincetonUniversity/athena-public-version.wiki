### Select a Coordinate System
Currently the following coordinate systems are available:
* Cartesian (default; x, y, z)
* Cylindrical coordinates (r, phi, z)
* Spherical polar coordinates (r, theta, phi)

To select a coordinate system, configure the code with the --coord [coord] option.

    > python ./configure.py --prob sphtorus --coord spherical_polar 

The names of coordinate systems are corresponding to the file names in src/coordinates, and are listed in the help message (use the -h option).

### Mesh Spacing
By default, the cell size is simply set evenly; dx = L / Nx. It is sometimes convenient to use logarithmic spacing, i.e. the cell size increases (or decreases) by a constant factor r. This is especially useful in spherical polar coodinates so that it can maintain the cell aspect ratio. To enable this, set x1rat, x2rat or x3rat in the \<mesh\> block in the input file.

    <mesh>
    ...
    x1rat = 1.01

While Athena++ uses formulae consistent with non-uniform mesh spacing, too large mesh ratio should not be used; it is restricted between 0.9 and 1.1. 

Note that this ratio should be adjusted when resolution is changed. For example, when the number of cells in the direction is doubled, the ratio should be adjusted to square root of the original one to maintain consistency. 

### User-Defined Mesh Generator
More generally, any kind of mesh spacing can be used through the user-defined mesh generator feature. Similar to the user-defined boundary conditions, define the MeshGenerator function first:

    Real MyMeshSpacingX2(Real x, RegionSize rs);

And then enroll it in Mesh::InitUserMeshProperties:

    EnrollUserMeshGenerator(x2dir, MyMeshSpacingX2);

The MeshGenerator function must be a monotonic, 1:1 map function from [0:1] to [rs.x?min:rs.x?max], which returns a coordinate location between rs.x?min:rs.x?max for given x = i/Nx (the logical location of the cell).

For example, let us consider a mesh generator which produces high resolution near the mid-plane in the theta (x2) direction in spherical polar coordinates.

    Real CompressedX2(Real x, RegionSize rs)
    {
      Real t=2.0*x-1.0;
      Real w=0.25*(t*(t*t+1.0))+0.5;
      return w*rs.x2max+(1.0-w)*rs.x2min;
    }

This function gives mesh spacing proportional to (3 x psi^2 + 1) where psi is the angle from the mid-plane, and the mesh spacing near the pole is about 4 times larger than that near the mid-plane. Note that the code will give you warning if the resulting mesh contains steep change in the mesh size.

For details, see the Programmer Guide.


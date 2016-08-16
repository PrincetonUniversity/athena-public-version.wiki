## Configuring the Code with other coordinate systems
In order to activate cylindrical or spherical-polar coordinates, first the code must be configured with "--coord" option. To see available coordinate systems, use configure.py -h.  For example, to run the blast wave test in spherical polar coordinates: 

    > python configure.py --prob blast --coord spherical_polar

The blast wave test (blast.cpp) can be run in either Cartesian, cylindrical or spherical polar coordinates. For your own problem generator, you have to write the initial condition and input file accordingly. 

In cylindrical coordinates, x1 is R, x2 is phi (azimuthal angle), and x3 is z. In spherical polar coordinates, x1 is r, x2 is theta (polar angle), and x3 is phi (azimuthal angle). The volume-weighted center of a cell is given in the x?v arrays in the Coordinates class (you can access to them like pcoord->x1v(i) from the ProblemGenerator function). The position of the left cell surface is stored in the x?f arrays. When you need the arithmetic center of a cell rather than volume-weighted one (usually not), you can calculate it like x1c=pcoord->x1f(i)+pcoord->x1f(i+1). For details, see src/blast.cpp for example.

After building the code, run it using a sample input file inputs/hydro/athinput.sphblast (athinput.cylblast is for cylindrical coordinates):

    > ~/athena/bin/athena -i athinput.sphblast

This problem is a part of the Athena++ test suite. It produces a spherical blast wave offset from the coordinate center and measures deformation. If the code is correct, the deformation should remain small enough.

## Analysis
Again we demonstrate how to visualize the data using VisIt. As in the previous examples, open the VTK files and select the Pseudocolor plot. Since VisIt interprets the data as Cartesian by default, we need to convert the coordinates. This can be done using the Transform operator.

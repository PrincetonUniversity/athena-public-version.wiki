This is a step-by-step introduction to run the 1D Sod Shock Tube test problem with Athena++. For simplicity, the GNU C++ compiler (default) is used. 

0\. Move into the Athena++ code root directory

    > cd athena
    > pwd
    /home/(yourname)/athena

1\. Configure the code
```
> python configure.py --prob shock_tube
Your Athena++ distribution has now been configured with the following options:
  Problem generator:       shock_tube
  Coordinate system:       cartesian
  Equation of state:       adiabatic
  Riemann solver:          hlle
  Reconstruction method:   plm
  Hydro integrator:        vl2
  Magnetic fields:         OFF
  Special relativity:      OFF
  General relativity:      OFF
  Frame transformations:   OFF
  Viscosity:               OFF
  Compiler and flags:      g++  -O3
  Debug flags:             OFF
  Linker flags:
  MPI parallelism:         OFF
  OpenMP parallelism:      OFF
  HDF5 Output:             OFF
  Internal hydro outvars:  0
```

2\. Clean up any old files from the last compilation

    > make clean

3\. Build the code. The executable file will be created in bin/.

    > make

4\. Create a working directory somewhere and move there

    > cd ~
    > mkdir work
    > cd work

5\. Copy the sample input file to the working directory.

    > cp ~/athena/inputs/hydro/athinput.sod .

6\. Run the code using the input file

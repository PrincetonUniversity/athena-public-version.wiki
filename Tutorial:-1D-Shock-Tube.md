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
```
> ~/athena/bin/athena -i athinput.sod
RootGrid = 1 x 1 x 1
MeshBlock 0, rank = 0, lx1 = 0, lx2 = 0, lx3 = 0, level = 0
is=2 ie=257 x1min=-0.5 x1max=0.5
js=0 je=0 x2min=-0.5 x2max=0.5
ks=0 ke=0 x3min=-0.5 x3max=0.5

Setup complete, entering main loop...

cycle=0 time=0.00000000000000e+00 dt=1.32055352301331e-03
cycle=1 time=1.32055352301331e-03 dt=8.96163836433927e-04
...
cycle=350 time=2.50000000000000e-01 dt=7.11985791492906e-04

Terminating on time limit
time=2.50000000000000e-01 cycle=350
tlim=2.50000000000000e-01 nlim=-1

cpu time used  = 5.00000007450581e-02
zone-cycles/cpu_second = 1.79200000000000e+06
```

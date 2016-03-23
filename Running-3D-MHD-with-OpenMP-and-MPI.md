### Parallel Simulations with Athena++
OK, now let us move onto more practical simulations. In order to run larger simulations, parallelization is required. Athena++ is parallelized in two ways: shared-memory parallelization using OpenMP and distributed-memory parallelization using MPI. Hybrid parallelization mixing both is also possible. In this chapter, you will learn how to run parallel simulations. We do not cover how to set up environment for parallel simulations, so please consult your system administrator about it.

### OpenMP Parallelization
OpenMP is directive-based parallization, and it can parallelize within a computing node. It is supported by many compilers without installing special software. Let us take 3D MHD Rayleigh-Taylor instability as an example.

1\. Configure and compile the code with the -omp switch
```
> cd ~/athena
> python configure.py --prob rt -b --flux hlld -omp
Your Athena++ distribution has now been configured with the following options:
  Problem generator:       rt
  Coordinate system:       cartesian
  Equation of state:       adiabatic
  Riemann solver:          hlld
  Reconstruction method:   plm
  Hydro integrator:        vl2
  Magnetic fields:         ON
  Special relativity:      OFF
  General relativity:      OFF
  Frame transformations:   OFF
  Viscosity:               OFF
  Compiler and flags:      g++  -O3 -fopenmp
  Debug flags:             OFF
  Linker flags:
  MPI parallelism:         OFF
  OpenMP parallelism:      ON
  HDF5 Output:             OFF
  Internal hydro outvars:  0
```

2\. Move to a working directory and copy the sample input file
```
> cd ~/work
> cp ~/athena/inputs/mhd/athinput.rt3d .
```

3\. Edit the input file and set the number of OpenMP threads per process
```
<mesh>
...
num_threads = 4
```
It depends on systems and the size of the problem what is the best number of threads for OpenMP parallelization, but generally speaking it is not scalable very well; 2 or 4 threads should be good. Note that the problem size in this input file is relatively small.


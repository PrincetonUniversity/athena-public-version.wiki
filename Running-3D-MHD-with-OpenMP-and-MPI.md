### Parallel Simulations with Athena++
OK, now let us move onto more practical simulations. In order to run larger simulations, parallelization is required. Athena++ is parallelized in two ways: shared-memory parallelization using OpenMP and distributed-memory parallelization using MPI. Hybrid parallelization mixing both is also possible. In this chapter, you will learn how to run parallel simulations. We do not cover how to set up environment for parallel simulations, so please consult your system administrator about it.

### OpenMP Parallelization
OpenMP is directive-based parallization, and it can parallelize within a computing node. It is supported by many compilers without installing special software. Let us take 3D MHD blast wave as an example.

1\. Configure and compile the code with the -omp switch
```
> cd ~/athena
> python configure.py --prob blast -b --flux hlld -omp
Your Athena++ distribution has now been configured with the following options:
  Problem generator:       blast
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
> cp ~/athena/inputs/mhd/athinput.blast .
```

3\. Edit the input file and set the number of OpenMP threads per process
```
<mesh>
...
num_threads = 4         # Number of OpenMP threads per process
```
In this example, 4 threads will be launched. It depends on systems and the size of the problem what is the best number of threads for OpenMP parallelization. Note that the problem size in this input file is relatively small.

4\. Run the simulation as usual

    > ~/athena/bin/athena -i athinput.blast

5\. Compare the performance by changing the number of threads

At the end of the simulation, the code shows the time and performance achieved in the run.
```
cpu time used  = 2.86014892578125e+02
zone-cycles/cpu_second = 2.97875406250000e+05

omp wtime used = 7.46549757500034e+01
zone-cycles/omp_wsecond = 1.14120725000000e+06
```
The omp wtime is the actual wall-clock time spent, and the cpu time is the total CPU time. So the ratio between these numbers is the speed-up achieved by the OpenMP parallelization. You need to compare these numbers and adjust it to obtain the best result. Again, it depends on systems how many threads per process (MPI rank) should be used. We will come back to this issue later.

### MPI Parallelization

### Hybrid Simulations

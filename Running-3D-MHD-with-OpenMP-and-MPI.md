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

5\. Visualize the result

In this run, the code creates one VTK file per output time step. OpenMP parallelization does not affect the output at all, so you can visualize it as in the previous examples. Visualization of 3D data is explained at the end of this page.

6\. Compare the performance by changing the number of threads

At the end of the simulation, the code shows the time and performance achieved in the run.
```
cpu time used  = 2.86014892578125e+02
zone-cycles/cpu_second = 2.97875406250000e+05

omp wtime used = 7.46549757500034e+01
zone-cycles/omp_wsecond = 1.14120725000000e+06
```
The omp wtime is the actual wall-clock time spent, and the cpu time is the total CPU time. So the ratio between these numbers is the speed-up achieved by the OpenMP parallelization. You need to compare these numbers and adjust it to obtain the best result. Again, it depends on systems how many threads per process (MPI rank) should be used. We will come back to this issue later.

### MPI Parallelization
OpenMP parallelization is shared-memory parallelization, which usually works only within one computing node. For larger simulations, distributed-memory parallelization is required. Message Passing Interface is a de facto standard for this. To use MPI, you need to have MPI installed on your system. Most of cluster systems at unviersities or supercomputers should have it, but sometimes you need to load modules. Please refer to the manual of your system. Installation of MPI is beyond this tutorial. 

There are many variants of MPI, but most of them should work. Here we assume the name of the MPI C++ compiler is mpicxx, but please replace it accordingly.

Here we also explain how to use the HDF5 output, which is convenient for parallel simulations.

1a\. Configure and compile the code with the -mpi switch
```
> cd ~/athena
> python configure.py --prob blast -b --flux hlld -mpi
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
  Compiler and flags:      mpicxx  -O3
  Debug flags:             OFF
  Linker flags:              -lhdf5
  MPI parallelism:         ON
  OpenMP parallelism:      OFF
  HDF5 Output:             ON
  Internal hydro outvars:  0
> make clean
> make
```

1b\. Configure and compile the code with MPI and HDF5 (optional but recommended)
If you have the HDF5 library  (a parallel version is often called pHDF5) installed on your system, you can use the HDF5 output. To enable this, configure the code with -hdf5 option. The code assumes that the library name is libhdf5. If not, you need to edit Makefile (see [[Compiling]]).
```
> python configure.py --prob blast -b --flux hlld -mpi -hdf5
> make clean
> make
```

2\. Edit the input file to set up domain decomposition

Let us use the 3D MHD blast wave test as in the previous section. First, comment out the num_threads parameter (this is not needed, but just for avoiding confusuion).
```
<mesh>
...
#num_threads = 4         # Number of OpenMP threads per process
```
Then, specify the size of decomposition unit, MeshBlock. The root grid size is:
```
<mesh>
nx1        = 64         # Number of zones in X1-direction
nx2        = 64         # Number of zones in X2-direction
nx3        = 64         # Number of zones in X3-direction
```
To decompose this domain into 32^3 cells, add the following output block after the \<mesh\> block (actually, anywhere is OK) in the input file.

```
<meshblock>
nx1        = 32         # Number of zones per MeshBlock in X1-direction
nx2        = 32         # Number of zones per MeshBlock in X2-direction
nx3        = 32         # Number of zones per MeshBlock in X3-direction
```
This produces 2x2x2=8 MeshBlocks. Obviously, the root grid must be evenly divisible by the MeshBlock size. Each MPI process can process one or more MeshBlocks, and the number of MeshBlocks per process is not necessarily equal although it is recommended. Therefore, in this configuration, you can use up to 8 processes. If you want to run larger simulations, you can increase the root grid size. For example, if you want to double the resolution and use 64 processes, modify the input file like:
```
<mesh>
nx1        = 128        # Number of zones in X1-direction
nx2        = 128        # Number of zones in X2-direction
nx3        = 128        # Number of zones in X3-direction

<meshblock>
nx1        = 32         # Number of zones per MeshBlock in X1-direction
nx2        = 32         # Number of zones per MeshBlock in X2-direction
nx3        = 32         # Number of zones per MeshBlock in X3-direction
```

The problem size used here is relatively small because this is a part of tutorial and we want to get results quickly. For better performance, it is recommended to use somewhat larger MeshBlocks. For typical Intel processors (like 2.5GHz Haswell Xeon), about 64^3 cells per core (either process or thread) is recommended, but this depends on problems and computers (and your tolerance). It is users' responsibility to use the code and computers efficiently!

(optional) If you configured the code with the HDF5 option, change the output format to HDF5.
```
<output1>
file_type  = hdf5       # HDF5 data dump
variable   = prim       # variables to be output
dt         = 0.1        # time increment between outputs
```

3\. Run the simulation with MPI

It depends on systems how to launch a MPI program, so please consult the manual of your system. On clusters and supercomputers typically job scheduling software such as PBS and Slurm is used. You need a job script to submit a job. Please note that we do not have sufficient man-power to support any machine-specific problem. To start a MPI program, usually "mpiexec" command is used. Depending on systems, it can be "mpirun", "aprun", etc.. In order to launch a parallel simulation using 8 cores, use

    > mpiexec -n 8 ~/athena/bin/athena -i athinput.blast > log 

The standard output is redirected into a file named "log". 

4\. Join VTK files (for VTK output)

When VTK output is specified, one file per MeshBlock is created at every output. For your convenience, the join_vtk++ program is provided in the vis/vtk directory. This program combines VTK files into one big VTK file. You can compile this like

    > gcc -o join_vtk++ join_vtk++.cpp -lm

and use it like 

    > join_vtk++ -o Blast.00000.vtk Blast.block0.out1.00000.vtk Blast.block1.out1.00000.vtk ...

5\. Visualization

... is covered below.

### Hybrid Simulation


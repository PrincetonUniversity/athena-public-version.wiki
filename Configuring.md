### Configuration Script
The configuration script (configure.py in the code root directory) is written in Python. Python 2.7 or above is required. Older version may work fine with argparse.py, but this is not officially supported. The configuration script selects a set of source codes and generate Makefile according to the options specified. In order to see the list of the options, move to the code root directory and type:

    python configure.py -h

### Options
The following options are available (as of March, 2016). [...] means a parameter (required), and the available options are shown in the help message.
+ -h, --help : show the help message
+ --prob [problem_generator] : select a problem generator (from src/pgen)
+ --coord [coordinates] : select a coordinate system (from src/coordinates)
+ --eos [eos] : select an equation-of-state (adiabatic or isothermal)
+ --flux [riemann_solver] : select a Riemann solver
+ --order [reconstruction] : select a spatial reconstruction algorhithm (currently plm only)
+ --fint [integrator] : select hydro time-integration algorithm (currently vl2 only)
+ --cxx [compiler] : select a C++ compiler
+ -b : enable magnetic field
+ -s : enable special relativity
+ -debug : enable debug flags; override other compiler options
+ -mpi : enable MPI parallelization
+ -omp : enable OpenMP parallelization
+ -hdf5 : enable HDF5 Output 
+ --ifov IFOV : number of internal hydro output variables (see ***)

Some combinations are prohibited. For example, you cannot use the HLLD approximate Riemann solver without enabling magnetic fields (-b). In such cases, the script will give you warnings. 

```Example 1:
python configure.py --prob linear_wave --flux
```
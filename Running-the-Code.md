The executable binary file bin/athena is created after compilation. In order to start a simulation, you need to specify an input file (see also [[The Input File]]) corresponding to the problem generator specified in configuration.

    > athena -i athinput.example

By default, all the output files are created in the current working directory. The code will output simulation progress and some diagnosis messages to stdout.

For parallel simulations, see [[Using MPI and OpenMP]].

### Command Line Options
A variety of command line options have been implemented in Athena. The list of the options as well as the code configuration is given by the -h switch:

    > athena -h
    Athena++ version 1.0 - March 2016
    Usage: ./athena [options] [block/par=value ...]
    Options:
      -i <file>       specify input file [athinput]
      -r <file>       restart with this file
      -d <directory>  specify run dir [current dir]
      -n              parse input file and quit
      -c              show configuration and quit
      -m <nproc>      output mesh structure and quit
      -t hh:mm:ss     wall time limit for final output
      -h              this help
    This Athena++ executable is configured with:
      Problem generator:          shock_tube
      Coordinate system:          cartesian
      Equation of state:          adiabatic
      Riemann solver:             hlle
      Reconstruction method:      plm
      Hydro integrator:           vl2
      Compiler and flags:         g++
      Magnetic fields:            OFF
      Relativistic dynamics:      OFF
      General Relativity:         OFF
      Viscosity:                  OFF
      MPI parallelism:            OFF
      OpenMP parallelism:         OFF
      HDF5 Output:                OFF



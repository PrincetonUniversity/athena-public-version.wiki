### Mandatory requirements:
* This is a Git repository, and therefore Git is required to clone a local version.
* Athena++ is written in C++ and requires a C++ compiler such as `gcc` or `icc`.
* The code is configured with a Python script, and so requires Python 2.7 (or above).

Note: The latest Intel C++ compiler is recommended for use on Intel processors because it results in significantly better performance.  The IBM XLC and Cray CC compiler are also supported.

### Optional requirements (for use with certain features):
* An OpenMP enabled compiler (e.g. 'gcc4.2' or above) is required to use shared-memory parallelism.
* An MPI-2 (Message Passing Interface version 2) library is required to use distributed memory parallelism.
* For hybrid parallelization using both MPI and OpenMP, a thread-safe MPI library supporting "MPI_THREAD_MULTIPLE" is needed. Sometimes this feature can be enabled through an environmental variable.
* HDF5 outputs (which are essential for AMR) require an HDF library.
* FFTW library is required to use FFT for the self-gravity solver and turbulence driving. 

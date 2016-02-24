### Mandatory requirements:
* Athena++ is written in C++ and requires a C++ compiler such as `gcc` or `icc`.
* The code is configured with a Python script, and so requires Python 2.7 (or above).
* This is a `git` repository, and therefore git is required to clone a local version.

Note: The latest Intel C++ compiler is recommended for computers equipped with Intel processors because it results in a significantly better performance. We also support IBM BlueGene/Q (XLC) and Cray CC.


### Optional requirements (for use with certain features):
* An OpenMP enabled compiler (e.g. 'gcc4.2' or above) is required to use shared-memory parallelism.
* An MPI-2 (Message Passing Interface version 2) library is required to use distributed memory parallelism.
* HDF5 outputs (which are stored in `.athdf` files, and are essential for AMR) require an HDF library.
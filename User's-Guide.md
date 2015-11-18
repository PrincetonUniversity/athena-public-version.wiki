### Requirements

Mandatory requirements:
* Athena++ is written in C++ and requires a C++ compiler such as `gcc` or `icc`.
* The code is configured with a Python script, and so requires Python 2.7 (or above).
* This is a `git` repository.

Optional requirements (for use with certain features):
* An MPI (Message Passing Interface) library is required to run on multiple nodes.
* The code can use an OpenMP library for shared-memory parallelism.
* An HDF5 library is needed to output HDF5 files (`.athdf` files).

### Downloading the Code

On your machine, go to the parent directory you want for the code. Clone the repository:

    git clone https://github.com/PrincetonUniversity/athena.git

You may be asked for your GitHub account credentials if they are not stored. This will create a subdirectory named `athena/` that holds the entire repository.

### Testing that the code runs

A quick way of testing that the code works on the machine is to run the regression test suite. From inside the `athena/` directory, go to the regression directory and run the tests:

    cd tst/regression
    python run_tests.py

This may take several minutes, at the end of which a summary will be printed.

### Configuring and compiling

Athena++ is compiled from an automatically generated makefile. From the top-level directory, the code can be configured and compiled as follows:

    python configure.py <options>
    make clean
    make

This places the executable `athena` in the `bin/` directory. Available configuration options are covered in the [configuration page][1].

### Running

The code is easily run by specifying an input file:

    cd bin
    ./athena -i <path to input file>

Additional command line options are covered in the [command line page][2].

### Post-processing

  [1]: https://github.com/PrincetonUniversity/athena/wiki/Configuration-Options
  [2]: https://github.com/PrincetonUniversity/athena/wiki/Command-Line-Options
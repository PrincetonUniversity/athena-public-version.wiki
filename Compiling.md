### Makefile
The configuration script creates Makefile in the code directory, and you can build the code using standard make. Before building the code, it is strongly recommended to clean up temporary files.

    make clean

Then simply,

    make

As Athena++ is fairly big, compilation may take a while. You can speed up this process using parallel make

    make -j

### Modifying Makefile
By default, the compiler command is 'g++' 'icpc'
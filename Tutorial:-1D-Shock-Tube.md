This is a step-by-step introduction to run the 1D Shock Tube test problem with Athena++. For simplicity, the GNU C++ compiler (default) is used. 

1. Move into the Athena++ code root directory
```
    > cd athena
```
2. Configure the code

    > python configure.py --prob shock_tube
The configuration parameters will be shown on the screen.

3. Clean up any old files from the last compilation

    > make clean

4. Build the code. The executable file will be created in bin/.

    > make



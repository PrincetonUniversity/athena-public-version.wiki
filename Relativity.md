### Special Relativity (SR)

Special relativistic dynamics can be enabled with the `-s` configure option. For example, to compile the code for a relativistic MHD shock tube, we can use the following commands:

    > cd ~/athena
    > python configure.py -sb --prob gr_shock_tube --coord cartesian
    > make clean
    > make -j

Here we combine the `-s -b` flags into one to save on typing. Note that the plain "shock_tube" problem generator does not support relativity; the "gr_shock_tube" does however. We specify the default Cartesian coordinates for clarity. All coordinate systems that work for Newtonian dynamics work for SR as well. In fact, these are the only coordinates that can be used with SR. In particular, "Minkowski" coordinates are reserved for exercising the full machinery of general relativity (below) with a trivial metric.

Now we can run the code. Several SR-specific input files are included in the repository. Here we will run one of the shock tubes from Mignone, Ugliano, & Bodo 2009.

    > cd ~/work
    > ~/athena/bin/athena -i ~/athena/inputs/mhd_sr/athinput.mub_1

As with the [[Newtonian shock tube example|1D Shock Tube]], this input file will produce .tab files. We can use the [[Python data reader|Reading data into Python]] to read these files and plot the data:

    > python
    python> import sys
    python> import matplotlib.pyplot as plt
    python> sys.path.insert(0, '~/athena/vis/python')
    python> import athena_read
    python> data = athena_read.tab('MUBShock1.block0.out1.00001.tab')
    python> plt.plot(data[0,0,:,0], data[0,0,:,2], 'r-', label='E')
    python> plt.plot(data[0,0,:,0], data[0,0,:,1], 'b-', label='D')
    python> plt.legend()
    python> plt.show()
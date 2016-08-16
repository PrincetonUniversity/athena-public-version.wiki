## Static Mesh Refinement
Static Mesh Refinement means that some regions of the computational domain are covered by finer grids but they are fixed and not adaptive. This is not as flexible as AMR, but this is faster (and easier to analyze) than AMR and is often useful enough in some problems in astrophysics. So we recommend to use SMR instead of AMR if the regions of interest are known in advance. For the details of the grid structure, see [[Static Mesh Refinement]].

Let us go back to [[the blast wave test in Cartesian coordinate|Running 3D MHD with OpenMP and MPI]] again, and say we want to resolve the region near the center of the explosion (note: this is just an example and not physically motivated - you probably want to resolve the shock front, and see below for such applications with AMR). 

First, because SMR involves complicated grid structure, the HDF5 output is recommended. To configure the code with HDF5, 

    > python configure.py --prob blast --flux hlld -b -hdf5

This configuration includes magnetic fields. To enable MPI parallelization, simply add "-m" option. Note that no additional option is required for SMR and AMR. 

In the previous example, the root grid was 64^3, and the explosion happens at the center of the grid. Let us place grids near the center. First, the computational domain must be decomposed into smaller MeshBlocks, because a MeshBlock is the unit of refinement. As smaller MeshBlocks are more flexible but computationally inefficient, the size of Meshblocks must be set carefully. The following example produces MeshBlocks with 16^3 cells:

    <meshblock>
    nx1    =  16
    nx2    =  16
    nx3    =  16

Then we have to specify regions to be refined. In order to get twice higher resolution near the center, add the following block:

    <refinement1>
    x1min=-0.5
    x1max= 0.5
    x2min=-0.5
    x2max= 0.5
    x3min=-0.5
    x3max= 0.5
    level=1

You can add more blocks like refinement2, refinement3... It is OK even if the refinement regions overlap each other - the code generates the minimum set of the grid satisfying all the conditions. If you want to get even higher resolution, simply set a higher level.

Before actually running the simulation, it is highly recommended to check the grid structure. 

    > ~/athena/bin/athena -i athinput.example -m 1

This outputs the list of MeshBlocks created. This also shows load balance if you specify the number of processes you want to use with the "-m" option.

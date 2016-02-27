### Domain Decomposition: MeshBlock
For parallel simulations, the computing domain is decomposed into small units. In Athena++, this decomposition unit is called MeshBlock, and all the MeshBlock must have the same logical size (i.e., the number of cells). These MeshBlocks are stored on a tree structure, and have unique integer IDs numbered by Z-ordering.

To set up MeshBlocks, 
    <mesh>
    nx1     =    256
    ...
    nx2     =    256
    ...
    nx3     =    256
    ...
    <meshblock>
    nx1     =    64
    nx2     =    64
    nx3     =    64

The code generates only one restarting file using MPI-IO, but for other outputs, each meshblock creates one output file. So you have to combine them by yourself later if you want.
### Domain Decomposition: MeshBlock
For parallel simulations, the computing domain is decomposed into small units. In Athena++, this decomposition unit is called MeshBlock, and all the MeshBlock must have the same logical size (i.e., the number of cells). These MeshBlocks are stored on a tree structure, and have unique integer IDs numbered by Z-ordering.

The MeshBlock size is specified by \<meshblock\> parameters in an input file. The following example is decomposing 256^3 Mesh into MeshBlock with 64^3 cells.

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

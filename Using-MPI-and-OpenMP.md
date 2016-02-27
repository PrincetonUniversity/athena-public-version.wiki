# Domain Decomposition: MeshBlock
    <mesh>
    nx1     =    256
    nx2     =    256
    nx3     =    256
    <meshblock>
    nx1     =    64
    nx2     =    64
    nx3     =    64

The code generates only one restarting file using MPI-IO, but for other outputs, each meshblock creates one output file. So you have to combine them by yourself later if you want.
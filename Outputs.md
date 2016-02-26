### <output?> Block in Input File

### Output Formats
* Formatted Table (.tab)
* VTK (.vtk)
* HDF5 (.athdf)
* Restart (.rst)

#### Formatted Table

#### VTK

#### HDF5

#### Restart File


### File Names
For serial output formats (Formatted table and VTK), one file is created for each MeshBlock per every output timestep. Output filenames follow the convention 

    problem-id.block[bid].out[oid].?????.[type]

where problem-id is the Problem ID specified in the input file, bid is the global ID of MeshBlock, oid is the output ID (as \<output[oid]\> in the input file), ????? is the output step, and type is the file extention for the specified output format. 

For parallel output formats (HDF5 and Restarting), only one file is created per every output timestep, no matter how many MeshBlocks exist. This is convenient for massively parallel simulations. Output filenames follow the convention 

    problem-id.out[oid].?????.[type]


### /<output?/> Block in Input File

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

    [problem_id].block[block_id].[output_id].?????.[type]

where problem_id is the Problem ID specified in the input file, [block_id] is the global ID of MeshBlock, [output_id] is the output ID, ????? is the output step, and [type] is the file extention for the specified output format. 

For parallel output formats (HDF5 and Restarting), only one file is created per every output timestep, no matter how many MeshBlocks exist. This is convenient for massively parallel simulations. Output filenames follow the convention 

    [problem_id].[output_id].?????.[type]


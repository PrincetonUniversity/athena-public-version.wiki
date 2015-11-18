### Overview

The file [`athena/vis/python/athena_read.py`][1] contains functions for reading Athena++ output data into a Python script. This guide documents these functions and how to call them.

### Importing the module

A Python script must import a file as a module before using it. This can be a bit unintuitive for files located in arbitrary locations. In your script, use the standard `sys` module to add the `athena/vis/python` directory to Python's path, then load the desired module:
```Python
import sys
sys.path.insert(0, '<path/to/>python')
import athena_read
```

### Available functions

Currently, there are readers for tabular, VTK, and HDF5 output, all tailored for Athena++. These read a single file at a time, so if for instance you have many VTK files you can either read them one at a time or join them into a single file using the [join script][2]. At present data produced on a grid with mesh refinement is not supported. The function specifications are below.

##### `tab(filename, headings=None, dimensions=1)`

- Inputs:
  - `filename`: string containing the path to the desired Athena++ tabular output file to be read
  - `headings` (optional, default `None`): list of strings to name columns of output file, excluding first column (zone number)
  - `dimensions` (optional, default `1`): integer specifying if the file has 1D, 2D, or 3D data
- Outputs: If `headings` is `None`, a 4D numpy array containing the data from the file, excluding the first column, indexed with k, j, i, and the column number. Otherwise a dictionary whose keywords are the elements in `headings` and whose values are the corresponding 3D arrays read from the file, again in k, j, i order. Note the arrays will have all dimensions present, even for 1D or 2D data.
- Example: Suppose one wants to read the 1D primitive hydrodynamics data from `my_output.tab`. The following code snippet does this, printing the values from the third column in the file:
```Python
import sys
sys.path.insert(0, '<path/to/>python')
import athena_read
data = athena_read.tab('my_output.tab', ['x', 'rho', 'pgas', 'v1', 'v2', 'v3'])
print(data['rho'][0,0,:])
```

##### `vtk(filename)`

- Inputs:
  - `filename`: string containing the path to the desired Athena++ VTK output file to be read
- Outputs:
  1. 1D array of `nx1+1` x-interfaces.
  2. 1D array of `nx2+1` y-interfaces.
  3. 1D array of `nx3+1` z-interfaces.
  4. Dictionary of quantities defined on grid, given as either 3D arrays (for scalars; indices are ordered k, j, i) or 4D arrays (for vectors; last index indexes the component of the vector). Dictionary keys correspond to array names as stored in the VTK file.
- Example: Suppose one wants to read the conserved quantities from `my_output.vtk`. The following code snippet does this, describing the total energy and x-momentum in the cell with coordinates `i=10`, `j=20`, and `k=30`:
```Python
import sys
sys.path.insert(0, '<path/to/>python')
import athena_read
x,y,z,data = athena_read.vtk('my_output.vtk')
print('x-bounds: {0} to {1}'.format(x[10],x[11]))
print('y-bounds: {0} to {1}'.format(y[20],y[21]))
print('z-bounds: {0} to {1}'.format(z[30],z[31]))
print('total energy: {0}'.format(data['Etot'][30,20,10]))
print('x-momentum: {0}'.format(data['mom'][30,20,10,0]))
```

##### `athdf(filename, data=None, quantities=None)`

- Inputs:
  - `filename`: string containing the path to the desired Athena++ HDF5 output file to be read
  - `data` (optional, default `None`): Presently unsupported option to be used in the future with mesh refinement
  - `quantities` (optional, default `None`): List of strings naming desired quantities to be read. The interface locations `x1f`, `x2f`, and `x3f` will be read automatically and should not be given explicitly.
- Outputs:
  1. 1D array of `nx1+1` x-interfaces.
  2. 1D array of `nx2+1` y-interfaces.
  3. 1D array of `nx3+1` z-interfaces.
  4. Dictionary of quantities defined on grid, given as 3D arrays with indices ordered k, j, i. Note all data is scalar data. Dictionary keys correspond to array names as stored in the HDF5 file.
- Note: This function requires the `h5py` package to be installed.
- Example: This function works almost identically to `vtk()`, with the notable exception that Athena++'s HDF5 format stores even vector quantities as separate scalars. The analogous example becomes
```Python
import sys
sys.path.insert(0, '<path/to/>python')
import athena_read
x,y,z,data = athena_read.athdf('my_output.athdf')
print('x-bounds: {0} to {1}'.format(x[10],x[11]))
print('y-bounds: {0} to {1}'.format(y[20],y[21]))
print('z-bounds: {0} to {1}'.format(z[30],z[31]))
print('total energy: {0}'.format(data['Etot'][30,20,10]))
print('x-momentum: {0}'.format(data['mom1'][30,20,10]))
```

  [1]: https://github.com/PrincetonUniversity/athena/blob/master/vis/python/athena_read.py
  [2]: https://github.com/PrincetonUniversity/athena/blob/master/vis/vtk/join_vtk%2B%2B.c
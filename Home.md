## Welcome to the Athena++ Code Project.

Athena++ is a complete re-write of the Athena astrophysical magnetohydrodynamics (MHD) code.  Compared to Athena version4.2 (written in C), the Athena++ code has (1) much more flexible coordinate and grid options, including adaptive mesh refinement, (2) new physics including general relativity, (3) significantly improved performance and scalability, and (4) improved source code clarity and modularity through the use of advanced features of the C++ language.

The code is freely available to the community through this public github repository.  New features are always under development in private branches; these too will be made public once they are thoroughly tested.

The current public version supports the following physics
* compressible hydrodynamics and MHD in 1D, 2D, and 3D
* special relativistic hydrodynamics and MHD

In addition, this version supports the following grid and algorithm options
* Cartesian, cylindrical, or spherical polar coordinates
* static or adaptive mesh refinement in any coordinate system
* mixed parallelization with both OpenMP and MPI
* a task-based execution model for improved load balancing and scalability 

### Learn More

Documentation is provided using the wiki pages

See the Athena++ Github pages for additional supporting material (like test suites, performance metrics, etc.)


* [User's Guide](https://github.com/PrincetonUniversity/athena/wiki/User's-Guide)
* [Programmer's Guide](https://github.com/PrincetonUniversity/athena/wiki/Programmer's-Guide)
<br>
* Quick note: how to run a MPI job
Specify the size of meshblocks in the input file so that the computational domain is divided evenly among processes. The following example allows you to run a 256^3 simulations on (up to) 64 processors.
`<mesh>
nx1     =    256
nx2     =    256
nx3     =    256
<meshblock>
nx1     =    64
nx2     =    64
nx3     =    64
`
The code generates only one restarting file using MPI-IO, but for other outputs, each meshblock creates one output file. So you have to combine them by yourself later if you want.


* Useful technique for debugging: 
Add `#include <fenv.h>` and `feenableexcept(FE_DIVBYZERO | FE_INVALID | FE_OVERFLOW);` somewhere in the main.cpp, then the code signals floating point exceptions. This is very useful to find a pontential problem. You can catch the signal and investigate it with gdb if you compile the code with -g option.


### Other Links


![Milestones as of 10/17/2014](http://www.astro.princeton.edu/~tomida/milestones.jpg)


### [Notes as of 02/20/2015](http://www.astro.princeton.edu/~tomida/notes.pdf)

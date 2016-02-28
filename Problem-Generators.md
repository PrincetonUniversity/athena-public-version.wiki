When configuring the code, a problem generator must be specified using the --prob option. Problem generators stored in src/pgen contain problem-specific functions and variables. This includes:

* Initial conditions
* User-defined boundary conditions
* User-defined physical source terms
* User-defined Mesh spacing functions
* User-defined mesh refinement criteria
* User-defined analysis functions
* etc...

It will probably be necessary to read the Programmer Guide in order to understand the data structures and Mesh in Athena++ well enough to write a new problem generator. The existing files in the /src/prob directory can be used as starting templates. In this section, we briefly explain the structure of problem generators.

A problem generator contains at least four functions:
* void Mesh::InitUserMeshProperties(ParameterInput \*pin)
* void Mesh::TerminateUserMeshProperties(void)
* void MeshBlock::ProblemGenerator(ParameterInput \*pin)
* void MeshBlock::UserWorkInLoop(void)

#### InitUserMeshProperties
This function is for allocating and setting global variables shared with all the MeshBlocks, and for enrolling user-defined functions. The following functions can be enrolled here:
* Boundary conditions (see [[Boundary Conditions]])
* Mesh generator (mesh spacing) (see [[Coordinates]])
* Source Terms (see the Programmer Guid)
* Mesh refinement criteria (see [[Adaptive Mesh Refinement]])

#### TerminateUserMeshProperties
This function is called at the end of the simulation, and is used for cleaning up memories allocated in InitUserMeshProperties.

#### ProblemGenerator
This function sets the initial condition for the problem.

#### UserWorkInLoop




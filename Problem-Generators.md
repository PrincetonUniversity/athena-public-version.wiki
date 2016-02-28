Problem Generators stored in src/pgen contain problem-specific functions and variables. This includes:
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

#### InitUserMeshProperties and TerminateUserMeshProperties


#### ProblemGenerator

#### UserWorkInLoop




### athinput.***
Athena++ requires an input file containing run-time parameters. Usually this file is given the name athinput.*problem-name*, where *problem-name* is an identifier of the problem. Sample input files are provided in inputs/.

Within the input file, parameters are grouped into named blocks, with the name of each block appearing on a single line within angle brackets, for example 

    <time>
    cfl_number = 0.4       # The Courant, Friedrichs, & Lewy (CFL) Number
    nlim       = -1        # cycle limit
    tlim       = 1.0       # time limit

Block names must always appear in angle brackets on a separate line (blank lines above and below the block names are not required, but can be used for clarity). 

Below each block name is a list of parameters, with syntax 

    parameter = value [# comments]

White space after the parameter name, after the `=', and before the # character is ignored. Everything after (and including) the # character is also ignored. Only one parameter value can appear per line. Comment lines (i.e. a line beginning with #) are allowed for documentation purposes. Both block names and parameter names are case sensitive. 

### List of Input Blocks and Parameters
* \<comment\> (optional) : for documentation purposes
  * problem : problem description
  * reference : journal reference (if any)
  * configure : suggested configuration parameters
* \<job\> (mandatory)
  * problem_id (mandatory) : used in the output file names
* \<output[n]\> (optional) : output information ([n] is a number)
  * file_type (mandatory) : file type (vtk, hdf5, rst, etc. see [[Outputs]])

#### Changes from old Athena
Although the structure of the input file is almost the same, the names of the blocks and parameters are different. The input files used with Athena must be rewritten accordingly. 

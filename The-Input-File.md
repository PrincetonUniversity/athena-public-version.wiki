### athinput.***
Athena++ requires an input file containing run-time parameters. Usually this file is given the name athinput.*problem-name*, where *problem-name* is an identifier of the problem. Sample input files are provided in inputs/.

Within the input file, parameters are grouped into named blocks, with the name of each block appearing on a single line within angle brackets, for example 

    <time>
    cfl_number = 0.4       # The Courant, Friedrichs, & Lewy (CFL) Number
    nlim       = -1        # cycle limit
    tlim       = 1.0       # time limit

Block names must always appear in angle brackets on a separate line (blank lines above and below the block names are not required, but can be used for clarity). 

Below each block name is a list of parameters, with syntax 

    parameter-name = value [# comments]


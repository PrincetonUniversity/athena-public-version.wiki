### Configuration Script
The configuration script (configure.py in the code root directory) is written in Python. Python 2.7 or above is required. Older version may work fine with argparse.py, but this is not officially supported. The configuration script selects a set of source codes and generate Makefile according to the options specified. In order to see the list of the options, move to the code root directory and type:

    python configure.py -h

### Options
The following options are available (as of March, 2016). [...] means a parameter (required).
+ -h, --help : show the help message
+ --prob [problem_generator] : select a problem generator (from src/pgen)
+ --coord [coordinates] : select a coordinate system (from src/coordinates)
+ --eos [eos] : select an equation-of-state (adiabatic or isothermal)

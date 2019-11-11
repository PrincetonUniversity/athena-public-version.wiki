Currently, the chemistry module is on the developing branch "chemistry_scalar". In order to use it, checkout the branch:

`$git checkout chemistry_scalar`

Note that the chemistry module is not fully tested yet. Use it at your own risk, and report any problems to Munan Gong.

# Formulation
![](https://i.imgur.com/EFvZUI8.png)
Chemistry uses the basic functionality of the passive scalar module. The reaction rates act as a source term for the passive scalars. It can also interact with other parts of the code, e.g. heating and cooling rates in the energy equation, the equation of state, opacity in radiation transfer, etc. 

# code implementation

first order operator split (figure), no elemental conservation implemented yet.

# Running the Code

## Prerequisite: CVODE library
https://computing.llnl.gov/projects/sundials/cvode

## regression tests
CVODE PATH environment, figure of H abundance

## configuruation

## input file

## output
vtk, hdf5 (rH2), history(H2), restart is not functioning yet.

# write your own chemistry network



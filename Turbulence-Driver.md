### Turbulence Driver
TurbulenceDriver generates velocity perturbations in Fourier space with a power law using [[FFT]]. The problem generator that uses TurbulenceDriver should set `turb_flag` to be 1, 2, or 3 for decaying, impulsively driven, or continuously driven turbulence, respectively. The energy injection rate `dedt` and interval between new perturbation creations `dtdrive` (for driven turbulence only) should also be included in the input file. Other default parameters `rseed`, `nlow`, `nhigh`, and `expo` can also be set in the input file.

### Example

    > ./configure.py --prob=turb -fft
    > cd bin/
    > ./athena -i ../inputs/hydro/athinput.turb problem/turb_flag=[1,2,3]

The time evolution of kinetic energy for each test case should look like 

![turb](images/turb.png)

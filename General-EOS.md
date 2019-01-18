### General Equation of State

To be implemented by PR #197

Under construction

In addition to isothermal and adiabatic equations of state (EOS), Athena++ has the capability of utilizing more general/realistic EOS (MHD is not currently supported). Currently, two general EOS options have been implemented `general/hydrogen` and `general/eos_table`. These options are specified at configuration e.g.:

    > python configure.py --prob shock_tube --eos general/hydrogen

### General EOS framework

The file `src/eos/general/general_hydro.cpp` establishes the framework for all general EOS (i.e. all the `general\<...>` EOS options). Each new general EOS must define the following functions:
* `Real EquationOfState::SimplePres(Real rho, Real egas)` gas pressure as a function of mass density and internal energy density
* `Real EquationOfState::SimpleEgas(Real rho, Real pres)` internal energy density as a function of mass density and gas pressure
* `Real EquationOfState::SimpleAsq(Real rho, Real pres)` adiabatic sound speed squared as a function of mass density and gas pressure
* `Real EquationOfState::RiemannAsq(Real rho, Real hint)` adiabatic sound speed squared as a function of mass density and specific internal enthalpy ((egas + pres)/rho)
* `void EquationOfState::PrepEOS(ParameterInput *pin)` called in eos constructor (can be empty)
* `void EquationOfState::CleanEOS()` called in eos destructor (can be empty)

The function `SimplePres` is used to convert conservatives to primitives, and `SimpleEgas` is used to convert primitives to conservative. Problem generators intended to be used with a general EOS must utilized these EOS functions for the corresponding conversions.

### EOS Table

The `general/eos_table` option allows for the user to utilize a specified EOS table. This requires four data fields to implement the above EOS functions.

* n_var, n_rho, n_espec
* Log espec lim
* Log rho lim
* 1, eint/pres, eint/pres, eint/h
* Log(p/e(e/rho,rho))
* Log(e/p(p/rho,rho))
* Log(asq*rho/p(p/rho,rho))
* Log(asq*rho/h(h/rho,rho))

### Hydrogen EOS

This EOS assumes that there are three constituents in the plasma: neutral hydrogen, ionized hydrogen, and free electrons. This EOS also assumes that the relative density of these species are governed by local thermal equilibrium, i.e. the Saha equation describing hydrogen recombination. Note only the ground state of neutral hydrogen is taken into account for computing partition functions.

The assumed units for this EOS are as follows:
* density: 0.253384 g/cc
* pressure: 3.302272e12 erg/cc
* speed: 3.6100785e6 cm/s
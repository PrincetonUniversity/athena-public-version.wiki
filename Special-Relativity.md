### Governing equations

Athena++ supports special-relativistic fluid dynamics. In this mode the primitive variables are

* comoving rest mass density _&rho;_,
* gas pressure _p_<sub>gas</sub>, and
* 3-velocity **v** with components _v<sup>i</sup>_.

In MHD we also have a magnetic field **B** with components _B<sup>i</sup>_.

The conserved variables are

* coordinate-frame density _D_ = _&gamma;&rho;_,
* total energy density _E_ = _&gamma;_<sup>2</sup>_w_<sub>tot</sub> &#8722; _p_<sub>tot</sub> &#8722; _b<sup>t</sup>b<sup>t</sup>_, and
* momentum density **M** with components _M<sup>i</sup>_ = _&gamma;_<sup>2</sup>_w_<sub>tot</sub>_v<sup>i</sup>_ &#8722; _b<sup>t</sup>b<sup>i</sup>_.

Here we define the following useful quantities:

* Lorentz factor _&gamma;_ = (1&#8722;**v**<sup>2</sup>)<sup>-1/2</sup>,
* projected 4-field with components _b<sup>t</sup>_ = _&gamma;_ **v&#8901;B** and _b<sup>i</sup>_ = _B<sup>i</sup>_/_&gamma;_ + _b<sup>t</sup>v<sup>i</sup>_,
* magnetic pressure _p_<sub>mag</sub> = _&eta;<sub>&mu;&nu;</sub>b<sup>&mu;</sup>b<sup>&nu;</sup>_/2,
* total pressure _p_<sub>tot</sub> = _p_<sub>gas</sub> + _p_<sub>mag</sub>,
* adiabatic index _&Gamma;_,
* comoving gas enthalpy _w_<sub>gas</sub> = _&rho;_ + _&Gamma;_/(_&Gamma;_&#8722;1) &times; _p_<sub>gas</sub>,
* comoving magnetic enthalpy _w_<sub>mag</sub> = 2&#8203;_p_<sub>mag</sub>,
* comoving total enthalpy _w_<sub>tot</sub> = _w_<sub>gas</sub> + _w_<sub>mag</sub>.

The evolution equations are then

* &#8706;<sub>_t_</sub>D + &#8706;<sub>_i_</sub>(_&gamma;&rho;v<sup>i</sup>_) = 0,
* &#8706;<sub>_t_</sub>E + &#8706;<sub>_i_</sub>_M<sup>i</sup>_ = 0,
* &#8706;<sub>_t_</sub>_M<sup>j</sup>_ + &#8706;<sub>_i_</sub>(_&gamma;_<sup>2</sup>_w_<sub>tot</sub>_v<sup>i</sup>v<sup>j</sup>_ + _p_<sub>tot</sub>_&delta;<sup>ij<sup>_ &#8722; _b<sup>i</sup>b<sup>j</sup>_) = 0, and
* &#8706;<sub>_t_</sub>_B<sup>j</sup>_ + &#8706;<sub>_i_</sub>(_&gamma;v<sup>i</sup>b<sup>j<sup>_ &#8722; _&gamma;v<sup>j</sup>b<sup>i<sup>_) = 0.

The momentum equation might have source terms on the right-hand side in non-Cartesian coordinates.
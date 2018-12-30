### Input File
The boundary condition flags must be specified in the input file.
```
    <mesh>
    ix1_bc     = user          # inner-X1 boundary flag
    ox1_bc     = user          # outer-X1 boundary flag
    ix2_bc     = outflow       # inner-X2 boundary flag
    ox2_bc     = outflow       # outer-X2 boundary flag
    ix3_bc     = periodic      # inner-X3 boundary flag
    ox3_bc     = periodic      # outer-X3 boundary flag
```
The following flags are available:
* `outflow` : outflowing (zero-gradient) boundary condition
* `reflecting` : reflecting boundary condition
* `periodic` : periodic boundary condition
* `polar` : geometric boundary condition at the pole, available only for the x2-direction in 3D spherical-polar and similar coordinates (see below)
* `polar_wedge` : geometric boundary condition away from the pole, available only for the x2-direction in 2D and 3D (partial wedge only) spherical-polar and similar coordinates (see below)
* `user` : user-defined boundary condition

For cylindrical- and spherical-like coordinates one often has the azimuthal angle run from 0 to 2π with periodic boundaries. In addition, spherical-like coordinates often have the polar angle run from 0 to π with polar boundaries. See the next section for restrictions on polar boundary conditions.

### Polar Boundary Conditions
While Athena++ supports having a reflecting wall or even outflow conditions along the polar axes in spherical-like coordinates, it also supports physically connecting the domain across the axes, allowing fluid to flow from one side to the other with no artificial boundary. This is done by specifying either `polar` or `polar_wedge` as the boundary condition for the polar (`x2`) angle. The following restrictions affect these modes:
* `polar`: 
  * The domain must be 3D.
  * The polar angle `x2` must extend to exactly 0 if connecting across the inner (North) pole, and to exactly π (3.141592653589793) if connecting across the outer (South) pole.
* `polar_wedge`:
  * The domain can either be 2D or 3D. 
  * If the domain is 3D, `polar_wedge` should only be used if the polar angle `x2` does NOT extend to 0 (for `ix2_bc`) or π (for `ox2_bc`). Otherwise, use `polar` for either or both domain coordinate limits. 
* The azimuthal angle `x3` must extend from 0 to 2π (6.283185307179586), and it must have both inner and outer boundaries be periodic, if **any** polar boundary is used in a 3D domain.
* There must be an even number of cells in the azimuthal direction.
* The number of MeshBlocks in the azimuthal direction must be either 1 or an even number.
* All MeshBlocks surrounding a given pole at the same radius must be at the same level of refinement.

The last condition is not currently checked by the code. Polar boundaries work with [[Static Mesh Refinement]], but the user must make sure the refinement scheme does not violate the same-level requirement. Currently [[Adaptive Mesh Refinement]] does not protect against the grid evolving to an invalid refinement state.

### User-Defined Boundary Conditions
In order to use the user-defined boundary conditions, they must be enrolled in `Mesh::InitUserMeshData()` in the problem generator file.

First, the boundary condition function must be defined. This function has a certain prototype:
```c++
void MyBoundary_ix1(MeshBlock *pmb, Coordinates *pco, 
                    AthenaArray<Real> &prim, FaceField &b,
                    Real time, Real dt, 
                    int il, int iu, int jl, int ju, int kl, int ku, int ngh);
```
And then enroll it:
```c++
EnrollUserBoundaryFunction(INNER_X1, MyBoundary_ix1);
```
In Athena++, the boundary conditions are applied on the primitive variables and the face-centered magnetic fields. The conservative variables and cell-centered magnetic fields are automatically calculated.

Here is the list of the loop limits for the boundary cells that should be filled in each direction. For the loop limits (`is`, `ie`, etc.) and the number of the ghost cells (`ngh`), the values provided as the function parameters must be used instead of `pmb->is`, `pmb->ie`, etc. or `NGHOST`, because these values are adjusted accordingly for mesh refinement.

| Primitives | i-lower | i-upper | j-lower | j-upper | k-lower | k-upper |
| ----:|:----:|:----:|:----:|:----:|:----:|:----:|
| ix1  | is-ngh | is-1 | js   | je   | ks   | ke   |
| ox1  | ie+1 | ie+ngh | js   | je   | ks   | ke   |
| ix2  | is   | ie   | js-ngh | js-1 | ks   | ke   |
| ox2  | is   | ie   | je+1 | je+ngh | ks   | ke   |
| ix3  | is   | ie   | js   | je   | ks-ngh | ks-1 |
| ox3  | is   | ie   | js   | je   | ke+1 | ke+ngh |


| x1 B-fields | i-lower | i-upper | j-lower | j-upper | k-lower | k-upper |
| ----:|:----:|:----:|:----:|:----:|:----:|:----:|
| ix1  | is-ngh | is-1 | js   | je   | ks   | ke   |
| ox1  | ie+2 | ie+ngh+1 | js   | je   | ks   | ke   |
| ix2  | is   | ie+1 | js-ngh | js-1 | ks   | ke   |
| ox2  | is   | ie+1 | je+1 | je+ngh | ks   | ke   |
| ix3  | is   | ie+1 | js   | je   | ks-ngh | ks-1 |
| ox3  | is   | ie+1 | js   | je   | ke+1 | ke+ngh |


| x2 B-fields | i-lower | i-upper | j-lower | j-upper | k-lower | k-upper |
| ----:|:----:|:----:|:----:|:----:|:----:|:----:|
| ix1  | is-ngh | is-1 | js   | je+1 | ks   | ke   |
| ox1  | ie+1 | ie+ngh | js   | je+1 | ks   | ke   |
| ix2  | is   | ie   | js-ngh | js-1 | ks   | ke   |
| ox2  | is   | ie   | je+2 | je+ngh+1 | ks   | ke   |
| ix3  | is   | ie   | js   | je+1 | ks-ngh | ks-1 |
| ox3  | is   | ie   | js   | je+1 | ke+1 | ke+ngh |


| x3 B-fields | i-lower | i-upper | j-lower | j-upper | k-lower | k-upper |
| ----:|:----:|:----:|:----:|:----:|:----:|:----:|
| ix1  | is-ngh | is-1 | js   | je   | ks   | ke+1 |
| ox1  | ie+1 | ie+ngh | js   | je   | ks   | ke+1 |
| ix2  | is   | ie   | js-ngh | js   | ks   | ke+1 |
| ox2  | is   | ie   | je+1 | je+ngh | ks   | ke+1 |
| ix3  | is   | ie   | js   | je   | ks-ngh | ks-1 |
| ox3  | is   | ie   | js   | je   | ke+2 | ke+ngh+1 |


For details, see `src/bvals/outflow.cpp` (or `reflect.cpp`) and the Programmer Guide. Note that the `time` and `dt` parameters are intended for calculating time-dependent boundary conditions.

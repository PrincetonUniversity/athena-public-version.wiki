### Input File
The boundary condition flags must be specified in the input file. 

    <mesh>
    ix1_bc     = user          # inner-X1 boundary flag
    ox1_bc     = user          # outer-X1 boundary flag
    ix2_bc     = outflow       # inner-X2 boundary flag
    ox2_bc     = outflow       # outer-X2 boundary flag
    ix3_bc     = periodic      # inner-X3 boundary flag 
    ox3_bc     = periodic      # outer-X3 boundary flag

The following flags are available:
* outflow : outflowing (zero-gradient) boundary condition
* reflecting : reflecting bundary condition
* periodic : periodic boundary condition
* polar : geometric boundary condition at the pole, available only for the x2 direction in spherical polar coordinates and its variation
* user : user-defined boundary condition

Note that in cylindrical and spherical polar coordinates, the azimuthal direction must be periodic.

### User-Defined Boundary Conditions
In order to use the user-defined boundary conditions, the user-defined boundary conditions must be enrolled in Mesh::InitUserMeshProperties in the problem generator file.

First, the boundary condition function must be defined. This function has a certain prototype:

    void MyBoundary_ix1(MeshBlock *pmb, Coordinates *pco, AthenaArray<Real> &a, FaceField &b,
                        int is, int ie, int js, int je, int ks, int ke);

And then enroll it:

      EnrollUserBoundaryFunction(INNER_X1, MyBoundary_ix1);

For detailes, see the Programmer Guide.

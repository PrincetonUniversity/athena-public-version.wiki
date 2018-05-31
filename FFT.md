### FFT wrapper
The Athena FFT wrapper is designed to use FFTW3 for serial FFT and Plimpton's library for parallel FFT (again utilzing FFTW3 for serial FFT). 
* Only works with the uniform grid without refinement.
* Can have multiple `MeshBlocks` per processor.
* Support any domain decomposition, but best performance is anticipated for pencil decomposition.
* [[FFTW3 library]](http://www.fftw.org) is required (serial)

To use FFT, configure the code with the `-fft --fftw_path [path_to_FFTW_library]` option. E.g.,

    > ./configure.py --prob=pgen_name -fft --fftw_path=path_to_FFTW_library

### FFT Driver and Block
The Athena FFT wrapper uses Athena's `Mesh` and `MeshBlock` information. `FFTDriver` class is initialized with `Mesh`. `FFTBlock` corresponds to `MeshBlock` conceptually, but for the parallel FFT each processor can have only one `FFTBlock` with extent corresponding to the entire `MeshBlocks` in the processor. The wrapper automatically populates data of `MeshBlocks` in the same processor to/from `FFTBlock` using `LoadSource()/RetrieveResult()` member functions.
    
### Example Calling Sequence (MeshBlock/processor=1)
```c++
    FFTDriver *pfftd;
    pfftd = new FFTDriver(pMesh, pin);
    // initialize FFTBlocks. With true, it will set the `norm_factor_=1/gcnt_` that to be multiplied for the backward FFT. 
    // can be done separtely `pfftd->pmy_fb->SetNormFactor(norm)`
    pfftd->InitializeFFTBlock(true); 
    // automatic creation of forward/backward FFT plans
    pfftd->QuickCreatePlan();

    FFTBlock *pfft = pfftd->pmy_fb;
    
    LogicalLocation &loc = pblock->loc;
    RegionSize &block_size = pblock->block_size;
    
    // src array will be loaded to pfft->in_
    // 1 for real, 2 for complex (real, imaginary) src array
    pfft->LoadSource(src,1,NGHOST,loc,block_size);
    pfft->ExecuteForward();
    // specific kernel to be applied with option
    // default is simply swapping in_ and out_ arrays for preparing backward FFT that recovers source
    pfft->ApplyKernel(0);
    pfft->ExecuteBackward();
    // retrieve results in pfft->out_ to dst array
    // 1 retrieve only the real part, 2 for both real and imaginary parts
    pfft->RetrieveResult(dst,2,NGHOST,loc,block_size);
```
* see also `mesh/mesh.cpp` for `FFTDriver` constructor calls

### Use Cases
* [[Self-Gravity with FFT]] `gravity/fftgravity.cpp`
* [[Turbulence Driver]] `fft/turblence.cpp`
* The simplest example problem generator `pgen/fft.cpp`

    > ./configure.py --prob=fft -fft
    > make all -j
    > cd bin/
    > ./athena -i ../inputs/hydro/athinput.fft 



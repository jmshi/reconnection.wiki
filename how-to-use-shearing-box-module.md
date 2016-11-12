### Configuration
The Shearing box module can be switched on with -sh option:

    > python configure.py -sh

### Input File
The default shearing box setup requires the x1 (radial) direction to be shearing periodic, i.e. f(x,y,z) = f(x+L<sub>x</sub>,y-q\Omega L<sub>x</sub>, z), where f(x,y,z) is a given variable, L<sub>x</sub> is the x1 (radial) extent of the computational domain, q is the shearing rate, and \Omega is the local orbital frequency. It also asks x2(azimuthal) direction to be exact periodic. In order to achieve that, one has to change the <mesh> block as follows:


    <mesh>
    ix1_bc     = shear_periodic   # inner-X1 boundary flag
    ox1_bc     = shear_periodic   # outer-X1 boundary flag
    ix2_bc     = periodic         # inner-X2 boundary flag
    ox2_bc     = periodic         # outer-X2 boundary flag

The x3(vertical) boundaries may vary as the user's need. The other necessary shearing box parameters have to be specified are qshear, the shearing rate (1.5 for Keplerian rotation), and local orbital frequency Omega0, e.g.,

    <problem>
    Omega0     = 1.0             # orbital frequency
    qshear     = 1.5             # shearing rate
    shboxcoord = 1               # 1: default x-y shear; 2: 2D x-z case 

By default, shboxcoord is set to 1, i.e. shear in the x1-x2 (or horizontal x-y) plane; for 2D simulations in the vertical x-z plane, set shboxcoord = 2, please switch ix1_bc/ox1_bc to user defined boundary types (see pgen/hb3.cpp for examples).

##### Example 1:
The linear-wave propagation test on a single core without magnetic fields using the HLLC approximate Riemann solver:

    > python configure.py --prob linear_wave --flux hllc 

##### Example 2:
The Orszag-Tang test (a typical 2D MHD test problem) in parallel using MPI on IBM BlueGene/Q, for debugging:

    > python configure.py --prob orszag-tang -b --flux hlld --cxx bgxl -mpi -d

##### Example 3:
An MHD torus problem (similar to Stone & Pringle 2001) in spherical-polar coordinates, with hybrid parallelization and HDF5 output, using the Intel C++ Compiler.

    > python configure.py --prob sphtorus --coord spherical_polar -b --flux hlld --cxx icc -mpi -omp -hdf5

#### Recommended options
While Athena++ supports many different algorithms, some are better than others.  For hydrodynamics without magnetic fields, we recommend the HLLC (hllc) or Roe's (roe) approximate Riemann solvers, because they are more accurate. For MHD, either the HLLD or Roe's solver are recommended.  The HLLD solver is almost as accurate as Roe's, but it is somewhat faster and more robust in most situations.

#### Major changes from Athena4.2
+ \+ OpenMP parallelization
+ \+ Flexible coordinate systems
+ \+ HDF5 and Parallel IO
+ - Corner-Transport-Upwind(CTU) integrator (incompatible with relativity)
+ - Higher-order spatial reconstruction; will be implemented soon  

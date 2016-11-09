### Configuration
The Shearing box module can be switched on with -sh option:

    > python configure.py -sh

### Input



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

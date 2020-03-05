Test run on Windows Subsystem for Linux using Ubuntu 18.04, March 5, 2020.
master bc164bb

```
$ cmake -B build

-- The C compiler identification is GNU 7.4.0
-- The Fortran compiler identification is GNU 7.4.0
-- Check for working C compiler: /usr/bin/cc
-- Check for working C compiler: /usr/bin/cc - works
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Detecting C compile features
-- Detecting C compile features - done
-- Check for working Fortran compiler: /usr/bin/gfortran
-- Check for working Fortran compiler: /usr/bin/gfortran - works
-- Detecting Fortran compiler ABI info
-- Detecting Fortran compiler ABI info - done
-- Checking whether /usr/bin/gfortran supports Fortran 90
-- Checking whether /usr/bin/gfortran supports Fortran 90 - yes
-- 64-bit real precision
-- Found MPI_Fortran: /usr/lib/x86_64-linux-gnu/openmpi/lib/libmpi_usempif08.so (found version "3.1")
-- Found MPI: TRUE (found version "3.1") found components: Fortran
/miniconda3/bin/h5fc: 1: eval: x86_64-conda_cos6-linux-gnu-gfortran: not found
-- HDF5 Fortran compiler wrapper is unable to compile a minimal HDF5 program.
-- Found HDF5: /usr/lib/x86_64-linux-gnu/hdf5/serial/libhdf5_fortran.a;/usr/lib/x86_64-linux-gnu/hdf5/serial/libhdf5.a (found version "1.10.0.1") found components: Fortran HL
-- Found SZIP: /usr/lib/x86_64-linux-gnu/libsz.so
-- Found ZLIB: /usr/lib/x86_64-linux-gnu/libz.so (found version "1.2.11")
-- Looking for pthread.h
-- Looking for pthread.h - found
-- Performing Test CMAKE_HAVE_LIBC_PTHREAD
-- Performing Test CMAKE_HAVE_LIBC_PTHREAD - Failed
-- Check if compiler accepts -pthread
-- Check if compiler accepts -pthread - yes
-- Found Threads: TRUE
-- HDF5 include: /usr/include/hdf5/serial
-- HDF5 library: /usr/lib/x86_64-linux-gnu/hdf5/serial/libhdf5hl_fortran.a;/usr/lib/x86_64-linux-gnu/hdf5/serial/libhdf5_hl.a;/usr/lib/x86_64-linux-gnu/hdf5/serial/libhdf5.a;/usr/lib/x86_64-linux-gnu/hdf5/serial/libhdf5_fortran.a;/usr/lib/x86_64-linux-gnu/hdf5/serial/libhdf5.a;/usr/lib/x86_64-linux-gnu/hdf5/serial/libhdf5_fortran.a;/usr/lib/x86_64-linux-gnu/hdf5/serial/libhdf5.a;/usr/lib/x86_64-linux-gnu/hdf5/serial/libhdf5_fortran.a;/usr/lib/x86_64-linux-gnu/hdf5/serial/libhdf5.a;SZIP::SZIP;ZLIB::ZLIB;Threads::Threads;dl;m
-- Performing Test HDF5OK
-- Performing Test HDF5OK - Success
-- Found Python3: /miniconda3/bin/python3.7 (found version "3.7.6") found components: Interpreter
-- PyGemini: /mnt/c/users/micha/code/gemini/gemini/__init__.py
-- Found GNU Octave /usr/bin/octave-cli
-- Found PkgConfig: /usr/bin/pkg-config (found version "0.29.1")
-- Checking for module 'lapack-netlib'
--   Found lapack-netlib, version 3.7.1
-- Checking for module 'blas-netlib'
--   Found blas-netlib, version 3.7.1
-- Found LAPACK: /usr/lib/x86_64-linux-gnu/lapack/liblapack.so;/usr/lib/x86_64-linux-gnu/blas/libblas.so  found components: Netlib
-- Performing Test LAPACK_Compiles_OK
-- Performing Test LAPACK_Compiles_OK - Success
-- Found BLACS: /usr/lib/x86_64-linux-gnu/libblacsF77init-openmpi.so;/usr/lib/x86_64-linux-gnu/libblacsCinit-openmpi.so;/usr/lib/x86_64-linux-gnu/libblacs-openmpi.so  found components: OpenMPI
-- Checking for module 'scalapack-openmpi'
--   Found scalapack-openmpi, version 2.0.2
-- Found SCALAPACK: /usr/lib/x86_64-linux-gnu/libscalapack-openmpi.so  found components: OpenMPI
-- Performing Test SCALAPACK_Compiles_OK
-- Performing Test SCALAPACK_Compiles_OK - Success
-- Performing Test SCALAPACK_Runs_OK
-- Performing Test SCALAPACK_Runs_OK - Success
-- Found MUMPS: /.local/mumps-5.2.1/lib/libdmumps.a;/.local/mumps-5.2.1/lib/libmumps_common.a;/.local/mumps-5.2.1/lib/libpord.a  found components: d
-- Performing Test MUMPS_OK
-- Performing Test MUMPS_OK - Success
-- 64-bit MUMPS interface
-- Configuring done
-- Generating done
-- Build files have been written to: /code/gemini/build

$ cmake --build build

[194/262] Building Fortran object numerical/interpolation/CMakeFiles/test_interp3.dir/testinterp3.f90.o
../numerical/interpolation/testinterp3.f90:42:36:

 x1i=[ ((real(ix1,wp)-1)*stride/(lx1i/lx1), ix1=1,lx1i) ]
                                    1
Warning: Integer division truncated to constant ‘3’ at (1) [-Winteger-division]
../numerical/interpolation/testinterp3.f90:43:36:

 x2i=[ ((real(ix2,wp)-1)*stride/(lx2i/lx2), ix2=1,lx2i) ]
                                    1
Warning: Integer division truncated to constant ‘2’ at (1) [-Winteger-division]
../numerical/interpolation/testinterp3.f90:44:36:

 x3i=[ ((real(ix3,wp)-1)*stride/(lx3i/lx3), ix3=1,lx3i) ]
                                    1
Warning: Integer division truncated to constant ‘2’ at (1) [-Winteger-division]
[262/262] Linking Fortran executable gemini.bin

$ cd build
$ ctest

Test project /code/gemini/build
      Start 17: unit:mpi_basic
 1/36 Test #17: unit:mpi_basic ...................   Passed    0.24 sec
      Start 18: unit:scalapack_d
 2/36 Test #18: unit:scalapack_d .................   Passed    0.24 sec
      Start 19: unit:mumps_basic
 3/36 Test #19: unit:mumps_basic .................   Passed    0.32 sec
      Start  1: gemini:2d_fang
 4/36 Test  #1: gemini:2d_fang ...................   Passed   10.39 sec
      Start  2: gemini:compare:2d_fang:python
 5/36 Test  #2: gemini:compare:2d_fang:python ....   Passed    0.57 sec
      Start  3: gemini:compare:2d_fang:octave
 6/36 Test  #3: gemini:compare:2d_fang:octave ....   Passed    2.04 sec
      Start  4: gemini:compare:2d_fang:matlab
 7/36 Test  #4: gemini:compare:2d_fang:matlab ....***Not Run (Disabled)   0.00 sec
      Start  5: gemini:2d_glow
 8/36 Test  #5: gemini:2d_glow ...................   Passed   17.22 sec
      Start  6: gemini:compare:2d_glow:python
 9/36 Test  #6: gemini:compare:2d_glow:python ....   Passed    0.58 sec
      Start  7: gemini:compare:2d_glow:octave
10/36 Test  #7: gemini:compare:2d_glow:octave ....   Passed    1.30 sec
      Start  8: gemini:compare:2d_glow:matlab
11/36 Test  #8: gemini:compare:2d_glow:matlab ....***Not Run (Disabled)   0.00 sec
      Start  9: gemini:3d_fang
12/36 Test  #9: gemini:3d_fang ...................   Passed   41.26 sec
      Start 10: gemini:compare:3d_fang:python
13/36 Test #10: gemini:compare:3d_fang:python ....   Passed    0.61 sec
      Start 11: gemini:compare:3d_fang:octave
14/36 Test #11: gemini:compare:3d_fang:octave ....   Passed    1.47 sec
      Start 12: gemini:compare:3d_fang:matlab
15/36 Test #12: gemini:compare:3d_fang:matlab ....***Not Run (Disabled)   0.00 sec
      Start 13: gemini:3d_glow
16/36 Test #13: gemini:3d_glow ...................   Passed  110.03 sec
      Start 14: gemini:compare:3d_glow:python
17/36 Test #14: gemini:compare:3d_glow:python ....   Passed    0.85 sec
      Start 15: gemini:compare:3d_glow:octave
18/36 Test #15: gemini:compare:3d_glow:octave ....   Passed    2.11 sec
      Start 16: gemini:compare:3d_glow:matlab
19/36 Test #16: gemini:compare:3d_glow:matlab ....***Not Run (Disabled)   0.00 sec
      Start 20: unit:FangIonize
20/36 Test #20: unit:FangIonize ..................   Passed    0.30 sec
      Start 21: unit:interp1
21/36 Test #21: unit:interp1 .....................   Passed    0.03 sec
      Start 22: unit:interp2
22/36 Test #22: unit:interp2 .....................   Passed    0.07 sec
      Start 23: unit:interp3
23/36 Test #23: unit:interp3 .....................   Passed    1.86 sec
      Start 24: unit:interp2:python
24/36 Test #24: unit:interp2:python ..............   Passed    0.37 sec
      Start 25: unit:interp3:python
25/36 Test #25: unit:interp3:python ..............   Passed    0.55 sec
      Start 26: unit:interp2:octave
26/36 Test #26: unit:interp2:octave ..............   Passed    0.26 sec
      Start 27: unit:interp3:octave
27/36 Test #27: unit:interp3:octave ..............   Passed    0.40 sec
      Start 28: unit:diffusion1
28/36 Test #28: unit:diffusion1 ..................   Passed    0.06 sec
      Start 29: unit:diffusion1:octave
29/36 Test #29: unit:diffusion1:octave ...........   Passed    0.38 sec
      Start 30: unit:diffusion1:python
30/36 Test #30: unit:diffusion1:python ...........   Passed    0.46 sec
      Start 31: unit:potential2
31/36 Test #31: unit:potential2 ..................   Passed    3.99 sec
      Start 32: unit:potential2_octave
32/36 Test #32: unit:potential2_octave ...........   Passed    0.19 sec
      Start 33: unit:potential2_python
33/36 Test #33: unit:potential2_python ...........   Passed    0.31 sec
      Start 34: unit:DateFormats
34/36 Test #34: unit:DateFormats .................   Passed    0.01 sec
      Start 35: unit:DateRollover
35/36 Test #35: unit:DateRollover ................   Passed    0.01 sec
      Start 36: unit:SolarZenithAngle
36/36 Test #36: unit:SolarZenithAngle ............   Passed    0.01 sec

100% tests passed, 0 tests failed out of 32

Total Test time (real) = 198.79 sec

The following tests did not run:
          4 - gemini:compare:2d_fang:matlab (Disabled)
          8 - gemini:compare:2d_glow:matlab (Disabled)
         12 - gemini:compare:3d_fang:matlab (Disabled)
         16 - gemini:compare:3d_glow:matlab (Disabled)
```

---

With GCC 7.4.0 on Ubuntu 18.04 I get test results for master branch 3ee96a1412e2a1175

```
1/31 h5fortran / Test HDF5 OO                OK       0.62 s
 2/31 h5fortran / Shapes                      OK       1.17 s
 3/31 GEMINI:unit / Formats                   OK       0.12 s
 4/31 GEMINI:unit / Rollover                  OK       0.14 s
 5/31 GEMINI:unit / SZA                       OK       0.13 s
 6/31 GEMINI:unit / diffusion1D               OK       0.46 s
 7/31 GEMINI:unit / Interp1d                  OK       0.29 s
 8/31 GEMINI:unit / Interp2d                  OK       0.36 s
 9/31 GEMINI:unit / Interp2d_octave           OK       1.03 s
10/31 GEMINI:unit / Interp2d_python           OK       0.83 s
11/31 GEMINI:unit / Interp3d_python           OK       5.46 s
12/31 GEMINI:unit / potential2d               OK      10.25 s
13/31 GEMINI:unit / MPI_OK                    OK       1.04 s
14/31 GEMINI:unit / MUMPS                     OK       0.91 s
15/31 GEMINI:unit / Fang                      OK       0.77 s
16/31 GEMINI:2d_fang / Gemini2d_fang          OK      40.08 s
17/31 GEMINI:2d_fang / Compare2d_fang         OK       2.15 s
18/31 GEMINI:2d_fang / CompareOctave2d_fang   OK       3.19 s
19/31 GEMINI:2d_glow / Gemini2d_glow          OK      65.43 s
20/31 GEMINI:2d_glow / Compare2d_glow         OK       2.04 s
21/31 GEMINI:2d_glow / CompareOctave2d_glow   OK       3.02 s
22/31 GEMINI:3d_fang / Gemini3d_fang          OK      63.17 s
23/31 GEMINI:3d_fang / Compare3d_fang         OK       0.85 s
24/31 GEMINI:3d_fang / CompareOctave3d_fang   OK       1.26 s
25/31 GEMINI:3d_glow / Gemini3d_glow          OK      123.98 s
26/31 GEMINI:3d_glow / Compare3d_glow         OK       1.01 s
27/31 GEMINI:3d_glow / CompareOctave3d_glow   OK       1.42 s
28/31 GEMINI:unit / Diffusion1D_octave        OK       0.56 s
29/31 GEMINI:unit / Diffusion1D_python        OK       0.41 s
30/31 GEMINI:unit / potential2d_octave        OK       0.76 s
31/31 GEMINI:unit / potential2d_python        OK       0.36 s

Ok:                   31
Expected Fail:         0
Fail:                  0
Unexpected Pass:       0
Skipped:               0
Timeout:               0
```

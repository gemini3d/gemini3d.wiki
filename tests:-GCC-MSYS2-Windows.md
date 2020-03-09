MS-MPI 10.0, GCC 9.2.0
These results were with `-march=native` but now Gemini defaults to `-mtune=native` to be better CPU arch-agnostic.
The runtime was approximately the same with either flag.

```
> cmake -B buildf
-- Building for: Ninja
-- The C compiler identification is GNU 9.2.0
-- The Fortran compiler identification is GNU 9.2.0
-- Check for working C compiler: C:/msys64/mingw64/bin/gcc.exe
-- Check for working C compiler: C:/msys64/mingw64/bin/gcc.exe -- works
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Detecting C compile features
-- Detecting C compile features - done
-- Check for working Fortran compiler: C:/msys64/mingw64/bin/gfortran.exe
-- Check for working Fortran compiler: C:/msys64/mingw64/bin/gfortran.exe  -- works
-- Detecting Fortran compiler ABI info
-- Detecting Fortran compiler ABI info - done
-- Checking whether C:/msys64/mingw64/bin/gfortran.exe supports Fortran 90
-- Checking whether C:/msys64/mingw64/bin/gfortran.exe supports Fortran 90 -- yes
-- Found MPI_Fortran: C:/msys64/mingw64/lib/libmsmpi.a (found version "2.0")
-- Found MPI: TRUE (found version "2.0") found components: Fortran
-- Found HDF5: hdf5::hdf5_fortran-static (found version "1.10.5") found components: Fortran HL
-- Found SZIP: C:/msys64/mingw64/lib/libszip.dll.a
-- Found ZLIB: C:/msys64/mingw64/lib/libz.dll.a (found version "1.2.11")
-- Looking for pthread.h
-- Looking for pthread.h - found
-- Performing Test CMAKE_HAVE_LIBC_PTHREAD
-- Performing Test CMAKE_HAVE_LIBC_PTHREAD - Success
-- Found Threads: TRUE
-- HDF5 include: C:/msys64/mingw64/include;C:/msys64/mingw64/include/static
-- HDF5 library: hdf5::hdf5_hl_fortran-static;hdf5::hdf5_fortran-static;hdf5::hdf5_fortran-static;SZIP::SZIP;ZLIB::ZLIB;Threads::Threads
-- Performing Test HDF5OK
-- Performing Test HDF5OK - Success
-- Found PkgConfig: C:/msys64/mingw64/bin/pkg-config.exe (found version "0.29.2")
-- Checking for module 'lapack-netlib'
--   No package 'lapack-netlib' found
-- Checking for module 'lapack'
--   Found lapack, version 3.8.0
-- Checking for module 'blas-netlib'
--   No package 'blas-netlib' found
-- Checking for module 'blas'
--   Found blas, version 3.8.0
-- Found LAPACK: C:/msys64/mingw64/lib/liblapack.dll.a;C:/msys64/mingw64/lib/libblas.dll.a  found components: Netlib
-- Performing Test LAPACK_Compiles_OK
-- Performing Test LAPACK_Compiles_OK - Success
-- Could NOT find BLACS (missing: BLACS_LIBRARY OpenMPI)
-- Checking for module 'scalapack-openmpi'
--   No package 'scalapack-openmpi' found
-- Could NOT find SCALAPACK (missing: SCALAPACK_LIBRARY)
-- AUTOBUILD: SCALAPACK
-- Found MPI_C: C:/msys64/mingw64/lib/libmsmpi.a (found version "2.0")
-- Found MPI: TRUE (found version "2.0") found components: C Fortran
-- Checking for module 'lapack-netlib'
--   No package 'lapack-netlib' found
-- Checking for module 'lapack'
--   Found lapack, version 3.8.0
-- Checking for module 'blas-netlib'
--   No package 'blas-netlib' found
-- Checking for module 'blas'
--   Found blas, version 3.8.0
-- Could NOT find MUMPS (missing: MUMPS_LIBRARY MUMPS_INCLUDE_DIR d)
-- Checking for module 'lapack-netlib'
--   No package 'lapack-netlib' found
-- Checking for module 'lapack'
--   Found lapack, version 3.8.0
-- Checking for module 'blas-netlib'
--   No package 'blas-netlib' found
-- Checking for module 'blas'
--   Found blas, version 3.8.0
-- Found MPI: TRUE (found version "2.0") found components: Fortran C
-- AUTOBUILD: MUMPS
-- Found Python3: C:/Miniconda3/python.exe (found version "3.7.6") found components: Interpreter
-- PyGemini: code\gemini\gemini3d\__init__.py
-- Found GNU Octave C:/Octave/Octave-5.2.0/mingw64/bin/octave-cli.exe
-- 64-bit MUMPS interface
-- Configuring done
-- Generating done
```

```
1/33 Test  #1: gemini:2d_fang ...................   Passed    5.71 sec
      Start  2: gemini:compare:2d_fang:python
 2/33 Test  #2: gemini:compare:2d_fang:python ....   Passed    0.53 sec
      Start  3: gemini:compare:2d_fang:octave
 3/33 Test  #3: gemini:compare:2d_fang:octave ....   Passed    1.29 sec
      Start  4: gemini:compare:2d_fang:matlab
 4/33 Test  #4: gemini:compare:2d_fang:matlab ....***Not Run (Disabled)   0.00 sec
      Start  5: gemini:3d_fang
 5/33 Test  #5: gemini:3d_fang ...................   Passed   28.17 sec
      Start  6: gemini:compare:3d_fang:python
 6/33 Test  #6: gemini:compare:3d_fang:python ....   Passed    0.60 sec
      Start  7: gemini:compare:3d_fang:octave
 7/33 Test  #7: gemini:compare:3d_fang:octave ....   Passed    1.63 sec
      Start  8: gemini:compare:3d_fang:matlab
 8/33 Test  #8: gemini:compare:3d_fang:matlab ....***Not Run (Disabled)   0.00 sec
      Start  9: gemini:2d_glow
 9/33 Test  #9: gemini:2d_glow ...................   Passed   12.59 sec
      Start 10: gemini:compare:2d_glow:python
10/33 Test #10: gemini:compare:2d_glow:python ....   Passed    0.55 sec
      Start 11: gemini:compare:2d_glow:octave
11/33 Test #11: gemini:compare:2d_glow:octave ....   Passed    1.36 sec
      Start 12: gemini:compare:2d_glow:matlab
12/33 Test #12: gemini:compare:2d_glow:matlab ....***Not Run (Disabled)   0.00 sec
      Start 13: gemini:3d_glow
13/33 Test #13: gemini:3d_glow ...................   Passed   76.62 sec
      Start 14: gemini:compare:3d_glow:python
14/33 Test #14: gemini:compare:3d_glow:python ....   Passed    0.59 sec
      Start 15: gemini:compare:3d_glow:octave
15/33 Test #15: gemini:compare:3d_glow:octave ....   Passed    1.63 sec
      Start 16: gemini:compare:3d_glow:matlab
16/33 Test #16: gemini:compare:3d_glow:matlab ....***Not Run (Disabled)   0.00 sec
      Start 17: unit:mpi_basic
17/33 Test #17: unit:mpi_basic ...................   Passed    0.03 sec
      Start 18: unit:scalapack_d
18/33 Test #18: unit:scalapack_d .................   Passed    0.03 sec
      Start 19: unit:mumps_basic
19/33 Test #19: unit:mumps_basic .................   Passed    0.09 sec
      Start 20: unit:FangIonize
20/33 Test #20: unit:FangIonize ..................   Passed    0.25 sec
      Start 21: unit:interp1
21/33 Test #21: unit:interp1 .....................   Passed    0.03 sec
      Start 22: unit:interp2
22/33 Test #22: unit:interp2 .....................   Passed    0.06 sec
      Start 23: unit:interp3
23/33 Test #23: unit:interp3 .....................   Passed    1.59 sec
      Start 24: unit:interp2:python
24/33 Test #24: unit:interp2:python ..............   Passed    0.28 sec
      Start 25: unit:interp3:python
25/33 Test #25: unit:interp3:python ..............   Passed    0.33 sec
      Start 26: unit:interp2:octave
26/33 Test #26: unit:interp2:octave ..............   Passed    0.29 sec
      Start 27: unit:interp3:octave
27/33 Test #27: unit:interp3:octave ..............   Passed    0.36 sec
      Start 28: unit:diffusion1
28/33 Test #28: unit:diffusion1 ..................   Passed    0.06 sec
      Start 29: unit:diffusion1:octave
29/33 Test #29: unit:diffusion1:octave ...........   Passed    0.39 sec
      Start 30: unit:diffusion1:python
30/33 Test #30: unit:diffusion1:python ...........   Passed    0.34 sec
      Start 31: unit:DateFormats
31/33 Test #31: unit:DateFormats .................   Passed    0.02 sec
      Start 32: unit:DateRollover
32/33 Test #32: unit:DateRollover ................   Passed    0.03 sec
      Start 33: unit:SolarZenithAngle
33/33 Test #33: unit:SolarZenithAngle ............   Passed    0.02 sec

100% tests passed, 0 tests failed out of 29

Total Test time (real) = 135.60 sec
```
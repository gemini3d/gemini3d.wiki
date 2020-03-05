Test run on Windows Subsystem for Linux using Ubuntu 18.04, March 5, 2020.

master bc164bb

```
$ cmake -B buildi

-- The C compiler identification is Intel 19.1.0.20191121
-- The Fortran compiler identification is Intel 19.1.0.20191121
-- Check for working C compiler: /intel/compilers_and_libraries_2020.0.166/linux/bin/intel64/icc
-- Check for working C compiler: /intel/compilers_and_libraries_2020.0.166/linux/bin/intel64/icc - works
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Detecting C compile features
-- Detecting C compile features - done
-- Check for working Fortran compiler: /intel/compilers_and_libraries_2020.0.166/linux/bin/intel64/ifort
-- Check for working Fortran compiler: /intel/compilers_and_libraries_2020.0.166/linux/bin/intel64/ifort - works
-- Detecting Fortran compiler ABI info
-- Detecting Fortran compiler ABI info - done
-- Checking whether /intel/compilers_and_libraries_2020.0.166/linux/bin/intel64/ifort supports Fortran 90
-- Checking whether /intel/compilers_and_libraries_2020.0.166/linux/bin/intel64/ifort supports Fortran 90 - yes
-- 64-bit real precision
-- Found MPI_Fortran: /intel/compilers_and_libraries_2020.0.166/linux/mpi/intel64/lib/libmpifort.so (found version "3.1")
-- Found MPI: TRUE (found version "3.1") found components: Fortran
-- HDF5: Using hdf5 compiler wrapper to determine Fortran configuration
-- Found HDF5: /lib_intel/hdf5-1.10.6/lib/libhdf5_fortran.a;/lib_intel/hdf5-1.10.6/lib/libhdf5.a;/usr/lib/x86_64-linux-gnu/libz.so;/usr/lib/x86_64-linux-gnu/libdl.so;/usr/lib/x86_64-linux-gnu/libm.so (found version "1.10.6") found components: Fortran HL
-- Found SZIP: /usr/lib/x86_64-linux-gnu/libsz.so
-- Found ZLIB: /usr/lib/x86_64-linux-gnu/libz.so (found version "1.2.11")
-- Looking for pthread.h
-- Looking for pthread.h - found
-- Performing Test CMAKE_HAVE_LIBC_PTHREAD
-- Performing Test CMAKE_HAVE_LIBC_PTHREAD - Failed
-- Check if compiler accepts -pthread
-- Check if compiler accepts -pthread - yes
-- Found Threads: TRUE
-- HDF5 include: /lib_intel/hdf5-1.10.6/include
-- HDF5 library: /lib_intel/hdf5-1.10.6/lib/libhdf5hl_fortran.a;/lib_intel/hdf5-1.10.6/lib/libhdf5_hl.a;/lib_intel/hdf5-1.10.6/lib/libhdf5_fortran.a;/lib_intel/hdf5-1.10.6/lib/libhdf5.a;/usr/lib/x86_64-linux-gnu/libz.so;/usr/lib/x86_64-linux-gnu/libdl.so;/usr/lib/x86_64-linux-gnu/libm.so;/lib_intel/hdf5-1.10.6/lib/libhdf5_fortran.a;/lib_intel/hdf5-1.10.6/lib/libhdf5.a;/usr/lib/x86_64-linux-gnu/libz.so;/usr/lib/x86_64-linux-gnu/libdl.so;/usr/lib/x86_64-linux-gnu/libm.so;SZIP::SZIP;ZLIB::ZLIB;Threads::Threads;dl;m
-- Performing Test HDF5OK
-- Performing Test HDF5OK - Success
-- Found Python3: /miniconda3/bin/python3.7 (found version "3.7.6") found components: Interpreter
-- PyGemini: /mnt/c/users/micha/code/gemini/gemini/__init__.py
-- Found GNU Octave /usr/bin/octave-cli
-- Found PkgConfig: /usr/bin/pkg-config (found version "0.29.1")
-- Checking for module 'mkl-static-lp64-seq'
--   Variable 'prefix' not defined in '/intel/compilers_and_libraries_2020.0.166/linux/mkl/bin/pkgconfig/mkl-static-lp64-seq.pc'
-- Found LAPACK: -Wl,--start-group;/intel/compilers_and_libraries_2020.0.166/linux/mkl/lib/intel64/libmkl_intel_lp64.so;/intel/compilers_and_libraries_2020.0.166/linux/mkl/lib/intel64/libmkl_sequential.so;/intel/compilers_and_libraries_2020.0.166/linux/mkl/lib/intel64/libmkl_core.so;-Wl,--end-group;-pthread;dl;m  found components: MKL
-- Performing Test LAPACK_Compiles_OK
-- Performing Test LAPACK_Compiles_OK - Success
-- Checking for module 'mkl-static-lp64-iomp'
--   Variable 'prefix' not defined in '/intel/compilers_and_libraries_2020.0.166/linux/mkl/bin/pkgconfig/mkl-static-lp64-iomp.pc'
-- Found SCALAPACK: /intel/compilers_and_libraries_2020.0.166/linux/mkl/lib/intel64/libmkl_scalapack_lp64.so;/intel/compilers_and_libraries_2020.0.166/linux/mkl/lib/intel64/libmkl_blacs_intelmpi_lp64.so  found components: MKL
-- Performing Test SCALAPACK_Compiles_OK
-- Performing Test SCALAPACK_Compiles_OK - Success
-- Performing Test SCALAPACK_Runs_OK
-- Performing Test SCALAPACK_Runs_OK - Success
-- Found MUMPS: /lib_intel/mumps-5.2.1/lib/libdmumps.a;/lib_intel/mumps-5.2.1/lib/libmumps_common.a;/lib_intel/mumps-5.2.1/lib/libpord.a  found components: d
-- Performing Test MUMPS_OK
-- Performing Test MUMPS_OK - Success
-- 64-bit MUMPS interface
-- Configuring done
-- Generating done
-- Build files have been written to: /code/gemini/buildi

$ cmake --build buildi

[237/262] Building Fortran object io/CMakeFiles/io.dir/path_exists_intel.f90.o
../io/path_exists_intel.f90(13): warning #7410: Fortran 2018 does not allow this keyword.   [DIRECTORY]
inquire(directory=path, exist=exists)
--------^
[262/262] Linking Fortran executable gemini.bin

$ cd buildi
$ ctest

Test project /code/gemini/buildi
      Start 17: unit:mpi_basic
 1/36 Test #17: unit:mpi_basic ...................   Passed    0.30 sec
      Start 18: unit:scalapack_d
 2/36 Test #18: unit:scalapack_d .................   Passed    0.31 sec
      Start 19: unit:mumps_basic
 3/36 Test #19: unit:mumps_basic .................   Passed    0.57 sec
      Start  1: gemini:2d_fang
 4/36 Test  #1: gemini:2d_fang ...................   Passed    8.56 sec
      Start  2: gemini:compare:2d_fang:python
 5/36 Test  #2: gemini:compare:2d_fang:python ....   Passed    0.59 sec
      Start  3: gemini:compare:2d_fang:octave
 6/36 Test  #3: gemini:compare:2d_fang:octave ....   Passed    1.26 sec
      Start  4: gemini:compare:2d_fang:matlab
 7/36 Test  #4: gemini:compare:2d_fang:matlab ....***Not Run (Disabled)   0.00 sec
      Start  5: gemini:2d_glow
 8/36 Test  #5: gemini:2d_glow ...................   Passed   15.53 sec
      Start  6: gemini:compare:2d_glow:python
 9/36 Test  #6: gemini:compare:2d_glow:python ....   Passed    0.61 sec
      Start  7: gemini:compare:2d_glow:octave
10/36 Test  #7: gemini:compare:2d_glow:octave ....   Passed    1.33 sec
      Start  8: gemini:compare:2d_glow:matlab
11/36 Test  #8: gemini:compare:2d_glow:matlab ....***Not Run (Disabled)   0.00 sec
      Start  9: gemini:3d_fang
12/36 Test  #9: gemini:3d_fang ...................   Passed   18.21 sec
      Start 10: gemini:compare:3d_fang:python
13/36 Test #10: gemini:compare:3d_fang:python ....   Passed    0.63 sec
      Start 11: gemini:compare:3d_fang:octave
14/36 Test #11: gemini:compare:3d_fang:octave ....   Passed    1.50 sec
      Start 12: gemini:compare:3d_fang:matlab
15/36 Test #12: gemini:compare:3d_fang:matlab ....***Not Run (Disabled)   0.00 sec
      Start 13: gemini:3d_glow
16/36 Test #13: gemini:3d_glow ...................   Passed   59.34 sec
      Start 14: gemini:compare:3d_glow:python
17/36 Test #14: gemini:compare:3d_glow:python ....   Passed    0.61 sec
      Start 15: gemini:compare:3d_glow:octave
18/36 Test #15: gemini:compare:3d_glow:octave ....   Passed    1.48 sec
      Start 16: gemini:compare:3d_glow:matlab
19/36 Test #16: gemini:compare:3d_glow:matlab ....***Not Run (Disabled)   0.00 sec
      Start 20: unit:FangIonize
20/36 Test #20: unit:FangIonize ..................   Passed    0.25 sec
      Start 21: unit:interp1
21/36 Test #21: unit:interp1 .....................   Passed    0.02 sec
      Start 22: unit:interp2
22/36 Test #22: unit:interp2 .....................***Failed    0.03 sec
      Start 23: unit:interp3
23/36 Test #23: unit:interp3 .....................***Failed    0.02 sec
      Start 24: unit:interp2:python
Failed test dependencies: unit:interp2
24/36 Test #24: unit:interp2:python ..............***Not Run   0.00 sec
      Start 25: unit:interp3:python
Failed test dependencies: unit:interp3
25/36 Test #25: unit:interp3:python ..............***Not Run   0.00 sec
      Start 26: unit:interp2:octave
Failed test dependencies: unit:interp2
26/36 Test #26: unit:interp2:octave ..............***Not Run   0.00 sec
      Start 27: unit:interp3:octave
Failed test dependencies: unit:interp3
27/36 Test #27: unit:interp3:octave ..............***Not Run   0.00 sec
      Start 28: unit:diffusion1
28/36 Test #28: unit:diffusion1 ..................   Passed    0.08 sec
      Start 29: unit:diffusion1:octave
29/36 Test #29: unit:diffusion1:octave ...........   Passed    0.27 sec
      Start 30: unit:diffusion1:python
30/36 Test #30: unit:diffusion1:python ...........   Passed    0.37 sec
      Start 31: unit:potential2
31/36 Test #31: unit:potential2 ..................   Passed    2.77 sec
      Start 32: unit:potential2_octave
32/36 Test #32: unit:potential2_octave ...........   Passed    0.18 sec
      Start 33: unit:potential2_python
33/36 Test #33: unit:potential2_python ...........   Passed    0.29 sec
      Start 34: unit:DateFormats
34/36 Test #34: unit:DateFormats .................   Passed    0.02 sec
      Start 35: unit:DateRollover
35/36 Test #35: unit:DateRollover ................   Passed    0.02 sec
      Start 36: unit:SolarZenithAngle
36/36 Test #36: unit:SolarZenithAngle ............   Passed    0.01 sec

81% tests passed, 6 tests failed out of 32

Total Test time (real) = 115.44 sec

The following tests did not run:
          4 - gemini:compare:2d_fang:matlab (Disabled)
          8 - gemini:compare:2d_glow:matlab (Disabled)
         12 - gemini:compare:3d_fang:matlab (Disabled)
         16 - gemini:compare:3d_glow:matlab (Disabled)

The following tests FAILED:
         22 - unit:interp2 (Failed)
         23 - unit:interp3 (Failed)
         24 - unit:interp2:python (Not Run)
         25 - unit:interp3:python (Not Run)
         26 - unit:interp2:octave (Not Run)
         27 - unit:interp3:octave (Not Run)
Errors while running CTest
```
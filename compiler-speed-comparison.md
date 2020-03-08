Speed comparisons by compiler.

Laptop using:

* Windows subsystem for Linux Ubuntu 18.04
* Windows 10 1903
* build in "Release" CMake mode.
* h5fortran 2.7.1
* MUMPS 5.2.1
* Scalapack 2.1

HDF5:

* Intel Windows: 1.10.6
* Windows MSYS2: 1.10.5
* Linux: 1.10.4

Time in seconds wallclock (not per node)

test | gfortran 7.4.0 WSL | Ifort 19.1.0.20191121 WSL | Ifort 19.1.0.20191121 Windows | MSYS2 gfortran 9.2.0
-----|------------------|----------------|--------------------|--------
2d_fang | 4.7 | 8.2 | 6.2 | 5.7
2d_glow: | 10.6 | 16.0  | 13.3 | 12.6
3d_fang: | 17.2 |  17.0  | 17.8 | 28.2
3d_glow: | 59.7 |  53.2  | 53.3 | 76.6

Speed comparisons by compiler.

Laptop using:

* Windows subsystem for Linux Ubuntu 18.04
* Windows 10 1903
* build in "Release" CMake mode.
* HDF5 1.10.4 (Linux) 1.10.6 (windows)
* h5fortran 2.7.1

Time in seconds wallclock (not per node)

test | gfortran 7.4.0 WSL | Ifort 19.1.0.20191121 WSL | Ifort 19.1.0.20191121 Windows
-----|------------------|----------------|--------------------

2d_fang | 4.73 | 8.2 | 6.2
2d_glow: | 10.6 | 16.0  | 13.3
3d_fang: | 17.2 |  17.0  | 17.8
3d_glow: | 59.7 |  53.2  | 53.3

The Linux comparisons would be good to repeat on a native Linux system.
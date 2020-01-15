To list all tests, from the build directory:
To ensure tests are comparable, use the same configuration

## CMake

```sh
cmake -B build -Dhdf5=true
cmake --build build -j
cd build
ctest -N
```

## Meson
```sh
meson build -Dhdf5=enabled
meson test -C build --list
```

TODO: make test names more closely match between Meson and CMake.

## 7917f2dac 2020-01-15

```   
  Test  #1: Gemini2d_fang-NP5
  Test  #2: Compare2d_fang_python
  Test  #3: Compare2d_fang_octave
  Test  #4: Gemini2d_glow-NP5
  Test  #5: Compare2d_glow_python
  Test  #6: Compare2d_glow_octave
  Test  #7: Gemini3d_fang-NP5
  Test  #8: Compare3d_fang_python
  Test  #9: Compare3d_fang_octave
  Test #10: Gemini3d_glow-NP5
  Test #11: Compare3d_glow_python
  Test #12: Compare3d_glow_octave
  Test #13: Minimal
  Test #14: ErrorCheck
  Test #15: h5fortran_module
  Test #16: deflate
  Test #17: ShapeCheck
  Test #18: MPIbasic
  Test #19: ScalapackBasic
  Test #20: MUMPSbasic
  Test #21: FangIonize
  Test #22: Interp1d
  Test #23: Interp2d
  Test #24: Interp3d
  Test #25: Interp2Python
  Test #26: Interp3Python
  Test #27: Interp2Octave
  Test #28: Interp3Octave
  Test #29: diffusion1D
  Test #30: OctaveDiffusion1D
  Test #31: PythonDiffusion1D
  Test #32: potential2d
  Test #33: Potential2d_octave
  Test #34: Potential2d_python
  Test #35: DateFormats
  Test #36: DateRollover
  Test #37: SolarZenithAngle

Total Tests: 37
```

```
GEMINI:unit / Formats
GEMINI:unit / Rollover
GEMINI:unit / SZA
GEMINI:unit / diffusion1D
GEMINI:unit / Interp1d
GEMINI:unit / Interp2d
GEMINI:unit / Interp3d
GEMINI:unit / potential2d
GEMINI:unit / mpi_basic
GEMINI:unit / scalapack_basic
GEMINI:unit / mumps_basic
GEMINI:unit / Fang
GEMINI:2d_fang / Gemini2d_fang
GEMINI:2d_fang / Compare2d_fang
GEMINI:2d_fang / CompareOctave2d_fang
GEMINI:2d_glow / Gemini2d_glow
GEMINI:2d_glow / Compare2d_glow
GEMINI:2d_glow / CompareOctave2d_glow
GEMINI:3d_fang / Gemini3d_fang
GEMINI:3d_fang / Compare3d_fang
GEMINI:3d_fang / CompareOctave3d_fang
GEMINI:3d_glow / Gemini3d_glow
GEMINI:3d_glow / Compare3d_glow
GEMINI:3d_glow / CompareOctave3d_glow
GEMINI:unit / Diffusion1D_octave
GEMINI:unit / Diffusion1D_python
GEMINI:unit / Interp2d_python
GEMINI:unit / Interp2d_octave
GEMINI:unit / Interp3d_python
GEMINI:unit / Interp3d_octave
GEMINI:unit / potential2d_octave
GEMINI:unit / potential2d_python

32 tests
```
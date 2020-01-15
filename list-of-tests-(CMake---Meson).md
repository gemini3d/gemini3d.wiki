To list all tests, from the build directory:

* CMake: `ctest -N`
* Meson: `meson test --list`

7917f2dac 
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
  Test #13: MPIbasic
  Test #14: ScalapackBasic
  Test #15: MUMPSbasic
  Test #16: FangIonize
  Test #17: Interp1d
  Test #18: diffusion1D
  Test #19: OctaveDiffusion1D
  Test #20: PythonDiffusion1D
  Test #21: DateFormats
  Test #22: DateRollover
  Test #23: SolarZenithAngle

Total Tests: 23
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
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

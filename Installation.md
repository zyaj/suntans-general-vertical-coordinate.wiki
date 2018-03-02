The SUNTANS model is able to compile with itself and run with single processor. However, it needs extra components for multi-core processing and automatic triangular grid generation.

For multi-core processing:
1. MPI: This is required for the multi-core processing. Both MPICH and OpenMP should work with this version.
2. ParMetis: This is required for the multi-core processing. It is a program to partition grid into different processors based on predefined grid 'weight'. ParMetis2.0 and 3.0 should work with this version.

For grid generation:
[triangle](https://www.cs.cmu.edu/~quake/triangle.html): It is a software can generate triangular grid.

The home directory of all these components should be provided in Makefile.in if any of them are applied. More details can be found [here](https://web.stanford.edu/group/suntans/cgi-bin/documentation/user_guide/user_guide.html).
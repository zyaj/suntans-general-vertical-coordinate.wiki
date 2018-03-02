## The setup of the source codes
The source codes of the SUNTANS model can be divided into five categories.
1. Main function: suntans.c
2. Grid processing: grid.c, gridio.c, partition.c
3. Physical Equation solving: boundaries.c, initialization.c, phys.c, physio.c, scalars.c, source.c, state.c, turbulence.c, uservertcoordinate.c, 
4. Function modules: age.c, culvert.c, diffusion.c, marsh.c, sediments.c, subgrid.c, tides.c, vertcoordinate.c, wave.c
5. Utilities: averages.c, check.c, fastplot.c, fileio.c, kriging.c, memory.c, merge.c, met.c, mympi.c, mynetcdf.c, no-mpi.c, profiles.c, report.c, sendrecv.c, subjoin.c, timer.c, triangulate.c, tvd.c, util.c
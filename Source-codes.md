The source codes of the SUNTANS model can be divided into five categories.
1. **Main function**: suntans.c (the home function)
2. **Grid processing**: grid.c (grid processing), gridio.c (IO for grid variables), partition.c (grid partition for multi-core processing)
3. **Physical Equation solving**: boundaries.c (setup boundary condition), initialization.c (setup initial condition), phys.c (the core function to solve nonhydrostatic NS equations), physio.c (IO for physical variables), scalars.c (scalar transport, advection-diffusion equation), source.c (source term for scalar transport), state.c (setup density of water), turbulence.c (turbulence model, MY2.5), uservertcoordinate.c (define any vertical coordinate)
4. **Functional modules**: age.c (calculate the age of scalar), culvert.c (culvert flow module), diffusion.c (eddy-viscosity based on Smargorinsky or lax-wendroff), marsh.c (vegetation drag parameterization), sediments.c (suspended sediment transport module), subgrid.c (subgrid bathymetry module), tides.c (IO for boundary condition for tidal boundaries), vertcoordinate.c (general vertical coordinate module), wave.c (wave energy density model)
5. **Utilities** (check the files for more details): averages.c, check.c, fastplot.c, fileio.c, kriging.c, memory.c, merge.c, met.c, mympi.c, mynetcdf.c, no-mpi.c, profiles.c, report.c, sendrecv.c, subjoin.c, timer.c, triangulate.c, tvd.c, util.c

The flow chart to read the codes in order can be summarized as:
1. suntans.c: store the home function that calls all the other functions.
2. grid.c: horizontal grid preprocessing and partitioning. The vertical coordinate setup is in the next step.
3. phys.c: The core functions to read in all physical parameters, setup vertical coordinate and solve all equations like nonhydrostatic NS equations and all other modules. Please start with the "Solve" function if you want to read the physical part of the codes.
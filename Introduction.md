The [SUNTANS](https://github.com/ofringer/suntans) model aims for nonhydrostatic ocean modeling with unstructured grid. Its details have been described by Prof. Fringer ([paper link](https://www.sciencedirect.com/science/article/pii/S1463500306000394)) of Stanford University. 

With the latest development, the basic information of this beta version can be summarized as
1. **Equation**: The model solves the nonhydrostatic Reynolds-averaged Navier Stokes Equation.
2. **Time-steping schemes**: theta method, AI2 and AM2 for implicit scheme, AB2, AX2 and AB3 for explicit schemes.
3. **Spacial schemes**: 2nd-order central-difference scheme for the calculation of gradients , and the TVD scheme for the momentum advection.
4. **New Modules**:
<br>**Hybrid grid**: Any arbitrary shape of grid cell or hybrid type of grid mesh.</br>
<br>**Vegetation drag parameteriztion**: Parameterize the drag effects on momentum conservaton due to the existence of vegetation</br>
<br>**Subgrid bathymetry and related parameterization**: Apply subgrid bathymetry method and Newton iteration to calculate free surface, resolve high-resolution bathymetry data and related parameterization for bottom drag and sediment transport.</br>
<br>**Culvert model (pressurized flow)**: Apply the iterative solver of subgrid bathymetry method and integrate the pressurized flow (culvert flow) into one simulations.</br>
<br>**Suspended sediment transport**: Simulate the transport of multi-fraction suspended sediments and the formulation of bed forms.</br>
<br>**Generalized vertical coordinate**: A hybrid/grid generalized vertical coordinate for unstructured-grid, nonhydrostatic ocean modeling (The current option is z-level, sigma, isopycnal, variational moving mesh and user-defined function).</br>
<br>**Wave model**: Wave energy density model like SWAN (not fully tested). 
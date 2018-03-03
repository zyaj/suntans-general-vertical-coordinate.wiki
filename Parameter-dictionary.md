For each test case, the parameter is set in file suntans.dat. All the default values of different parameters can be found in the default.h. 

Here only the selected important parameters are described:
* Nkmax: The maximum number of layers. For isopycnal, sigma and variational moving mesh, the number of layers are constant for all cells.
* maxFaces: The maximum number of edges for a cell
* IntDepth: The switch to setup water depth. 0 for predefined function, 1 for interpolation, 2 for assigning depth for each grid cell.
* beta: Expansivity of salt, 0 means no salinity transport
* gamma: Expansivity of temperature, 0 means no temperature transport
* im: Switch for implicit scheme. 0 as theta method, 1 as AM2 scheme, 2 as AI2 scheme
* ex: Switch for explicit scheme. 1 as AX2 scheme, 2 as AB2 scheme, 3 as AB3 scheme
* theta: the theta value for theta implicit scheme
* thetaM: the theta value for momentum advection, -1 means explicit scheme for momentum advection 
* computeSediments: 1 to turn on the suspended sediment transport, otherwise 0
* nonhydrostatic: 1 to turn on the calculation of nonhydrostatic pressure, otherwise 0
* nonlinear: Switch for momentum advection, 0 for no momentum advection, 1 for first-order upwind, 2 for central-differencing, 3 for superbee, 4 for Van Leer. If the generalized vertical coordinate is turned on, this switch only works on some scenarios. See more details in other switches below.
* wetdry: 1 to consider wetting and drying for cell and each layer, otherwise 0. If wetdry=1 and the generalized vertical coordinate is applied (vertcoord!=1), the value of 'nonlinear' will be not used. Instead, the momentum advection will be discretized in the predefined way.
* wavemodel: 1 to turn on the wave model, otherwise 0
* culvertmodel: 1 to turn on the culvert model, otherwise 0
* marshmodel: 1 to turn on the marsh drag parameterization, otherwise 0
* subgrid: 1 to turn on subgrid bathymetry, otherwise 0
* segN: number of segments of each edge to generate subgrid 
* disN: number of discrete points to calculate Ac and Volume (minimum is 3) 
* subgridmeth: 1 for regular subgrid method with edge segment, 2 for simple subgrid model with sub cell center depth, 3 for user defined function to define V, Ac and fluxh profile
* subgriddpint: Ways to setup point depth for each subpoint in each cell. 1 for regular interpolation for depth 0 for user defined function
* subgriddzfmeth: Ways to calculate flux height. 1 for upwind, 2 for central differencing
* subgriderosionpara: Switch for erosion parameterization in subgrid bathymetry. 1 to use parameterization method to calculate erosion, otherwise 0. Only works for depth-integrated model.
* subgriddragpara: Switch for drag parameterization in subgrid bathymetry. 1 to use parameterization method to calculate bottom drag, otherwise 0. Only works for depth-integrated model.
* vertcoord: 0 for user defined arbitrary vertical coordinate, 1 for z-level of the original SUNTANS, 2 for isopycnal, 3 for sigma, 4 for variational moving mesh, 5 for the new z-level coordinate
* dJdtmeth: Only works when wetdry=0. 1 for explicit scheme for the unsteadiness of layer thickness, 0 for implicit scheme.
* dzfmeth: Switch to calculate flux height for each edge, 1 for upwind, 2 for laxwendroff, 3 for superbee, 4 for Van Leer, 5 central-differencing
For each test case, the parameter is set in file suntans.dat. All the default values of different parameters can be found in the default.h. 

Here only the selected important parameters are described:
* Nkmax: The maximum number of layers. For isopycnal, sigma and variational moving mesh, the number of layers are constant for all cells.
* maxFaces: The maximum number of edges for a cell
* IntDepth: The switch to setup water depth. 0 for predefined function, 1 for interpolation, 2 for assigning depth for each grid cell.
* beta: Expansivity of salt, 0 means no salinity transport
* im: Switch for implicit scheme. 0 as theta method, 1 as AM2 scheme, 2 as AI2 scheme
* ex: Switch for explicit scheme. 1 as AX2 scheme, 2 as AB2 scheme, 3 as AB3 scheme
* 
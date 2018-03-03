The steps to quickly setup a new simulation with SUNTANS are shown:
1. **Horizontal grid preparation**
Any arbitrary-shape unstructured grid can be applied in the SUNTANS model. The only requirement is that the grid should be orthogonal, unless the accuracy of the proposed spacial discretization will decrease to the first-order accuracy.

The input grid files include three files points.dat, edges.dat and cells.dat, which should have the following format for each row:

* points.dat: 'point x','point y','type'
* edges.dat: 'index of point 1','index of point','type','index of cell 1 with this edge','index of cell 2 with this edge'
* cells.dat: 'number of edge N','cell center x','cell center y',N*'index of point to form cell',N*'index of neighboring cells'

If the edge or cell locates at boundaries, the missing cell or neighbors should be replace with -1.

2. **Water depth**
Water depth can be assigned in three ways.

* Predefined function: See the function in initialization.c
* Interpolation based on the existing file: provide the known bathymetry (named as depth.dat) file for interpolation on current grid. The format of the depth.dat should be: 'point x','point y', 'depth'
* Predefined value for the existing grid: provide the known bathymetry (named as depth.dat-voro) to directly setup water depth for each cell center. The depth.dat-voro has the same format as depth.dat, but its order should be consistent with the order in cells.dat

3. **Boundary condition**
All the boundary conditions can be setup in the boundaries.c.

* Temperature and salinity at boundary: function BoundaryScalars
* Tidal boundary (edge type 3): function BoundaryVelocities (cells with index from grid->celldist[1] to grid->celldist[2])
* Inflow boundary (edge type 2): function BoundaryVelocities (edges with index from grid->edgedist[2] togrid->edgedist[3])
* Surface wind stress: function WindStress
* Sediment concentration: function BoundarySediment

4. **initial condition**
All initial condition can be setup in the initialization.c.

* Water depth: function ReturnDepth
* Free surface height: function ReturnFreeSurface
* Salinity and temperature: function ReturnSalinity/ReturnTemperature
* Wind stress: function ReturnWindSpeed/ReturnWindDirection
* Culvert height: function ReturnCulvertTop
* Marsh drag: function ReturnMarshHeight/ReturnMarshDragCoefficient
* Subgrid bathyemtry: function ReturnSubgridPointDepth/ReturnSubgridPointeDepth/ReturnSubCellArea/ReturnFluxHeight
* Sediment transport: function ReturnSediment/ReturnSubgridErosionParameterizationEpslon

5. **Setup vertical coordinate**
All initial condition for any arbitrary vertical coordinate can be setup in the uservertcoordinate.c.
If z-level is applied, the distribution of layer thickness is setup in initialization.c with function GetDZ, no more additional setup is required in this file. For isopycnal coordinate, 

6. **Parameter setting**
7. **Directory setup and commands to run**
8. **Recommendation**
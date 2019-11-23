For the mesh generation, the [mesh] block is required.
For example, if one wants to generate the 1d Lagrange mesh, you can use:
```
[mesh]
  type=asfem
  dim=1
  xmin=0.0
  xmax=1.0
  nx=10
  meshtype=edge2
[end]
```
if one wants to save the generated mesh, then the option 'savemesh=true' is required:
```
[mesh]
  type=asfem
  dim=1
  xmin=0.0
  xmax=1.0
  nx=10
  meshtype=edge2
  savemesh=true
[end]
```
The mesh will be saved as a .vtu file, which should have the name: your_input_file_name+'_mesh.vtu'(.i is removed from your input file name). For example, if your input file is: test.i, then the mesh file name is: test_mesh.vtu. 

Additionally, AsFem will also print this message in your console:
```
**************************************************************
*** Start to read input file ...                           ***
***   start to crate mesh ...                              ***
***     save mesh to                   hex20m1_mesh.vtu    ***
***   mesh generation finished !                           ***
```

Similarly, for 2D and 3D cases, one can use:
```
[mesh]
  type=asfem
  dim=2
  xmin=0.0
  xmax=1.0
  ymin=0.0
  ymax=1.0
  nx=10
  ny=10
  meshtype=quad4
[end]
```
and
```
[mesh]
  type=asfem
  dim=3
  xmin=0.0
  xmax=1.0
  ymin=0.0
  ymax=1.0
  zmin=0.0
  zmax=1.0
  nx=10
  ny=10
  nz=10
  meshtype=hex8
[end]
```
Or, one can also use:
```
[mesh]
  type=asfem
  dim=3
  nx=10
  ny=10
  nz=10
  meshtype=hex8
[end]
```
then the unit([0,1] in 1D, [0,1]x[0,1] in 2D, [0,1]x[0,1]x[0,1] in 3D) domain will be used by default.

Currently, AsFem supports the following kinds of built-in mesh:

1D--> edge2, edge3, edge4

2D--> quad4, quad8, quad9

3D--> hex8, hex20, hex27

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

Currently, AsFem supports the following kinds of built-in mesh:

1D--> edge2, edge3, edge4

2D--> quad4, quad8, quad9

3D--> hex8, hex20, hex27

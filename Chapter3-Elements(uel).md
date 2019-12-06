The available elements in AsFem are implemented as the user-defined element (uel) way. Currently, it supports
- [X] Poisson Equation (type=poisson)
- [x] Solid Mechanics (2D and 3D) (type=mechanics)
- [x] Fick Diffusion (type=diffusion)
- [x] Wave Propagation (type=wave)
- [x] Solid Mechanics (2D and 3D) (type=mechanics)
- [x] Cahn Hilliard diffusion (type=cahnhilliard)
- [x] Mechanically Coupled Thermal Analysis (type=thermalmechanics)
- [ ] Phase Field Fracture (under developing, type=linearelasticphasefieldfracture)

The related block in your input file should look like:
```
[elmts]
  [your_sub_block_name]
    type=your_element_name
    dofs=ux uy
    mate=name_of_your_material  // this can be ignored
    domain=alldomain            // domain-id, can be ignored
  [end]
[end]
```
For example, if we want to the linear elastic analysis, one can use:
```
[elmts]
  [solids]
    type=mechanics
    dofs=ux uy
    mate=elastic
    domain=alldomain
  [end]
[end]
```
then the related material block can be defined as following:
```
[mates]
  [elastic]
    type=linearelastic
    params=1.0e5 0.25
    // params= E nu(Youngs modulus and poisson ratio)
  [end]
[end]
```
where, 'type=' should be given firstly, and the type name should be the buil-in type name or user defined one, i.e. user1, user2... 

Once the type is given, the 'dofs=' should be list, otherwise, nobody knows what you want to do. Besides, if one wants to define the material, then 'mate=mate_block_name' should be given. 

Remember, the 'mate=' is given by **the name of the material block name**, _not the material type name in [mates] block_.

In [elmts] block, the domain name and material name can be ignored, however, if one wants to use a different material or your own material model, then a [mates] block is required to define the material.
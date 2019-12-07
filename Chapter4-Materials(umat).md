It is general and also convenient to has an interface to allow users to define their own material model, i.e. the constitutive law for solid mechanics or the free energies for phase-field simulation, hereby, the [mates] block is introduced in AsFem.

The structure of the [mates] block looks like:
```
[mates]
  [mate1]
    type=mate_name1
    params=val1 val2 val3
  [end]
  [mate2]
    type=mate_name2
    params=x1 y1 z1
  [end]
[end]
```
where the user can define multiple sub-blocks ([mate1],[mate2])inside the [mates]/[end] block pair, the **sub block name should be different**, otherwise AsFem will complain about the duplication. The 'type=' indicates the material you want to use, while 'params=' allows the user to define the parameters they want to use for this material.

Currently, AsFem supports:
- [ ] Constant Poisson Material (type=constpoisson)
- [ ] Nonlinear Poisson Material (type=nlpoisson)
- [ ] Tensor Poisson Material (type=tensorpoisson)
- [ ] Constant Diffusion Material (type=constdiffusion)
- [ ] Nonlinear Diffusion Material (type=nldiffusion)
- [ ] Tensor Diffusion Material (type=tensordiffusion)
- [ ] Constant Wave Propagation Material (type=constwave)
- [ ] Linear Elastic Material (type=linearelastic)
- [ ] Saint Venant Elastic Material (type=saintvenant)
- [ ] Neo-Hookean Elastic Material (type=neohookean)
- [ ] Mooney-Rivlin Elastic Material (type=mooneyrivlin)
- [ ] Wave Propagation Material (type=constwave)
- [ ] Thermal Mechanics Coupling Material (type=thermelastic)
- [ ] Linear Elastic Phase Field Fracture Material (type=lpffracture)
- [ ] Linear Elastic Cahn-Hilliard Diffusion Material (type=elasticch)
- [ ] User Defined Material (UMAT,currently AsFem suppor 10 umat) (type=user1[,user2,user3,...,user10])

In order to reduce the difficulty of coding, AsFem introduces the tensor calculation, which is quite convenient for tensor-based constitutive law and other tensor calculation.

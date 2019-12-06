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
where the user can define multiple sub-blocks inside the [mates]/[end] block pair. The 'type=' indicates the material you want to use, while 'params=' allows the user to define the parameters they want to use for this material.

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
- [ ] Saint Venant Elastic Material (type=saintvenant)
- [ ] Saint Venant Elastic Material (type=saintvenant)
- [ ] Wave Propagation Material (type=constwave)
-- [X] TEST

- [] Solid Mechanics (2D and 3D) (type=mechanics)
- [] Cahn Hilliard diffusion (type=cahnhilliard)
- [] Mechanically Coupled Thermal Analysis (type=thermalmechanics)
- [] Phase Field Fracture (under developing, type=linearelasticphasefieldfracture)

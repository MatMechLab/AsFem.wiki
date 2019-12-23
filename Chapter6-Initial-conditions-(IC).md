For time-dependent problems, the initial condition (IC) is very important to have a good result. Similar to the boundary conditions, the initial conditions in AsFem is applied by the [ics]/[end] block, which looks like:
```
[ics]
  [myic1]
    type=const
    dof=d
    params=0.0
  [end]
[end]
```
where the sub-block inside the [ics]/[end] master pair is used to define multiple initial conditions. The basic information of a initial condition is defined as:
```
[myic1]
  type=const
  dof=d
  params=0.0
  domain=alldomain
[end]
```
where 'type=' denotes which type of initial condition you want to use. Currently, AsFem supports 'const, random, circle, rectangle, user1~user10' initial conditions.

The 'dof=dof_name' defines the dof we want to apply the IC, while 'params=' is the parameter list for this IC.

The 'domain=' denotes, which domain we want the current IC to be applied. **Once 'domain=' is ignored, all the domain will be used !!!**

For example, if we want to let c has a randomly distribution in [0.6,0.66], while mu to be the constant (0.0), we can use:
```
[ics]
  [myc]
    type=random
    dof=c
    params=0.6 0.66
  [end]
  [mymu]
    type=const
    dof=mu
    params=0.0
  [end]
[end]
```
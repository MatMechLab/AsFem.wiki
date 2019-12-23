Boundary conditions are quite important if someone has to have a numerical solution. For most of the PDEs, the boundary condition is the key point to let you have the correct solution. In this chapter, the boundary condition system of AsFem will be introduced.

Normally, there are three types of boundary conditions: 1) Dirichlet boundary conditions, where the degree of freedom (Dof) equals to some specific values at some specific boundary, namely $u_{i}=u_{0}$. 2) Neumann boundary conditions, where the gradient of the degree of freedom equals to some certain values at some specific boundary, namely $\nabla u\cdot\vec{n}=g_{0}$. 3) Robin boundary conditions, where the combination of the previous two types is introduced, namely $\nabla u\cdot\vec{n}=f(u)$, where $f(u)$ is the function of our DoF.

Thus, one can apply the different boundary conditions in AsFem as follow:
```
[bcs]
  [mybc1]
    type=dirichlet[neumann]
    dof=ux
    boundary=bottom
    value=0.0
  [end]
[end]
```
where the [bcs]/[end] pair denotes the boundary condition block, inside this master block, one can define several sub-blocks for different boundary conditions. The basic information for a sub-block looks like:
```
[mybc1]
  type=dirichlet[neumann,user1,user2,...]
  dof=ux
  boundary=bottom
  value=0.0
[end]
```
where 'type=' defines which type of boundary condition one wants to use, currently dirichlet, neumann, user1~user10 is supported. 

For user1-user10, they are designed to allow users to do any kind of boundary conditions they want, namely the user-defined boundary condition, short for ubc. Thus, if one wants to apply a robin boundary condition, then one can use one of the user1-user10 cpp file in src/BCs folder to implement your own BC.

The 'dof=' defines the name of the dof for the applied boundary condition. **The dof name should be one of the name in [dofs]/[end] block**. 

While 'boundary=' represents the name of the boundaries we want to apply, yes, the **boundaries** not the boundary. It means, if you want to set 'u=1.0' at both the left, right, bottom and top edges of a rectangle domain, then one can use 'boundary=left right bottom top'. 

The last one, 'value=' is the boundary value one wants to apply.

# Dynamic loading
So, what should I do if I want to apply a dynamic displacement loading to my cubic box? The answer is, **'t'**. Yes, just put the time-dependent expression, i.e. 0.5*t in your 'value=', AsFem will treat it as a time-dependent boundary condition. For sure, for this case, you definitely need a transient analysis, not a static one!

For example, the following lines defined a dynamic displacement loading (ux) on the top edge of a rectangle domain, but fixed other edges:
```
[bcs]
  [fixUx]
    type=dirichlet
    dof=ux
    boundary=bottom
    value=0.0
  [end]
  [fixUy]
    type=dirichlet
    dof=uy
    boundary=bottom left right top
    value=0.0
  [end]
  [loadUx]
    type=dirichlet
    dof=ux
    value=1.0*t
    boundary=top
  [end]
[end]
```
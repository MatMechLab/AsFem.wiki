In AsFem, the name of DoFs is required before the simulation can start. Once the name of DoFs is given, it is extremely easy to apply the boundary condition and also define the elements we want to use.
The [dofs] block is very simple, the complete block should look like:
```
[dofs]
name=ux uy uz
[end]
```
this block tells AsFem that, we defined 3 DoFs, their names are: ux(the first one), uy(the second one), uz(the third one). Thus each node of our mesh will have 3 DoFs. 

By the way, when the result file is written to a VTU file, the related result will be associated with the name you defined. Thus it is very convenient to do the postprocessing.
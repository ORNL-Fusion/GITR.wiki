# Workflows
## WALLDYN
GITR can be used as the impurity transport component for WALLDYN. In this case, GITR provides transfer matrices for various surfaces (or surface groupings), which WALLDYN uses to perform the flux balance in the system, including interaction zone erosion, deposition, and material mixing. 

![](https://github.com/ORNL-Fusion/GITR/blob/main/images/al1.png)

**Figure 1.** Example transfer matrix for Aluminum generated for use in WALLDYN

This section will provide instructions on how to formulate inputs, execute, and process GITR outputs to provide the inputs for WALLDYN.

_NOTE: This workflow does not make use of the GITR surface model. So files for material sputtering and reflection are not needed. Be sure to set flag USESURFACEMODEL=0 in gitrInput.cfg._

1. Create either a 2D geometry or 3D geometry input file that represents the system to be modeled. For this case, we are using a [3D cube](../blob/main/examples/gitr_inputs/geometry/cube_geom_3d.m).
2. Generate any 2D or 3D plasma profiles (and fields) to be input to the simulation. For this case, we will only use constants which are specified in the input file and will be discussed in step 4.
3. Produce inputs for atomic physics. For this example, [Mo](../blob/main/examples/gitr_inputs/atomic_data/adf11_processing_mo.m) will be used
4. Configure gitrInput.cfg. We use the [input file](../blob/main/examples/walldyn/walldyn_cube_3d/gitrInput.cfg) in the [walldyn_cube example](../blob/main/examples/walldyn/walldyn_cube_3d) which is documented there.
5. [Build]() and [execute]() GITR
6. Process output to verify simulation and build files for WALLDYN input. What is needed is documented here:


## SOLPS
### Enabling Adaptive Mesh Refinement
Like [[Static Mesh Refinement]], no configuration option is needed to enable AMR. You need to set the refinement parameters in the input file. For example,

    <mesh>
    ...
    refinement     = adaptive
    numlevels      = 4
    deref_count    = 5

This means the finer levels are created up to 4 levels (= the root level + 3 finer levels).
The deref_count parameter means that at least 5 timesteps are required to be flagged for derefinement before a MeshBlock is actually derefined. This suppresses destruction of newly-refined MeshBlocks immediately after refinement.

### The AMR Condition Function
Then a function to check whether a MeshBlock should be refined or derefined must be defined and enrolled in the [[Problem Generator|Problem Generators]]



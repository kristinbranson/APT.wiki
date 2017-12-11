CPR performs tracking by randomly initializing a set of replicate shapes and propagating each shape independently through the trained regressor cascade. Using a "cloud" of replicates effects averaging over randomized initial shapes. 

We say that the final/propagated cloud of replicates is "pruned" to a single final shape or tracking result. Several pruning methods are available.

* Median. For each landmark coordinate (x and y), the median of the replicate cloud is taken as the final coordinate value. Note that final shape produced by this procedure need not be a member of the set of propagated replicates.
* Maximum density. For each landmark, a 2D gaussian kernel is placed at that landmark's location over all replicates. Each replicate is assigned a probability/weight (for that landmark) based on the resulting density. The replicate with the largest aggregate probability is selected. 
  * This method has a single parameter, sigma, the width in R^2 of the gaussian kernel.
* Maximum density, global. This is like 'Maximum density', except the computation is done in a single high-dimensional space (R^{2xnpts}) rather than over each landmark independently.
  * This method has a single parameter, sigma, the width in R^{2*npts} of the gaussian kernel.
* Trajectory Smoothing. When consecutive frames are tracked, we expect target movements to be fairly smooth from frame to frame. This method adds a preference for smooth trajectories to the 'Maximum density' approach. Note that this method **can only be applied to consecutively-tracked frames**. Adjustable parameters:
  * Sigma, the width in R^2 of the gaussian kernel as in Maximum density.
  * Trajectory smoothing weight factor. Larger values place more weight on trajectory smoothness, while lower values place more weight on the kernel density. This parameter is a nonnegative real number and the default value is 1.0.
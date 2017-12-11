CPR performs tracking by randomizing a cloud of replicate shapes and propagating each one independently through the trained regressor cascade. Using a cloud of replicates effects averaging over randomized initial shapes. 

We say that the final/propagated cloud of replicates is "pruned" to a single final shape. Several pruning methods are available.

* Median. For each landmark coordinate (x and y), the median of the replicate cloud is taken as the final coordinate value. In general, the final shape produced by this method is not in the set of propagated replicates.
* Maximum density. For each landmark, a 2D gaussian kernel is placed at that landmark's location over all replicates. Each replicate is assigned a probability/weight (for that landmark) based on the resulting density. The replicate with the largest aggregate probability is selected. 
  * This method has a single parameter, sigma, the width in R^2 of the gaussian kernel.
* Maximum density, global. This is like Maximum density, except the computation is done in a single high-dimensional space (R^{2xnpts}) rather than over each landmark independently.
  * This method has a single parameter, sigma, the width in R^{2*npts} of the gaussian kernel.
* Trajectory Smoothing. 
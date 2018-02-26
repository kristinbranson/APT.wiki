
Neighbor Masking is a preprocessing step taken where targets close to a given target ("neighbors") are "erased" so that the given/central target can be tracked and analyzed as if it were alone. Pose-trackers may find it easier to analyze a lone target as compared to a target surrounded by many neighbors.

Use of Neighbor Masking requires that a project:
1. Contain trajectories (trx) indicating the positions of target animals
2. Supplies 

<img src="https://github.com/kristinbranson/APT/blob/develop/doc/images/maskedNeighbor.png" width="150">

In the above before/after pair of images, a nearby target is erased via Neighbor Masking.

To perform Neighbor Masking, APT performs the following steps. User-configurable parameters are available under Track>Configure Tracking Parameters, Multiple Targets>Mask Neighbors.
1. The user-specified Background Read function is called for the movie in question. This returns i) a background image and ii) a background uncertainty/deviation image. The results of this call are somewhat sensibly cached. **The Background Read Function must return the same values at all times.**
2. For the frame in question, a background subtraction is performed per the user-specified Background Type. The result is a difference image.
3. A single user-specified Foreground Threshold is applied to the difference image to generate a black/white foreground label image. 
4. Pixels in the original image are assigned to targets according to the MaskNeighbors>Method:
  a. Connected Components. Connected components in the foreground label image are assigned to targets based on the location of the trx center (trx.x, trx.y). No attempt is made to separate/segment connected components that contain two or more trx centers. This method will not work well when targets are frequently touching in frames of interest.
  b. Gaussian Mixture Model. An Expectation-Maximization algorithm is used to determine an optimal mixture of Gaussians to cover the foreground label image, using the difference image as weights. There is one Gaussian for each target/trajectory and each Gaussian is initialized using trx.a, .b, and .theta.
  c. Empirical PDF. All labeled frames containing only a single target are used to generate an empirical likelihood distribution indicating how likely a given location/pixel relative to a single isolated target is a foreground pixel for that target. When two or more targets are in proximity to each other, any given pixel is assigned to the target that maximizes this likelihood.
5. The initial segmentation may leave "orphaned" foreground components that are assigned to a target yet have no connected path back to that target's trx center. To remediate this, there is a second segmentation pass that cleans up any dangling or orphaned components and reassigns them.
  a. One can imagine a variety of approaches to this second pass. Currently a very simple heuristic is applied wherein an orphan is reassigned to an arbitrary target that borders directly on the orphan.
6. Segmentation is now complete; all foreground pixels are assigned to a target. All pixels **not** assigned to the central target or target of interest are replaced with corresponding pixels taken from the background image. In this way, all neighboring, non-target foreground pixels are masked.



**Labeling**
Label frames/targets as you normally would. All labeled targets/frames will be used for training.

**CPR Parameters**
There are two new tracking parameters related to multi-target tracking:
* Target cropping>Target crop radius. For training and tracking, image patches are cropped from the movie using a square ROI centered at the target trajectory. This parameter sets the radius (one-half the side length) of this square ROI. The center of the ROI is defined to be (trx.x,trx.y) for the target trajectory.
* Target cropping>Pad background. Scalar grayscale "background" value (in [0,1]) for padding patches/ROIs that fall outside the video frame. When a target ventures near the edge of its video, its square patch/ROI may fall outside the video frame. Pixels in the ROI that fall outside the video in this manner have their values set to this constant grayscale value.


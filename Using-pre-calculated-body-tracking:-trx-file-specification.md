APT can use body tracking data to improve part tracking performance.

_How to input body tracking data:_
1. Select 'Has body tracking' when creating a project
2. Specify the tracking file in trx format for each movie when loading into APT

_Tracking data can be used to:_
**Labeling**
To keep the currently selected target in the center of field of view for ease of labeling (View Menu> Center on target) and keep the target orientation the same in the field of view for ease of labeling (View Menu > Rotate video so target always pointed up). 

**Tracking**
Using pre-calculated body tracking allows APT to crop and/or rotate the image around the tracked animals to  improve tracking performance. Conceptually, this means a piece of the movie centered around the tracked x,y position is cropped out of the movie frame and then that cropped piece can be rotated to align to the animal's body axis. These transformations can improve tracking in a number of ways:
1) Cropping reduces the amount of the image the algorithm needs to search over, and centers the image on a single animal. This can be particularly helpful if you are tracking movies with multiple animals. 
2) Orientation alignment removes "orientation" from what the tracker needs to learn by pre-rotating the image to align with the body axis of the animal.

**Setting tracking parameters to use pre-calculated body tracking:**
In Tracking Parameters > Image Processing > Body Tracking
(You must have selected 'has Body Tracking' when creating project to see these options)
 
If you only have x,y tracking:
Unselect _Align using trajectory theta_
Set a _Radius (pixels)_ that will create a box big enough to contain your entire target animal in all poses

If you have x,y,theta tracking:
Select _Align using trajectory theta_
Set a _Radius (pixels)_ that will create a box big enough to contain your entire target animal in all poses

For CPR tracking additionally set parameters: 
In CPR > Rotational Invariance 
If you have x,y,theta in animal(s) whose orientation is constant (such as head fixation):
Set _Movie Orientation_ to fixed
If you have x,y,theta in freely moving animal(s):
Set _Movie Orientation_ to arbitrary







1. Selecting 'align using trajectory theta' 

1. Align data to orientation 'Align using trajectory theta' 
2. Crop around the x,y position 'Radius'
3. 'Mask Neighbors'

For CPR
'Movie Orientation' 'arbitrary' or 'fixed' 
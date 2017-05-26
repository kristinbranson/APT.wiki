#### Background

Labeler functionality has been added to enable labeling multi-view data, taking advantage of calibration data between views.

From a single labeled point in any given view, epipolar lines can be generated and visualized in all other views. 

From any pair of labeled points in a pair of views, best-guess estimates can be made for the projected points on all other views.

#### Setup

###### Requirements ######
* Any number of views (two or greater) is supported.
* Movies for all views must be **synchronized** and **have the same number of frames**. 
* Calibration of views must be done as a preliminary step (details are omitted here, see https://github.com/kristinbranson/APT/blob/master/user/orthocam/README_StereoCalibration.md).

###### Preferences: pref.yaml ######

**The pref.yaml is now gone, please see [Projects and Configurations v2](https://github.com/kristinbranson/APT/wiki/Projects-&-Configurations-v2).**

* Set the NumViews: parameter.
* ViewNames: is optional at the moment but will probably be useful to set.
* NumLabelPoints: This is the **TOTAL** number of labeled points per frame, **summed across all views**. For instance, if you have 3 views, and each view has 10 points, your NumLabelPoints=3*10=30. 
* LabelPointMap: See the example in pref.default.yaml. This structure identifies physical points and maps them to projected/labeled points in each view.
  * Real/physical points represent physical coordinates in 3D space. In the currently supported and typical case, there are NumLabelPoints/NumViews such points, ie if NumLabelPoints=30 and NumViews=3, then there are 10 real/physical points.
  * In particular: currently **NumViews must evenly divide NumLabelPoints**.
  * The LabelPointMap should have NumPhysicalPoints rows or entries. Each real/physical point needs a name like 'Head' or 'Tail'. The names could just be eg 'A', 'B', 'C', ... if desired.
  * Each real/physical point includes a specification of point indices, **one for each view**. In the pref.default.yaml, the 'Head' point maps or is projected to point index 1 in view 1, point index 3 in view 2, and point index 5 in view 3. The 'Tail' point maps to point index 2 in view 1, point 4 in view 2, and point 6 in view 3. Note, each point index (1 through 6) is **covered exactly once** in this map, as any projected point must correspond to exactly one real/physical point.
* LabelMode: Set LabelMode to MULTIVIEWCALIBRATED.

#### Usage

We call a matched set of NumViews movies for a given experiment a **movieset**. For example, if NumViews=3, then a movieset represents one matching set of 3 movies. All movies in a movieset must have the same number of frames.

In Multiview labeling mode, the main Labeler UI will be supplemented with figure windows for the movies from additional views.

###### Adding/navigating movies ######
* Adding movies: TODO
* Navigating movies. Currently, the MovieManager only displays the names of the first movie in each movieset (this is the movie displayed in the main UI, as opposed to the auxiliary figure windows). Navigation occurs in the usual way. When you select a new movie, all movies in the movieset will be loaded.

###### Labeling actions ######
Labeling actions are similar to those in Template mode. Points can be click-dragged with the mouse. Press a number key to select that point; then either click on the point's axis to "jump" to the point to that location, or use the arrow keys for adjustment. See the Help> menu.

To utilize the calibration info, single-click on a label point to project epipolar lines for that point in the other views. (Alternatively, hit \<spacebar\> if the point is selected.) This will set the "anchor" flag for the point and its text label will show the letter 'a'. Adjust this point as usual and the epipolar lines in other views should live-update. 

Projected points corresponding to this first, anchored point should have bolded labels in the other views. Now, single-click (or \<spacebar\> when selected) one of these **other** projected points. Now you have 'anchored' two points, enabling 3d reconstruction and reprojection onto all other views. You should see a spread of 3 points in all other views, representing reprojected point estimates. The center of the spread is the most likely estimate for where the point should appear in that view; the endpoint represent possible extremes. The size of the spread increases the farther your second anchor point lies from the epipolar line of the first.

When all points have been adjusted as desired, **you must still Accept** your labels with the Accept button or the 'a' key to save the labels you have made. 

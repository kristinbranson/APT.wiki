#### Background

Labeler functionality has been added to enable labeling multi-view data, taking advantage of calibration data between views.

From a single labeled point in any given view, epipolar lines can be generated and visualized in all other views. 

From any pair of labeled points in a pair of views, best-guess estimates can be made for the projected points on all other views.

#### Setup

###### Requirements ######
* Any number of views (nView>=2) is supported.
* Movies for all views must be **synchronized** and **have the same number of frames**. 
* Calibration of views must be done as a preliminary step (details are omitted here).

###### Preferences: pref.yaml ######
* Set the NumViews: parameter.
* ViewNames: is optional at the moment but is probably useful to set.
* NumLabelPoints: This is the *TOTAL* number of labeled points per frame, **summed across all views**. For instance, if you have 3 views, and each view has 10 points, your NumLabelPoints=3*10=30. 
* LabelPointMap: See the example in pref.default.yaml. This structure identifies physical points and maps them to projected/labeled points in each view.
  * Real/physical points represent physical coordinates in 3D space. In the currently supported and typical case, there are NumLabelPoints/nView such points, ie if NumlabelPoints=30 and nView=3, then there are 10 real/physical points.
  * Each real/physical point needs a name like 'Head' or 'Tail'. The name is not important and could be eg 'A', 'B' if desired.
  * Each real/physical point includes a specification of a point index, **one in each view**. In the pref.default.yaml, the 'Head' point corresponds to point index 1 in view 1, point index 3 in view 2, and point index 5 in view 3. The 'Tail' point corresponds to point index 2 in view 1, point 4 in view 2, and point 6 in view 3. Note, each point (1 through 6) is covered exactly once in this map, as any projected point can only correspond to one real/physical point.
* LabelMode: Set LabelMode to MULTIVIEWCALIBRATED.




#### 
#### Background

Labeler functionality has been added to enable labeling multi-view data, taking advantage of calibration data between views.

From a single labeled point in any given view, epipolar lines can be generated and visualized in all other views. 

From any pair of labeled points in a pair of views, best-guess estimates can be made for the projected points on all other views.

#### Setup

###### Requirements ######
* Any number of views (nView>=2) is supported.
* Movies for all views must be *synchronized* and *have the same number of frames*. 
* Calibration of views must be done as a preliminary step (details are omitted here).

###### Preferences: pref.yaml ######
* Set the NumViews: parameter.
* ViewNames: is optional at the moment but is probably useful to set.
* NumLabelPoints: This is the *TOTAL* number of labeled points per frame, *summed across all views*. For instance, if you have 3 views, and each view has 10 points, your NumLabelPoints=3*10=30.
* LabelPointMap: See the example in pref.default.yaml.
  *

* 



#### 
#### Background

APT enables labeling videos taken from multiple calibrated cameras. 

From a single labeled point in any given view, epipolar lines can be generated and visualized in all other views. 

From any pair of labeled points in a pair of views, best-guess estimates can be made for the projected points on all other views.

#### Requirements

* Library support is built-in for a two-camera configurations, but any number of views is supported by the framework.
* Movies for all views must be **synchronized** and **have the same number of frames**. (Update 2018: the latter requirement may be relaxed.)
* Cameras should be calibrated using either
  * Matlab Stereo Camera Calibration App (https://www.mathworks.com/help/vision/ug/stereo-camera-calibrator-app.html)
  * OrthoCam, for data taken in the weak perspective regime. See https://github.com/kristinbranson/APT/blob/master/user/orthocam/README_StereoCalibration.md.

#### Steps

To use calibrated labeling, first take calibration images and perform a camera calibration using one of the methods listed above. The final result of the calibration process should be a saved MAT-file containing calibration information for your cameras/rig.




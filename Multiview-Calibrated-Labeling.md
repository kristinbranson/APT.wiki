#### Background

APT enables labeling videos taken from multiple calibrated cameras. 

From a single labeled point in any given view, epipolar lines can be generated and visualized in all other views. 

From any pair of labeled points in a pair of views, best-guess estimates can be made for the projected points on all other views.

#### Requirements

* Library support is built-in for two-camera configurations, but any number of views is supported by the framework. We have done work for example with a 3-camera rig.
* Movies for all views must be **synchronized** and **have the same number of frames**. (Update 2018: the latter requirement may now be relaxed.)
* Cameras should be calibrated pairwise using either
  * [Matlab Stereo Camera Calibration App](https://www.mathworks.com/help/vision/ug/stereo-camera-calibrator-app.html)
  * [OrthoCam](https://github.com/kristinbranson/APT/blob/master/user/orthocam/README_StereoCalibration.md), for data taken in the weak perspective regime. 

#### Usage

To perform calibrated labeling, first take calibration images and perform camera calibration using one of the methods listed above. The final result of the calibration process should be a saved MAT-file containing calibration information for your cameras/rig.

Create a new project, entering the appropriate number of views for your rig. Add "moviesets", or nview-tuples of matched movies. 

Use the Label>Load Calibration File menu option to load your previously-generated calibration file. You may choose to have this calibration apply to all movies in the project, or just the current movie. (In the latter case, you will need to load calibration data for every movie in the project.)

You should now be able to perform multiview calibrated labeling! See for instance the "Multiview Calibrated 2" section in <APT>/README.md.

#### Notes: MATLAB Stereo Calibration 

**Sanity-check APT computations**
If you are using the MATLAB Stereo Calibration App, you can perform a sanity check of APT's computational methods as follows:

```
cs = load('calibrationSessionStereo.mat'); % mat-file saved from Calibration App
cs = cs.calibrationSession;
calrig = CalRigMLStro(cs); % Creates APT wrapper object 
calrig.checkRPerr; % checks/plots reprojection error computed in various ways
```

The reprojection errors computed via various methods should all be comparable to that achieved during the stereo calibration. 

**Change computation method for epipolar lines**
You can try altering the method for computing epipolar lines. It is possible that there will be a performance difference between these options when there is a high level of distortion in the image. (We have not observed any practical difference yet.)

```
calrig = lObj.viewCalibrationData; % lObj is your Labeler object

calrig.eplineComputeMode = 'mostaccurate'; % default option; should include distortions
... if you label now, your epipolar lines might be a little more accurate

calrig.eplineComputeMode = 'fastest'; % no distortions, fast matrix computation
... theoretically less accurate, but with faster/smoother performance
```






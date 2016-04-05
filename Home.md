#### Using the Labeler with Tracking (CPR)

* In your \<APT\>/pref.yaml, add a 'Track' section per <APT>/pref.default.yaml if necessary. To enable CPR-tracking, set Enable=1 and Type='CPRLabelTracker'.
* Create a CPR parameters file. An example is in \<RCPR\>/param.example.yaml.
  * Under 'PreProc', set histeq to specify whether you would like automatic histogram equalization. 
  * Under 'PreProc', set channelsFcn to be the name of a function for chnanels-preprocessing, or empty for no channels-preprocessing.





##### [Old Requirements Stuff](https://github.com/kristinbranson/APT/wiki/Labeler-Requirements)

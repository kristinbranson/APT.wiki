#### Using the Labeler with Tracking (CPR)

###### Setup
In your \<APT\>/pref.yaml, add a 'Track' section (see \<APT\>/pref.default.yaml) if necessary. To enable CPR-tracking, set Enable=1 and Type='CPRLabelTracker'.

Create a CPR parameters file. An example is in \<RCPR\>/param.example.yaml.
* Under 'PreProc', set histeq to specify whether you would like automatic histogram equalization. 
* Under 'PreProc', set channelsFcn to be the name of a function for chnanels-preprocessing, or empty for no channels-preprocessing.

###### Running it
Open the Labeler as usual. Since you have enabled tracking in your \<APT\>/pref.yaml, you should have a Track button and a Track menu.

Create/load a project with movies and labels as you normally would. At the moment, **all labels you create will be used in CPR training**.

Set your CPR parameters file using Track>Set parameters file.

Hit the Track button. Currently, all labels will be included in the training data; and 'predictions' will be made only for labeled frames. **Obviously this needs to be improved so allow specification of which unlabeled frames to track**

After tracking is complete, tracking will be visible in the main Labeler window. 

Tracking results may be saved/loaded using the Track> menu.









##### [Old Requirements Stuff](https://github.com/kristinbranson/APT/wiki/Labeler-Requirements)

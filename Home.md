## [Labeler Tracking Factoring](https://github.com/kristinbranson/APT/wiki/Labeler-Tracking-Interaction-and-Factoring-(CPR,-DeepTrack,-etc))


### Using the Labeler with Tracking (CPR)

##### TODO Radar
- Training Data
  - ~~Preview/Check/Montage training data~~
  - Better selection of training data eg furthestfirst -- _somewhat in_
  - partitioning/holdout sets
- Online retraining of new labels
- Tracking diagnostics
- Saving tracking results with project

##### Setup
In your \<APT\>/pref.yaml, add a 'Track' section as in pref.default.yaml. To enable CPR-tracking, set Enable=1 and Type='CPRLabelTracker'.

Create a CPR parameters file. An example is in \<CPR\>/param.example.yaml.
* Under 'PreProc', set histeq to specify whether you would like automatic histogram equalization. 
* Under 'PreProc', set channelsFcn to be the name of a function for channels-preprocessing, or empty for no channels-preprocessing. The default 'CPRLabelTracker.tdPPJan' does Jan-style preprocessing.

##### Running it
Open the Labeler as usual. Since you have enabled tracking in your pref.yaml, you should have a Track button and a Track menu.

Create/load a project with movies and labels as you normally would. At the moment, **all labels you create will be used in CPR training**.

Set your CPR parameters file using Track>Set parameters file. **Currently, the parameters file is read from disk each time Tracking is done.** There is no need to re-set the parameters file if/when it is updated.

Hit the Track button. Currently, all labels will be included in the training data; and predictions/tracking will be made only for labeled frames. **This is silly, tracking of unlabeled frames is next up.**

After tracking is complete, tracking will be visible in the main Labeler window, alongside manual labels. Plot markers etc for tracked labels can be set in the pref.yaml. 

Tracking results may be saved/loaded using the Track> menu.





### Old stuff

##### [Requirements](https://github.com/kristinbranson/APT/wiki/Labeler-Requirements)

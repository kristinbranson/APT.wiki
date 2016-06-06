##### Setup
In your \<APT\>/pref.yaml, there should be a 'Track' section as in pref.default.yaml. To enable CPR-tracking, set Enable=1. By default the Type should be 'CPRLabelTracker'.

Create a CPR parameters file. An example is in \<CPR\>/param.example.yaml.
* Under 'PreProc', set histeq to specify whether you would like automatic histogram equalization. 
* Under 'PreProc', set channelsFcn to be the name of a function for channels-preprocessing, or empty for no channels-preprocessing.

##### Running the Labeler
Open the Labeler as usual. Since you have enabled tracking in your pref.yaml, you should have Train/Track buttons and a Track menu.

Create/load a project with movies and labels as you normally would.

##### Setting CPR parameters

Set your CPR parameters file using Track>Set parameters file. If you modify your parameters, you need to re-set the parameters file for the changes to take effect.

##### Selecting Training Data




Hit the Track button. Currently, all labels will be included in the training data; and predictions/tracking will be made only for labeled frames. **This is silly, tracking of unlabeled frames is next up.**

After tracking is complete, tracking will be visible in the main Labeler window, alongside manual labels. Plot markers etc for tracked labels can be set in the pref.yaml. 

Tracking results may be saved/loaded using the Track> menu.

##### TODO 
- Tracking diagnostics
- Saving tracking results with project

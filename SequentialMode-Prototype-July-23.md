#### Description
In "Sequential" labeling mode, you are expected to click N points in order. After the points are clicked, you can adjust them by click-dragging. When you are done with one set of labels (for the current frame/target), you must "Accept" your labels to save them.

This is a prototype, there are lots of rough edges and I'm sure lots of dumb behavior.

#### Requirements
I have been working mostly on post-HG2 (new graphics) MATLAB, so I would recommend running 2014b or 2015a. I tested on Win7 and Linux but not Mac.

#### Usage
```
% in MATLAB
cd /path/to/git/APT/checkout % root of checkout contains aptroot.m
setaptpath 
lObj = Labeler(5); % The 5 means, I will be labeling 5 points. (This is a stopgap API.)

```

Go to the File> menu to open a movie or movie+trx. Click the image to label. When 5 points are clicked, you can adjust the points with click-drag. Hit accept to save/lock your labels. You can hit Clear at any time, which starts you over for the current frame/target. Switch targets or frames and do more labeling; the Targets and Frames tables are clickable for navigation. See the Help> menu for barebones hotkeys. 

When browsing labeled (accepted) frames/targets, you can go back into adjustment mode by click-dragging a point. You will need to re-accept to save your changes. When you are all done, File>Save will save your results.






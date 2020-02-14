## There are two main ways to track movies using GPUs:
## 1. 'Track' button in the GUI
This method lets you track the movies loaded into the project (using any GPU backend). The frames to be tracked are specified by the drop down menu below the 'Track' button. The 'current' tracker will be used. The 'current' is based on which Track > Tracking algorithm is selected. The predictions created by tracking in the GUI will be displayed as 'predictions', and can be exported to trk files using File > Import/Export > Export Predictions to Trk File (Current Movie) or Track > Export current tracking results > current movie or all movies. 

## 2. With the GUI open using command line. 
This method allows you to track movies that internal or external to your APT project (using any GPU backend). 
How to use:
1. Start APT `lObj = StartAPT;`, open project, and choose the tracker that you want to use (non-CPR).
2. Run `lObj.tracker.track({'movies to track'},'trkfiles',{'trkfilenames for movies'})`. This will track the movies in the cell array `{'movies to track'}`, writing the predictions to the files specified by `'trkfiles',{trkfilename for movie'}`. Note the order much match the order of movies listed in the first cell array. 




## There are two main ways to track movies using GPUs:
## 1. 'Track' button in the GUI
This method lets you track the movies loaded into the project (using any GPU backend). The frames to be tracked are specified by the drop down menu below the 'Track' button. The 'current' tracker will be used. The 'current' is based on which Track > Tracking algorithm is selected. The predictions created by tracking in the GUI will be displayed as 'predictions', and can be exported to trk files using File > Import/Export > Export Predictions to Trk File (Current Movie) or Track > Export current tracking results > current movie or all movies. 


## 2. With the GUI open using command line. 
This method allows you to track movies that internal or external to your APT project (using any GPU backend). 

First, **start APT** using `lObj = StartAPT;`, **open your project**, and then **select the trained tracker** (non-CPR) that you want to use for tracking.

Then you will **run** `lObj.tracker.track({'movies to track'},'trkfiles',{'trkfilenames for movies'})` from the MATLAB command line. 

**Always required variables:**

`lObj.tracker.track({'/path/to/movie.avi'},'trkfiles',{'/path/to/out.trk'})` -  tracks the movie specified in the cell array `{'/path/to/movie.avi'}`, writing the predictions to the file specified by `'trkfiles',{trkfilename for movie'}`. 

**If tracking multiple movies**, use cell arrays to list all variables: 
`lObj.tracker.track({'/path/to/movie1.avi';'/path/to/movie2.avi'},'trkfiles',{'/path/to/outputmovie1.trk';'/path/to/outputmovie2.trk'})`. 

Note the order of all variables must correspond to the order of the movies in the initial cell array. If a single GPU is available the movies will be tracked serially, otherwise in parallel. 

**Additional variables:**

`'trxfiles',{'/path/to/bodytracking.mat'}` - must be set for projects with [body tracking](https://github.com/kristinbranson/APT/wiki/Body-Tracking-and-trx-file-specifications). 

`'cropRois', {[xlo,ylo,xhi,yhi]}` - **must be set for projects with [cropping](https://github.com/kristinbranson/APT/wiki/Cropping-Movies)**. 

**Optional variables:**

`'f0',[startframe],'f1',[endframe]` - set a range of frames to track from f0 to f1.

`'targets',{[Tgts Id Nums]}` - select which targets to track for projects with body tracking. 








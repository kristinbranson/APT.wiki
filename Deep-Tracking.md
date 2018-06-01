### Deep Tracking Run Configurations

Tracking with deep learning (DL) requires Python, TensorFlow, and CUDA/cuDNN to take advantage of GPUs. Currently we support the following run configurations:
1. User workstation runs MATLAB on Linux and has Singularity installed. DL runs on local machine in Singularity image.
2. (JRC) User workstation runs MATLAB on Linux and has access to JRC login1/login2 to trigger bsub jobs via ssh. DL runs in a pre-built singularity image on the JRC GPU cluster. 
   * If the user 'workstation' is a cluster node, bsub jobs are submitted directly. Otherwise the user workstation must have ssh access to login1/login2 for job submission.
   * Hung/problematic jobs need to be manually managed via "bsub" (LSF) commands on login1/login2.
3. (dev) User workstation runs MATLAB on Linux and has DL stack installed locally. DL runs on local machine in a virtual env.

Tracking with DL requires the MATLAB>=R2017a and the Parallel Computing Toolbox.

### Install (PoseTF)

The poseTF code is available at https://github.com/mkabra/poseTF. Clone/download and add an entry to your <APT>/Manifest.txt:
```
posetf,/path/to/your/poseTF/checkout
```

### Trackers in Projects

All new projects will contain one instance each of all known/available trackers. Legacy projects are similarly updated to have one tracker of each known type. For now the implemented types are CPR and poseTF. Trackers can be live-switched under the Track> menu and retain state even when not selected. The Track and Train buttons, any visualized tracking results, and some menu subitems under the Track> menu apply to the currently selected tracker. 

When saved, state for all trackers is saved and reloaded at project-load time. The saved project remembers which tracker was active at save-time and this tracker is restored.

To access tracker objects, use the .trackGetTracker methods as shown below. This is particularly useful for poseTF (and other DL backends), as these have more moving parts that may require manual supervision and/or debugging at times.
```
ptfObj = lObj.trackGetTracker('poseTF'); % [oseTF tracker object
cprObj = lObj.trackGetTracker('cpr'); % CPR tracker object
```

### poseTF Project Prep

**poseTF Tracking Parameters**

Setting tracking parameters is available under Track>Configure tracking parameters, as usual. This menu includes a parameter tree for all known trackers.

* (todo) Number of channels can be inferred from the movie
* CropX/Y. These are the pixel coordinates (0-based?) of the "upper-left" (smallest x, smallest y) corner of a rectangular ROI that will be cropped from the movie for processing by poseTF.
  * The View 2, View 3 parameters are for multi-view projects and can be disregarded for a single-view project.
* CacheDir. This must be a full filesystem path accessible on both the user workstation as well as from wherever the DL backend is running (depending on the Run Configuration above). Trained model(s), logfiles, and various DL artifacts are stored within this CacheDir.
  * It may be useful to directly inspect the CacheDir for troubleshooting etc.

As with CPR tracking, parameter settings are saved with the tracker in its project.

**Singularity BIND_PATH**

APT currently defaults to DL Run Configuration 2. above: DL is run using pre-built singularity images. In order to access movies and trxfiles, singularity must be informed of filesystem locations it will need to mount within the container.

At the moment, for ease of implementation, please **fully macroize the movie/trx files in your project** by replacing common "root" directories with project macros before running poseTF in Run Configuration 2. APT will add all macro-defined paths to the Singularity BIND_PATH, so that all movies and trxfiles will be accessible to DL within the Singularity container.

For instance, if a project contains the following movies:
```
/path/to/exp1/trial1/movie.avi
/path/to/exp1/trial2/movie.avi
/otherpath/to/exp2/trial1/movie.avi
/otherpath/to/exp2/trial2/movie.avi
``` 

then by macro-izing your project as follows
```
$exp1/trial1/movie.avi
$exp1/trial2/movie.avi
$exp2/trial1/movie.avi
$exp2/trial2/movie.avi
``` 
then APT will know to add `/path/to/exp1` and `/otherpath/to/exp2` to BIND_PATH. Please see https://github.com/kristinbranson/APT/wiki/Path-Macros for information on macros.



### poseTF Training

<img src="https://github.com/kristinbranson/APT/blob/feature/deeptrack/doc/images/dltrnmon.png" width="400">

**Overview**

When APT Trains or Tracks with a DL tracker like poseTF, a system call is made and DL runs in a separate process. As the DL library refines a model or produces tracking output, a second background process, spawned in MATLAB using the Parallel Toolbox, monitors the filesystem for changes and updates APT.

When Training, the training monitor shows a plot of training loss over iterations. A simple message is displayed at the commandline when training is complete.

Tracking with poseTF typically occurs quite quickly, unless a job is pending execution. Here there is no progress indication, but when tracking is complete a commandline message is displayed and tracking results appear in the UI as appropriate.

Once Training has started, Tracking can be done at any time. The latest available updated model will be used for tracking. Models are written/updated to disk at interation intervals per the PoseTF>"Training data save steps" tracking parameter.
Open Issues:
* To see what system command would be used to spawn a training or tracking job without actually spawning the background process, set the ptfObj.dryRunOnly flag to true.
* Currently there is no way to stop an in-progress train except by manually killing the background process.
* Currently there is no way to track with a trained model from an iteration prior to the latest/final trained model.


### poseTF Tracking

### Miscellany
### Deep Tracking Run Configurations

Tracking with deep learning (DL) requires Python, TensorFlow, and CUDA/cuDNN to take advantage of GPUs. Currently we support the following run configurations:
1. User workstation runs MATLAB on Linux and has Singularity installed. DL runs on local machine in Singularity image.
2. (JRC) User workstation runs MATLAB on Linux and has access to JRC login1/login2 to trigger bsub jobs via ssh. DL runs in a pre-built singularity image on the JRC GPU cluster. 
   * If the user 'workstation' is a cluster node, bsub jobs are submitted directly. Otherwise the user workstation must have ssh access to login1/login2 for job submission.
   * Hung/problematic jobs need to be manually managed via "bsub" (LSF) commands on login1/login2.
3. (dev) User workstation runs MATLAB on Linux and has DL stack installed locally. DL runs on local machine in a virtual env.

Tracking with DL requires the MATLAB >=R2017a and the Parallel Computing Toolbox.

### Setup (PoseTF)

The poseTF code is available at https://github.com/mkabra/poseTF. Clone/download and add an entry to your <APT>/Manifest.txt:
```
posetf,/path/to/your/poseTF/checkout
```

### Trackers in Projects

All projects now contain one instance of all known/available trackers. Currently each APT project will come have one CPR and one poseTF tracker. Trackers can be live-switched under the Track> menu and retain state even when not selected. The Track and Train buttons, any visualized tracking results, and menu subitems under the Track> menu apply to the currently selected tracker. 

When saved, state for all trackers is saved and reloaded at project-load time.

To access the tracker objects:
```
ptfObj = lObj.trackGetTracker('poseTF'); % PoseTF tracker object
cprObj = lObj.trackGetTracker('cpr'); % CPR tracker object
```

### poseTF Training

**Overview**
When APT Trains or Tracks with a DL tracker like poseTF, a system call is made and DL runs in a separate process. As the DL library refines a model or produces tracking output, a second background process (spawned in MATLAB using the Parallel Toolbox) monitors the filesystem for changes and updates APT.

**Project Prep**
* CacheDir
* By default, APT currently uses DL run configuration 2. above: DL is run using pre-built singularity images. In order to access movies and trxfiles, singularity must be informed of filesystem locations it will need to access


When Training, the training monitor shows a plot of training loss over iterations. A simple message is displayed at the commandline when training is complete.

Tracking with poseTF typically occurs quite quickly, unless a job is pending execution. Here there is no progress indication, but when tracking is complete a commandline message is displayed and tracking results appear in the UI as appropriate.

Once Training has started, Tracking can be done at any time. The latest available updated model will be used for tracking. Models are written/updated to disk at interation intervals per the PoseTF>"Training data save steps" tracking parameter.
Open Issues:
* To see what system command would be used to spawn a training or tracking job without actually spawning the background process, set the ptfObj.dryRunOnly flag to true.
* Currently there is no way to stop an in-progress train except by manually killing the background process.
* Currently there is no way to track with a trained model from an iteration prior to the latest/final trained model.






### Tracking

### Miscellany
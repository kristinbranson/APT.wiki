## Deep Tracking Run Configurations

Tracking with deep learning (DL) requires Python, TensorFlow, and CUDA/cuDNN to take advantage of GPUs. Currently we support the following run configurations:

1. (AWS) User workstation runs MATLAB on any OS (currently tested on Linux and Windows). User has an Amazon Web Services (AWS) account and has configured one or more EC2 instances (see [AWS EC2 Quickstart](https://github.com/kristinbranson/APT/wiki/AWS-EC2-QuickStart)). DL runs in the cloud on AWS EC2.
   * Your (the user's) account is billed for EC2 usage/storage. This workflow is in development, so you should periodically check the AWS console/dashboard to monitor the state of your EC2 instances. At times the backend compute may become "disconnected" from the MATLAB client and require manual management.
2. (JRC, **current default**) User workstation runs MATLAB on Linux and has access to JRC login1/login2 to trigger bsub jobs via ssh. DL runs in a pre-built singularity image on the JRC GPU cluster. 
   * The user workstation must have ssh access to login1/login2 for job submission. Currently Host Key Verification is not disabled in ssh calls. If you have never sshed into login1/login2, do this once manually so that login1/login2 are locally recognized ssh hosts.
   * Hung/problematic jobs need to be manually managed via "bsub" (LSF) commands on login1/login2.
3. (last 15% not implemented yet) User workstation runs MATLAB on any OS, has Docker installed, and has a GPU (with appropriate dependencies installed). DL runs on user workstation in the Docker image.

Tracking with DL requires the MATLAB>=R2017a and utilizes the Parallel Computing Toolbox.

## Trackers in Projects

All new projects will contain one instance each of all known/available trackers. Legacy projects are similarly updated to have one tracker of each known type. For now the implemented types are CPR and poseTF. Trackers can be live-switched under the Track> menu and retain state even when not selected. The Track and Train buttons, any visualized tracking results, and some menu subitems under the Track> menu apply to the currently selected tracker. 

When saved, state for all trackers is saved and reloaded at project-load time. The saved project remembers which tracker was active at save-time and this tracker is restored.

To access tracker objects, use the .trackGetTracker methods as shown below. This is particularly useful for poseTF (and other DL backends), as these have more moving parts that may require manual supervision and/or debugging at times.
```
ptfObj = lObj.trackGetTracker('poseTF'); % poseTF tracker object
cprObj = lObj.trackGetTracker('cpr'); % CPR tracker object
```

## poseTF Project Prep

**poseTF Tracking Parameters**

Setting tracking parameters is available under Track>Configure tracking parameters, as usual. This menu includes a parameter tree for all known trackers.

* CacheDir. This must be a full filesystem path accessible on both the user workstation as well as from wherever the DL backend is running (depending on the Run Configuration above). Trained model(s), logfiles, and various DL artifacts are stored within this CacheDir.
  * It may be useful to directly inspect the CacheDir for troubleshooting etc.
* Scale, BatchSize. (todo) Mayank are there any heuristics or guidelines here for preventing OOM errors or similar.

As with all APT trackers, parameter settings are saved with the tracker in its project.

**(JRC Cluster run configuration) Singularity BIND_PATH**

APT currently defaults to DL Run Configuration 2. above: DL is run using pre-built singularity images. In order to access movies and trxfiles, singularity must be informed of filesystem locations it will need to mount within the container.

At the moment, for ease of implementation, please **fully macroize the movie/trx files in your project** by replacing common "root" directories with project macros before running poseTF in Run Configuration 2. APT will add all macro-defined paths to the Singularity BIND_PATH, so that all movies and trxfiles will be accessible to DL within the Singularity container.

For instance, if a project contains the following movies:
```
/path/to/exp1/trial1/movie.avi
/path/to/exp1/trial2/movie.avi
``` 

then by macro-izing your project as follows
```
$root/exp1/trial1/movie.avi
$root/exp1/trial2/movie.avi
``` 
then APT will know to add `/path/to` to BIND_PATH. Please see https://github.com/kristinbranson/APT/wiki/Path-Macros for information on macros.

**(AWS run configuration) Connecting APT with AWS**

This section assumes you have already created an AWS account, created Access Keys, installed and configured the AWS CLI, and performed these and all other steps in [AWS EC2 Quickstart](https://github.com/kristinbranson/APT/wiki/AWS-EC2-QuickStart).

To start and communicate with EC2 instances, [AWS EC2 Quickstart](https://github.com/kristinbranson/APT/wiki/AWS-EC2-QuickStart) had you create an ssh Key Pair. You will need the name of this Key Pair, as well as the full path to the .pem file stored on your local workstation. The .pem file contains the private key for the key pair.

**If you have not started any EC2 instances**, you can do so now in MATLAB:
```
% keyName is the name of your key pair in a char/string
% pemFile is the full local path of your .pem file
aws = AWSec2(keyName,pemFile);

% If this returns true, you are now spinning up an EC2 instance
tfsucc = aws.launchInstance() 
```

**Alternatively, you may have an existing EC2 instance**, which you can inspect via the EC2 Console. If your instance is **Stopped**, select Instance State>Start to Start the instance and change its state to **Running**. The EC2 Console also lists the instanceID for your running instance. 

In MATLAB run the following:
```
% keyName is the name of your key pair in a char/string
% pemFile is the full local path of your .pem file
aws = AWSec2(keyName,pemFile);

aws.instanceID = instanceID;

% If this returns true, you are now spinning up an EC2 instance
aws.inspectInstance();
```

OK, your EC2 instance is running and in MATLAB you now have an `aws` handle object representing this instance. To connect APT with EC2:
```
ptfObj = lObj.trackGetTracker('poseTF'); % poseTF tracker object
ptfObj.setBackend('aws');
ptfObj.setAWSEC2(aws);
```

You are now ready to train and track with DL on EC2!

## poseTF Training

<img src="https://github.com/kristinbranson/APT/blob/feature/deeptrack/doc/images/dltrnmon.png" width="400">

When APT Trains or Tracks with a DL tracker like poseTF, a system call is made and DL runs in a separate process. As the DL library refines a model or produces tracking output, a second background process, spawned in MATLAB using the Parallel Toolbox, monitors the filesystem for changes and updates APT.

When Training, the training monitor shows a plot of training loss over iterations. A simple message is displayed at the commandline when training is complete. While training is running, the following command displays the live logfile for the current training session. This logfile is in a raw format but can be useful for checking on the state of training.

```
ptfObj = lObj.trackGetTracker('poseTF'); % poseTF tracker object
ptfObj.trnPrintLogs;
```

APT is designed to detect many runtime errors that can occur with DeepLearning backends. If an error is detected, a diagnostic message will be displayed and the training monitor will be stopped. For the moment, in many cases the DL process spawned via bsub must be manually killed.

If it is necessary to manually stop training, run the following, and manually kill the training bsub process.
```
ptfObj.bgTrnReset;
```


## poseTF Tracking

Tracking with poseTF typically occurs quite quickly, unless a job is pending execution. Here there is no progress indication, but when tracking is complete a commandline message is displayed and tracking results appear in the UI as appropriate.

As with Training, a system call is made and DL runs in a separate process; this DL process is itself monitored by a tracking monitor process that looks for tracking output in the filesystem. Again, APT attempts to detect runtime errors, and if an error is detected, in some cases a DL process must be manually killed. The following command checks on the state of the pending or most recent tracking job:

```
ptfObj = lObj.trackGetTracker('poseTF'); % poseTF tracker object
ptfObj.trkPrintLogs;
```

Since DL Training and Tracking are entirely separate DL processes with separate monitoring processes, once Training has started, Tracking can be done at any time. (**Note:** this is currently not true when using AWS as the backend, since it might require multiple EC2 instances. Currently, when using AWS, at most a single training or tracking session can be running for a given APT session at one time.) If Training is not complete, the most recent trained model is used for tracking. Models are written/updated to disk at iteration intervals per the PoseTF>"Training data save steps" tracking parameter.
 
If it is necessary to manually stop tracking, run the following, and manually kill the tracking bsub process.
```
ptfObj.bgTrkReset;
```

## Notes and Open Issues
* If your training monitor usually works, then seems to abruptly stop working: Sometimes after a MATLAB session has been open for a long time, the local parallel pool gets into a bad or hung state. The training monitor operates in a background thread and becomes unresponsive. Restarting MATLAB may address this problem.
* To see what system command would be used to spawn a training or tracking job without actually triggering the process, set the `ptfObj.dryRunOnly` flag to true.
* Currently there is no way to track with a trained model from an iteration prior to the latest/final trained model.


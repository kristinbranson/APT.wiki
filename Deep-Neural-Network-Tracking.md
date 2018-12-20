## Deep Neural Network Tracking Configurations

APT makes use of GPUs to train trackers using deep learning (DL). To make it possible to use deep learning, even if you don't have a powerful GPU on their local machine, there are three possible "backends". This is configurable under the **Track -> GPU/Backend configuration** menu. 

1. **Amazon Web Services (AWS)**. APT is run within MATLAB on your local computer. This should be compatible with any operating system (currently, we have tested on Linux and Windows). To use AWS, you must have an Amazon Web Services (AWS) account that has been configured for one or more EC2 instances (see [AWS EC2 Quickstart](https://github.com/kristinbranson/APT/wiki/AWS-EC2-QuickStart)). The APT user interface will continue to run locally on your computer, but DL-based training and tracking will both run in the cloud on the AWS EC2. 
   * Your account is billed for EC2 usage/storage. This workflow is in development, so you should periodically check the AWS console/dashboard to monitor the state of your EC2 instances. At times the backend compute may become "disconnected" from the MATLAB client and require manual management.
2. **Janelia Research Campus' Cluster (JRC, current default)**. This option is **Janelia-specific**. Your computer must run MATLAB on **Linux** and have access to JRC's login1/login2 machines via ssh. Commands are sent to the JRC cluster by sshing to login1 or login2 and calling bsub. For this, ssh to login1 and login2 must be set up so that it does not prompt you for any information. 
   * **login1 and login2 must be computers you have sshed to before**. If you have never sshed into login1/login2, do this once manually so that login1/login2 are [locally recognized ssh hosts](https://www.techrepublic.com/article/how-to-easily-add-an-ssh-fingerprint-to-your-knownhosts-file-in-linux/). Type `ssh login1` in your terminal. If you have never sshed to login1 before, it will say something like:  
`$ ssh login1
The authenticity of host 'login1' can't be established.
ECDSA key fingerprint is    <something>.
Are you sure you want to continue connecting (yes/no)? yes`
Entering *yes* here will result in login1 being added to the file `~/.ssh/known_hosts`, and when you ssh to login1 again, it will not ask you the autheticate. *Repeat the above for login2*. 
   * **You must have enabled password-less sshing on login1 and login2**. For this to happen, your RSA public key must be included in the file *~/.ssh/authorized_keys on the Janelia file server*. You can find information about this [here](https://www.tecmint.com/ssh-passwordless-login-using-ssh-keygen-in-5-easy-steps/). A command to do this is:  
`cat ~/.ssh/id_rsa.pub | ssh login1 'cat >> .ssh/authorized_keys'`
   * File paths on the Janelia file server should match paths to any relevant data on your local machine. E.g. if a movie you have labeled is at `/groups/branson/home/bransonk/mymovie.avi`, then `/groups/branson/home/bransonk/mymovie.avi` should be accessible both on login1 and on your local machine. 
   * Before trying this, please make sure that running `ssh login1` and `ssh login2` at the terminal do not ask you any questions, and don't require any additional input. 
   * Hung/problematic jobs need to be manually managed via "bsub" (LSF) commands on login1/login2.
3. **Local machine using Docker (Docker)**. **Under development**. Your machine runs MATLAB on any OS, has Docker installed, and has a GPU (with appropriate dependencies installed). DL runs on your local machine using the Docker image we created for code dependencies. 

Tracking with DL requires the MATLAB>=R2017a and utilizes the Parallel Computing Toolbox.

## Deep Network Architectures

All new projects will contain one instance each of all known/available trackers. Legacy projects are similarly updated to have one tracker of each known type. Currently, the implemented types are
* **Cascaded Pose Regression (CPR)**
* **Deep Convolutational Network - MDN**: Mixture Density Network
* **Deep Convolutational Network - UNet**
* **Deep Convolutational Network - DeepLabCut**
Trackers can be live-switched under the Track> menu and retain state even when not selected. The Track and Train buttons, any visualized tracking results, and some menu subitems under the Track> menu apply to the currently selected tracker. 

When saved, state for all trackers is saved and reloaded at project-load time. The saved project remembers which tracker was active at save-time and this tracker is restored.

To access tracker objects, use the .trackGetTracker methods as shown below. This is particularly useful for MDN (and other DL backends), as these have more moving parts that may require manual supervision and/or debugging at times.
```
mdnObj = lObj.trackGetTracker('mdn'); % MDN tracker object
cprObj = lObj.trackGetTracker('cpr'); % CPR tracker object
```

**KB 20181220: Information below here has not been updated.**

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


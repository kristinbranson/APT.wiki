### Deep Tracking Run Configurations

Tracking with deep learning (DL) requires Python, TensorFlow, and CUDA/cuDNN to take advantage of GPUs. Currently we support the following run configurations:
* User workstation runs MATLAB on Linux and has Singularity installed. DL runs on local machine in Singularity image.
* (JRC) User workstation runs MATLAB on Linux and has access to JRC login1/login2 to trigger bsub jobs via ssh. DL runs in a pre-built singularity image on the JRC GPU cluster. 
  * Hung/problematic jobs need to be manually managed via "bsub" (LSF) commands on login1/login2.
* (dev) User workstation runs MATLAB on Linux and has DL stack installed locally. DL runs on local machine in a virtual env.

### Setup (PoseTF)

The poseTF code is available at https://github.com/mkabra/poseTF. Clone/download and add an entry to your <APT>/Manifest.txt:
```
posetf,/path/to/your/poseTF/checkout
```

### Trackers in Projects

All projects now contain all known/available trackers. Currently this is CPR and poseTF

### Training

### Tracking

### Miscellany
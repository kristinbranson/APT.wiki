### Deep Tracking Run Configurations

Tracking with deep learning (DL) requires Python, TensorFlow, and CUDA/cuDNN to take advantage of GPUs. Currently we support the following run configurations:
* (JRC) User workstation runs MATLAB on Linux and has access to JRC login1/login2 to trigger bsub jobs via ssh. DL runs in a pre-built singularity image on the JRC GPU cluster. 
  * Hung/problematic jobs need to be manually managed via "bsub" (LSF) commands on login1/login2.
* (JRC) User workstation runs MATLAB on Linux and has Singularity installed. DL runs on local machine in Singularity image.
* (dev) User workstation runs MATLAB on Linux and has DL stack installed locally. DL runs on local machine in a virtual env.

### Setup (PoseTF)




### Selecting a Deep Tracker

### Training

### Tracking

### Miscellany
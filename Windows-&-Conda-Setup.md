We use Conda to run APT using GPUs locally on a Windows machine. 
1. Download and install Anaconda Python 3.7 version for Windows:
[https://www.anaconda.com/distribution/](https://www.anaconda.com/distribution/)
2. Download and install
[https://developer.nvidia.com/cuda-10.0-download-archive?target_os=Windows&target_arch=x86_64&target_version=10&target_type=exenetwork](CUDA v. 10.0)
3. Start an Anaconda prompt ([Start Menu -> Anaconda3 -> Anaconda Prompt](https://github.com/kristinbranson/APT/blob/develop/docs/images/AnacondaPrompt.png)). 
4. Update Conda. Within the Anaconda terminal, type:<br>
`conda update conda`<br>
`conda upgrade --all`
5. Create the APT environment. Within the Anaconda terminal, type:<br>
`conda create --name APT`
6. Activate the APT environment. Within the Anaconda terminal, type:<br>
`conda activate APT`
7. Install dependencies. Within the Anaconda terminal, type:<br>
`conda install -c anaconda tensorflow-gpu=1.13.1 keras=2.2.4`<br>
`conda install -c conda-forge opencv=3.4.4 hdf5storage=0.1.15 imageio=2.5.0 scikit-image=0.15.0 matplotlib=3.0.3 future=0.17.1 easydict=1.9`

In APT, you should be able to choose "Conda" as the backend to use this APT conda environment.


NVIDIA GPUs have recently [become available](https://www.docker.com/blog/wsl-2-gpu-support-for-docker-desktop-on-nvidia-gpus/) to Docker applications on Windows via WSL2. APT backend development and maintenance can potentially be simplified by standardizing on a Docker-based backend where possible.


## Microsoft Windows 

A [recent](https://docs.microsoft.com/en-us/windows/ai/directml/gpu-cuda-in-wsl) version of Windows 10 or 11 is required. 

Note: in some of the external documentation linked below, Windows 10 support is described as requiring technical previews or development releases. This should no longer be the case; an ordinary Windows 10 installation should work fine provided it is fairly up-to-date.

Note: The backend setup described here has not yet been tested on Windows 11.

## NVIDIA Driver

[Install the latest NVIDIA Driver](https://docs.nvidia.com/cuda/wsl-user-guide/index.html#getting-started-with-cuda-on-wsl) appropriate for your card and system. 

[CUDA on WSL](https://developer.nvidia.com/cuda/wsl) contains some additional information.

## Install/Upgrade WSL
[Install WSL](https://docs.microsoft.com/en-us/windows/ai/directml/gpu-cuda-in-wsl#install-wsl) on your Windows system. See also
[Install Linux on Windows with WSL](https://docs.microsoft.com/en-us/windows/wsl/install). 

The default Linux distribution (Ubuntu) will work with APT.

If you had already been using WSL 1 on your system, you may need to set your default WSL version.

## Docker Desktop
[Install Docker Desktop](https://docs.docker.com/desktop/windows/wsl/) and enable the WSL2 backend according to the instructions in the link.

(The `Linux kernel update package` prerequisite is probably unnecessary unless you are migrating/upgrading from an older Windows version.)






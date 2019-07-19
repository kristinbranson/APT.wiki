This page describes setting up APT to train and track on local GPU(s) using Docker on Linux.

## Installation Steps
* Install docker by following the instructions under https://docs.docker.com/install/linux/docker-ce/ubuntu/#install-using-the-repository and then https://docs.docker.com/install/linux/docker-ce/ubuntu/#install-docker-ce-1.
* Run the post-installation steps under "Manage Docker as a non-root user" so you can run docker without sudo.
* Install nvidia-docker2 (https://github.com/NVIDIA/nvidia-docker).
* Pull the latest APT docker image: `docker pull bransonlabapt/apt_docker:latest`. This will download the pre-built APT docker container.

## Test Your Installation
Here are some test commands you can try to check that everything is working as expected:
* In a linux terminal: `docker run hello-world`. This tests your Docker installation.
* In a linux terminal: `docker run --runtime=nvidia --rm nvidia/cuda:9.0-base nvidia-smi`. This tests your Nvidia-Docker installation.




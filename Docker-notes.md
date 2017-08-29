# Using Docker for deep learning

John followed the directions [here](https://github.com/floydhub/dl-docker). What he had to do:

## Preparing for the container:

1. We already had CUDA installed, so no problem there. If not already installed, you'd need to do it.

1. Install Docker CE using directions [here](https://docs.docker.com/engine/installation/linux/docker-ce/ubuntu/). (Note that the lab machines are `x86_64`, so follow the command corresponding to **amd64** in the directions.

1. Install Nvidia-docker from the [releases page](https://github.com/NVIDIA/nvidia-docker/releases) by running something like (I copied the link from the page):
   ```
   wget https://github.com/NVIDIA/nvidia-docker/releases/download/v1.0.1/nvidia-docker_1.0.1-1_amd64.deb
   sudo apt install ./nvidia-docker_1.0.1-1_amd64.deb
   ```

## Building the container:

1. Unfortunately, as explained [here](https://github.com/floydhub/dl-docker#option-2-build-the-docker-image-locally), if you want GPU support, you need to build the image locally. This was straightforward, but took a while.
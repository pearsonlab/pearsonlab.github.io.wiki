# Using Docker for deep learning

John followed the directions [here](https://github.com/floydhub/dl-docker). What he had to do:

## Preparing for the container:

1. We already had CUDA installed, so no problem there. If not already installed, you'd need to do it.

1. Install Docker CE using directions [here](https://docs.docker.com/engine/installation/linux/docker-ce/ubuntu/). (Note that the lab machines are `x86_64`, so follow the command corresponding to **amd64** in the directions.

1. [Install nvidia-docker](https://github.com/NVIDIA/nvidia-docker#ubuntu-distributions)

1. I also needed to
   ```
   sudo apt install nvidia-modprobe
   ```

## Building the container:

1. Unfortunately, as explained [here](https://github.com/floydhub/dl-docker#option-2-build-the-docker-image-locally), if you want GPU support, you need to build the image locally. This was straightforward, but took a ~~while~~ long time.

   **Edit**: OpenCV build failed when I tried to run this. Alternatives below.

1. For Theano/Lasagne, there's a [docker image](http://lasagne.readthedocs.io/en/latest/user/installation.html#docker) 
   -   Because of an error with an outdated version of the Python `six` package ([see here](https://stackoverflow.com/questions/38644575/import-error-on-from-six-import-raise-from)) needed to upgrade that.
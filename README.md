# CSCI-MTSU-JupyterHub

Docker container for CSCI @ MTSU (ver. 2026-12-18)

Source: [https://github.com/Phillips-Lab-MTSU/CSCI-MTSU-JupyterHub](https://github.com/Phillips-Lab-MTSU/CSCI-MTSU-JupyterHub)

This container is built on top of jupyter/datascience-notebook provided by jupyter/docker-stacks. It provides a JupyterLab environment with several essential (and non-essential) tools used in CSCI courses.

**Only if you are running on Linux with an NVIDIA GPU**: You will also need to make sure your Docker installation is set up to use the Nvidia container toolkit, as described [here](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html), then just `sudo apt-get install nvidia-container-toolkit` if you are using NVIDIA/CUDA on your host.

### Running the container image...

The recommended way to obtain the docker image is to pull from DockerHub:
```
docker pull jlphillips/csci:2027-Spring
docker run -it --rm -p 8888:8888 --gpus all --user root -e GRANT_SUDO=yes -v /home/jphillips:/home/jovyan/work jlphillips/csci:2027-Spring
```

Three important notes to make the above commands succeed:

1. **You will need to modify `/home/jphillips` to instead indicate where your files are located in order to make this work...**
2. **You will need to drop the `--gpus all` flag if you do not have any compatible GPU devices on your system...**
3. **If you are running on Linux, but your user id is *not* 1000 (typical, but not always), then you should add `-e NB_UID=${UID}` to your command...**

### Building the container image...

If you want to build the image yourself (rather than pulling the image from DockerHub - note this is probably **not** what you want to do), but you may do the following...

To prep:
```
git clone https://github.com/Phillips-Lab-MTSU/CSCI-MTSU-JupyterHub.git
```

1. Main issue preventing an automated build: unfortunately, both PyCharm and CLion do not have consistently-available download links (they are short-lived). You will need to use a browser to proceed to the download page for both and download interactively. The downloads **do not have to complete** but you will need to copy-paste the **download URLs** for each of these into `Dockerfile` at the appropriate locations. There are ARG variables for each of these URLs and they are easy to find in the `Dockerfile` (near the end) and you have a *limited amount of time* to finish the build steps below before they will expire.
2. You might consider commenting out the PyCharm and CLion sections from the `Dockerfile` entirely if you do not want these tools in your image (perfectly fine, doesn't impact anything else in the image). If you try to use the `Dockerfile` as-given then you will be using the download links that I used when building the image, neither will work anymore and cause the build to fail.
3. You **must** choose one of the two options above and edit `CSCI-MTSU-JupyterHub/Dockerfile` accordlingly.

To build:
```
docker build -t csci:2027-Spring CSCI-MTSU-JuptyerHub
```

To run (see other notes above also):
```
docker run -it --rm -p 8888:8888 -- gpus all --user root -e GRANT_SUDO=yes -v /home/jphillips:/home/jovyan/work csci:2027-Spring
```

### Converting to an apptainer image (sif format)

You can convert the stack to sif format for running with apptainer using apptainer ([https://apptainer.org/](https://apptainer.org/) itself:
```
apptainer build csci-2027-Spring.sif docker://jlphillips/csci:2027-Spring
```

If you have a local image instead (from building above, then you could connect to your local docker daemon instead):
```
apptainer build csci-2027-Spring.sif docker-daemon://csci:2027-Spring
```

### Running with apptainer

Once you have built the SIF, then you can run it with a command similar to this *from your home directory*:
```
mkdir jlab-workspace
apptainer run --bind /home/jphillips/jlab-workspace:/home/jovyan --env NB_UID=${UID} --writable-tmpfs csci-2027-Spring.sif
```
Note that apptainer will not allow `sudo` inside of the container because it runs in userspace and the image filesystem is *read-only*, however the `jlab-workspace` directory that is created above can be used to house temporary files (some are necessary for the container app to function), and any local packages that you want to install using `pip install --user` (they will persist across restarts in this directory). You can always remove the `jlab-workspace` directory or use any other directory of your choosing instead to make room for these files.


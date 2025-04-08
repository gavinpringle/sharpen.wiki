
## Introduction

This document describes how to deploy sharpen on the EIDF GPU Service.

NB In all the examples in this document and in the example batch scripts provided here and in the git repositories, take care to replace my username, <code>gavingcf</code>, with your own username, and replace my project code, <code>y23</code>, with your own project code.

## For course coordinators

This document describes how the sharpen exercise was ported from the Cirrus GPUs to EIDF GPUs.


### Accounts creation

Details of what to ask for when creating accounts for students.

Avoid sharing groups/accounts/GPUs/etc, for security reasons.

## For students

## Running sharpen GPU code on Ultra2 gpu cluster

### Overview:

GPU cluster uses nvidia GPUs: 32 H100 80GB GPUs and 223 A100 GPUs, where the latter is in various multi-use and single-use GPU configurations.

It is hosted on HPE Apollo 6500 Gen10 servers, each of which offers 8 GPUs, 1TiB of RAM and 256 CPU cores. Kubernetes is employed and Ceph pools provide storage. 

Users can employ 8 GPUs at most, with access to both MIG-enabled (multi-instance GPU) and full GPUs.

A Workflow to replicate the traditional HPC workflow.

0/ create and publish a docker image to execute a bash script.
1/ login into your GPU-enabled VM
2/ create a yaml batch script to pull and deploy container image
3/ create PV and PVC - a temporary file space the VM and container share - using YAML files and apply them using kubectl.
4/ stage files to PV as required   
   i/ myscript.sh and input file
   ii/ source files and Makefile if re-compiling
5/ edits/compilations/test runs/etc
  i/ edit source and Makefile files for the PV
  ii/ edit myscript.sh to reflect work required: make, run, make && run.
  iii/ submit batch scripts in YAML files and apply them using kubectl to run container
6/ retrieve results from PV.
7/ clean up PV and stale containers. 


This might be clunky for the edit/compile cycle.  To streamline, change myscript.sh and use 'sleep'  command, which will keep the container running and you can then ssh into the container and edit/compile on the command line.    Contains persist until CMD returns or wall clock reached (5 days default).


### Details

#### build container on laptop

##### install docker: https://docs.docker.com/get-started/get-docker/

##### create Docker file

```
FROM nvidia/cuda:11.8.0-devel-ubuntu20.04
# update and install
RUN apt-get update && apt-get install -y \
    build-essential \
    && rm -rf /var/lib/apt/lists/*
# container changes directory to its /app directory
WORKDIR /app
# Copy the current local directory contents into the container at /app
COPY . /app
# Compile the CUDA code when building the container
RUN make
# Command to run when the container is launched 
CMD ["./myscript.sh"]
```

where./myscript.sh, can be used to make or run or make and run or just sleep to enable you to ssh into the container.

FROM employs an existing docker container from nvidia.  This one includes a basic runtime and compile environment.  Compilation can be done in the VM; however, building within the container avoids any possible mismatches between the container environment and the VM environment.

Cirrus uses gnu v10.2 and cuda toolkit v12.2.  To use these, switch to the image:
nvidia/cuda:12.2.0-devel-ubuntu22.04
google search gives docker hub image:
https://hub.docker.com/layers/nvidia/cuda/12.2.0-runtime-ubuntu22.04/images/sha256-c70b723afefca9f4a49bd3ba7f5466d62abf7d816f68a171044e796402659888?context=explore

*** this is for linux/arm64 or linux/amd64. Is this ok?!
*** eidf gpu services has 4912 CPU Cores (AMD EPYC and Intel Xeon)
*** Does this image restrict me to AMD EPYC only?

https://catalog.ngc.nvidia.com/orgs/nvidia/containers/nvhpc/tags
nivida itself has 25.1-devel-cuda12.6-ubuntu22.04
and to match what's on cirrus:
nvcr.io/nvidia/nvhpc:23.9-devel-cuda12.2-ubuntu22.04




First RUN ensures the container is up-to-date

WORKDIR creates a working directory within the container (namely /app) and changes directory to /app.

COPY command copies all files and directories from the current directory on your host machine (where the Docker build is executed) into the /app directory inside the Docker container. This includes your source code, Makefile, and any other necessary files.

RUN execute the make command when building the container, which uses your Makefile to compile the code

CMD specifies the command to run.   

###### create Docker container image and upload (publish)

1/Log into your VM:
Using ssh from a terminal:

ssh -J <username>@eidf-gateway.epcc.ed.ac.uk <username>@<VM-IP>
e.g.
ssh -J gp-eidfstaff@eidf-gateway.epcc.ed.ac.uk gp-eidfstaff@10.24.5.32

2/attend to any ubuntu maintenance, e.g. update, upgrade/reboot, etc.

3/create yaml batch script to pull and deploy container

4/create temporary file space on VM which can be seen by both the VM and the container.

In Kubernetes:

PV (PersistentVolume): A storage resource in the cluster that provides storage to pods. It’s a piece of storage in the cluster that has been provisioned by an administrator or dynamically provisioned using Storage Classes.

PVC (PersistentVolumeClaim): A request for storage by a user. It specifies the size and access modes (e.g., read/write) needed. PVCs are used to claim a PV, allowing pods to use the storage.

4i/Create a PersistentVolume (PV) and PersistentVolumeClaim (PVC):
Define these in YAML files and apply them using kubectl.

4ii/Mount the PV in Your Deployment:
Ensure your deployment YAML mounts the PV to a directory inside the container, such as /source.

#### stage files on VM to PV (/source) as required (myscript.sh and input file, and source files if re-compiling)

##### Update myscript.sh as required.  Default is 

#!/bin/bash
cp -r /source/* /app/
cd /app
make && ./sharpen


#### Deploy container.  In this example, this will run ./myscript.sh.

#### Retrieve results rm PV.

#### Clean up temporary file space

#### Remove stale containers.


# Appendix

## Running on Cirrus

The commands to make sharpen on Cirrus were as follows

```
module load gcc
module load nvidia/nvhpc
cd src sharpen/src/C_GPU; make clean; make
```

To ensure a near-identical port, the effort of the two module commands were noted.  These results were used to pick the target extant image used above.

```
>module load gcc

set GCC_LEVEL 10.2.0
set GCC_CURPATH /work/y07/shared/cirrus-software/gcc/$GCC_LEVEL
set GCC_MODULEPATH $GCC_CURPATH/modules
prepend-path PATH $GCC_CURPATH/bin
append-path MANPATH $GCC_CURPATH/share/man
prepend-path CPATH $GCC_CURPATH/include
prepend-path LIBRARY_PATH $GCC_CURPATH/lib
prepend-path LIBRARY_PATH $GCC_CURPATH/lib64
prepend-path LD_LIBRARY_PATH $GCC_CURPATH/lib
prepend-path LD_LIBRARY_PATH $GCC_CURPATH/lib64

>module load nvidia/nvhpc

set version 24.5
set nvhome /work/y07/shared/cirrus-software/nvidia/hpcsdk-$version
set target Linux_x86_64

set nvcudaver 12.4
set nvcudadir $nvhome/$target/$version/cuda
set nvcompdir $nvhome/$target/$version/compilers
set nvmathdir $nvhome/$target/$version/math_libs
set nvcommdir $nvhome/$target/$version/comm_libs
set nvompdir $nvcommdir/$nvcudaver/openmpi4/openmpi-4.1.5

setenv NVHPC $nvhome
setenv NVHPC_ROOT $nvhome/$target/$version
setenv CC $nvcompdir/bin/nvc
setenv CXX $nvcompdir/bin/nvc++
setenv FC $nvcompdir/bin/nvfortran
setenv F90 $nvcompdir/bin/nvfortran
setenv F77 $nvcompdir/bin/nvfortran
setenv CPP cpp

prepend-path PATH $nvcudadir/bin
prepend-path PATH $nvcompdir/bin
prepend-path PATH $nvompdir/bin
prepend-path PATH $nvcompdir/extras/qd/bin

prepend-path LD_LIBRARY_PATH $nvcudadir/lib64
prepend-path LD_LIBRARY_PATH $nvcudadir/$nvcudaver/extras/CUPTI/lib64
prepend-path LD_LIBRARY_PATH $nvcompdir/extras/qd/lib
prepend-path LD_LIBRARY_PATH $nvcompdir/lib
prepend-path LD_LIBRARY_PATH $nvmathdir/lib64
prepend-path LD_LIBRARY_PATH $nvompdir/lib
prepend-path LD_LIBRARY_PATH $nvcommdir/nccl/lib
prepend-path LD_LIBRARY_PATH $nvcommdir/nvshmem/lib

prepend-path CPATH $nvmathdir/include
prepend-path CPATH $nvompdir/include
prepend-path CPATH $nvcommdir/nccl/include
prepend-path CPATH $nvcommdir/nvshmem/include
prepend-path CPATH $nvcompdir/extras/qd/include/qd

prepend-path MANPATH $nvcompdir/man

setenv OPAL_PREFIX $nvompdir
```

The output of the build process was also probed:

```
>cd src sharpen/src/C_GPU; make clean; make

[gavin@cirrus-login3 C-GPU]$ make clean
rm -f dosharpen.o dosharpenpixel.o filter.o sharpen.o cio.o utilities.o sharpen core
[gavin@cirrus-login3 C-GPU]$ make clean
rm -f dosharpen.o dosharpenpixel.o filter.o sharpen.o cio.o utilities.o sharpen core
[gavin@cirrus-login3 C-GPU]$ make
nvcc -arch=sm_70 -g -DC_SERIAL_PRACTICAL -dc -c dosharpen.cu
nvcc -arch=sm_70 -g -DC_SERIAL_PRACTICAL -dc -c dosharpenpixel.cu
nvcc -arch=sm_70 -g -DC_SERIAL_PRACTICAL -dc -c filter.cu
nvcc -arch=sm_70 -g -DC_SERIAL_PRACTICAL -dc -c sharpen.cu
nvcc -arch=sm_70 -g -DC_SERIAL_PRACTICAL -dc -c cio.cu
nvcc -arch=sm_70 -g -DC_SERIAL_PRACTICAL -dc -c utilities.cu
nvcc -o sharpen dosharpen.o dosharpenpixel.o filter.o sharpen.o cio.o utilities.o -arch=sm_70 -g -lm
```

The `-arch=sm_70` compile option ensures that the binary produced is compatible with the NVIDIA Volta architecture.

```
[gavin@cirrus-login3 C-GPU]$ grep device *.cu
dosharpen.cu: *  parallelised using CUDA for a GPU device. The CPU reads in the
dosharpen.cu: *  device memory on the GPU. CUDA kernels are launched on the GPU and
dosharpenpixel.cu:__device__
filter.cu:__device__
sharpen.cu: *  parallelised using CUDA for a GPU device. The CPU reads in the
sharpen.cu: *  device memory on the GPU. CUDA kernels are launched on the GPU and
[gavin@cirrus-login3 C-GPU]$ nvcc --version
nvcc: NVIDIA (R) Cuda compiler driver
Copyright (c) 2005-2024 NVIDIA Corporation
Built on Thu_Mar_28_02:18:24_PDT_2024
Cuda compilation tools, release 12.4, V12.4.131
Build cuda_12.4.r12.4/compiler.34097967_0
[gavin@cirrus-login3 C-GPU]$ ldd sharpen
        linux-vdso.so.1 (0x00007ffe11f43000)
        librt.so.1 => /lib64/librt.so.1 (0x00007fc030232000)
        libpthread.so.0 => /lib64/libpthread.so.0 (0x00007fc030012000)
        libdl.so.2 => /lib64/libdl.so.2 (0x00007fc02fe0e000)
        libstdc++.so.6 => /work/y07/shared/cirrus-software/gcc/10.2.0/lib64/libstdc++.so.6 (0x00007fc02fa3b000)
        libm.so.6 => /lib64/libm.so.6 (0x00007fc02f6b9000)
        libgcc_s.so.1 => /work/y07/shared/cirrus-software/gcc/10.2.0/lib64/libgcc_s.so.1 (0x00007fc02f4a1000)
        libc.so.6 => /lib64/libc.so.6 (0x00007fc02f0dc000)
        /lib64/ld-linux-x86-64.so.2 (0x00007fc03043a000)
```


## Scraps


### Logging in to Archer2

```
ssh gavingcf@login.archer2.ac.uk
```

## Python Virtual Environment

Users are required to maintain their own Python library via a so-called Python Virtual Environment, or PVE. Your PVE is created as follows (remembering to replacing y23 with your project code and gavingcf with your own username).

```
module load cray-python
python -m venv --system-site-packages /work/y23/y23/gavingcf/myvenv
source /work/y23/y23/gavingcf/myvenv/bin/activate
python -m pip install -U pip setuptools
python -m pip install -U matplotlib scikit-image[optional] numpy-stl h5py
```
The first pip install line ensures both pip itself and setuptools are both up-to-date.

Then, to deactivate this environment, simply type:

```
deactivate
```

Once installed, you must activate your PVE before use either from the command line or in a batch script, using the two commands:

```
module load cray-python
source /work/y23/y23/gavingcf/myvenv/bin/activate
```


It is a good idea to ensure your PVE and its contents are up-to-date. This can be done by simply running the two install commands above, namely:


```
python -m pip install -U pip setuptools
python -m pip install -U matplotlib scikit-image[optional] numpy-stl h5py
```


And it can then be deactivated as above, using `deactivate`.

Further details regarding installing python packages on Archer2 can be found via [https://docs.archer2.ac.uk/user-guide/python/](https://docs.archer2.ac.uk/user-guide/python/).


## Accessing GeoGhemFoam using centrally-installed modules

words


```
mkdir -p /work/y23/y23/gavingcf/works/GeoChemFoam-5.1/runs
```



### Loading the module for every new terminal window 

To employ the centrally-installed version, and whenever you start a new terminal window or within a batch script, you must employ the following four commands:


```
module load other-software
module load gcfoam/5.1
source $GCFOAM_DIR/etc/bashrc_archer2
```


For ease of use, we recommend setting the following environment variable, replacing the username, gavingcf, and project code, y23, with your own username and project code.


```
export GCFOAM_RUNS=/work/y23/y23/gavingcf/works/GeoChemFoam-5.1/runs
```


You may also wish to employ the following aliases


```
alias run='cd $GCFOAM_RUNS'
alias dir='cd $GCFOAM_DIR'
alias src='cd $GCFOAM_DIR/src'
alias app='cd $GCFOAM_DIR/applications'
alias tut='cd $GCFOAM_DIR/tutorials'
```



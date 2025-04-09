
# Introduction

This document describes how to deploy sharpen on the EIDF GPU Service.

NB In all the examples in this document and in the example batch scripts provided here and in the git repositories, take care to replace my username, `gavingcf`, with your own username, and replace my project code, `y23`, with your own project code.

# For students

## Overview of the GPU Service

The EIDF GPU Service uses nvidia GPUs: 32 H100 80GB GPUs and 223 A100 GPUs, where the latter is in various multi-use and single-use GPU configurations.

It is hosted on multiple HPE Apollo 6500 Gen10 servers, each of which offers 8 GPUs, 1TiB of RAM and 256 CPU cores. Kubernetes is employed its a container management system, and Ceph pools provide storage. 

Users can employ 8 GPUs at most, with access to both MIG-enabled (multi-instance GPU) and full GPUs.

## General GPU application development workflow

The following workflow seeks to replicate the traditional HPC application development workflow.

1. Create and publish a docker image to execute a bash script.  
2. Login into your GPU-enabled VM  
3. Create a YAML batch script to pull and deploy your container image  
4. Create PV and PVC - a temporary file space the VM and your container share between them - using YAML files and apply them using kubectl  
5. Stage files to PV as required  
    i. myscript.sh and input file  
    ii. source files and Makefile if re-compiling  
6. Edits/compilations/test runs/etc  
    i. edit source and Makefile files for the PV  
    ii. edit myscript.sh to reflect work required: `make`, `run`, or `make && run`.  
    iii. create "batch scripts" using YAML files and submit them to run using kubectl   
7. Retrieve results from PV    
8. Clean up PV and any stale containers     


## Sharpen exercise

Here we detail each step in the workflow above using sharpen as the exercise.

If you wish to use an existing container image built for this sharpen exercise, jump to the subsection below entitled "[Login into your GPU-enabled VM](https://github.com/gavinpringle/sharpen/wiki/Running-sharpen-on-EIDF-GPU-Service#login-into-your-gpu-enabled-vm)".

### Create and publish a docker image to execute a bash script.

#### Install docker

First, you must install docker locally on your laptop: https://docs.docker.com/get-started/get-docker/.

Now create an account with docker so you can publish your own images.

#### Create your image

Firstly, 
Here is the suggest docker file to build your container image for the sharpen exercise.   The following text is stored in a file named `docker`.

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

where `./myscript.sh`, can be used to `make`, or `run`, or `make` and then `run`.  (It could also just `sleep` to enable you to ssh into the container, but this would require extra RUN commands to permit ssh access, and introduces security issues.)

`FROM` employs an existing docker container from nvidia.  This one is larger than other images as it includes compilers and libraries to build executables. Compilation _could_ be done in the VM; however, building within the container avoids any probable mismatches between the container environment and the VM environment.

The first `RUN` command ensures the container is up-to-date

The `WORKDIR` command creates a working directory within the container (namely `/app`) and changes directory to `/app`.

The `COPY` command copies all files and directories from the current directory on your host machine (where the Docker build is executed) into the `/app` directory inside the Docker container. This should include the sharpen source code, Makefile, and any other necessary files.

The `RUN` command executes the `make` command when building the container, which uses your Makefile to compile the code and the resultant executable is placed in the `/app` directory.

The `CMD` command specifies the command to run.   It can only be one command.  Here, this one command is your own script which istelf can include multiple commands.

#### Create and publish your docker image.

First, create an docker account where you can publish your images. XXX

Create your sharpen image using XXX

Publish your image using XXX.

### Login into your GPU-enabled VM  

Using ssh from a terminal on your laptop:
```
ssh -J <username>@eidf-gateway.epcc.ed.ac.uk <username>@<VM-IP>
```
e.g.
```
ssh -J gp-eidfstaff@eidf-gateway.epcc.ed.ac.uk gp-eidfstaff@10.24.5.32
```

Now attend to any ubuntu maintenance as required, e.g. update, upgrade, but remember to prepend `apt-get` with `sudo`, e.g.,
```
sudo apt-get update
```


### Create a yaml file to pull and deploy your image  

XXX

```
apiVersion: batch/v1
kind: Job
metadata:
 generateName: jobtest-
 labels:
  kueue.x-k8s.io/queue-name:  eidf114ns-user-queue
spec:
 completions: 1
 template:
  metadata:
   name: job-test
  spec:
   containers:
   - name: cudasample
     image: nvcr.io/nvidia/k8s/cuda-sample:nbody-cuda11.7.1
     args: ["-benchmark", "-numbodies=512000", "-fp64", "-fullscreen"]
     resources:
      requests:
       cpu: 2
       memory: '1Gi'
      limits:
       cpu: 2
       memory: '4Gi'
       nvidia.com/gpu: 1
   restartPolicy: Never
```
### Create PV and PVC: temporary shared file space 

Now we create a file space that can be "seen" by both the VM and the image, namely Kubernetes' PV and PVC.

PV (PersistentVolume): A storage resource in the cluster that provides storage to Kubernetes' "pods". (It’s a piece of storage in the cluster that has been provisioned by the administrator or dynamically provisioned using Storage Classes.)

PVC (PersistentVolumeClaim): A request for storage by a user. It specifies the size and access modes (e.g., read/write) needed. PVCs are used to claim a PV, allowing pods to use the storage.

#### Create a PV and PVC

Define these in YAML files and apply them using kubectl.

XXX

#### Mount the PV in Your Deployment

Ensure your deployment YAML mounts the PV to a directory inside the container, such as `/source`.

XXX

#### Update myscript.sh

Before staging your files to the PVC, remember to update the myscript.sh script.  The default will compile and run the sharpen executable: 

```
#!/bin/bash
cp -r /source/* /app/
cd /app
make && ./sharpen
```

#### Stage files on VM to PV (/source)

Stage files to PV as required. In this example, you must stage myscript.sh and sharpen input file. 

If you wish to alter the source code and re-compile, you must also stage the associated source files and the given Makefile.

#### Deploy image. 

In this example, this will run ./myscript.sh.

YAML FILE XXX

#### Retrieve results from PV    

YAML FILE XXX

#### Clean up PV and any stale containers     

YAML FILE XXX

# For course coordinators

This section describes notes on the process of porting the sharpen exercise from the Cirrus GPUs to EIDF GPUs.

## EIDF Accounts creation

Details of what to ask for when creating accounts for students.

Avoid sharing groups/accounts/GPUs/etc, for security reasons.

### Rapid edit/compile/test cycle

The workflow above is clunky to resubmit each time to compile and run when performing a rapid edit/compile cycle.  As such, first create a new image which permits ssh access, then change myscript.sh and use a `sleep` command.  This will keep the container running and then you can use another terminal to ssh into the container and then edit/compile on the command line.  Note, containers persist until CMD returns or the associated wall clock is reached (5 days default).  NB enabling ssh access comes with its own security issues and is not recommended.

## Choosing the starting image

The student instructions employ the docker image from nvidia, namely `nvidia/cuda:11.8.0-devel-ubuntu20.04`.

Cirrus was used to check correctness porting, where details of the environment and the executable are in the Appendix below. It was found the Cirrus used Gnu v10.2 and Cuda toolkit v12.2.  To use these particular versions, switch the docker image in the example to be `nvidia/cuda:12.2.0-devel-ubuntu22.04`.

NB Nvidia has its own image library outside of the docker library, namely `https://catalog.ngc.nvidia.com/orgs/nvidia/containers/nvhpc/tags` and, at the time of writing, this provides a more up-to-date devel image `nvcr.io/nvidia/nvhpc:25.1-devel-cuda12.6-ubuntu22.04`.  However, to retain the environment of Cirrus used to check for correctness, employ `nvcr.io/nvidia/nvhpc:23.9-devel-cuda12.2-ubuntu22.04`.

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


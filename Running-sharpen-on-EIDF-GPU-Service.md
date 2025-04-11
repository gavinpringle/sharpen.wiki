
# Introduction

This document describes how to deploy sharpen on the EIDF GPU Service.

NB In all the examples in this document, take care to replace my username, `gp-eidfstaff`, with your own username, and replace my project code, `eidf114`, with your own project code.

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
4. Create a persistent volume - a file space the VM and your container share between them - using a PVC YAML files and apply them using kubectl  
5. Stage files to the persistent volume as required  
    i. myscript.sh and input file  
    ii. source files and Makefile if re-compiling  
6. Edits/compilations/test runs/etc  
    i. edit source and Makefile files for the persistent volume
    ii. edit myscript.sh to reflect work required: `make`, `run`, or `make && run`.  
    iii. create "batch scripts" using YAML files and submit them to run using kubectl   
7. Retrieve results from the persistent volume
8. Clean up the persistent and any stale containers     


## Sharpen exercise

Here we detail each step in the workflow above using sharpen as the exercise.

If you wish to use an existing container image built for this sharpen exercise, jump to the subsection below entitled "Login into your GPU-enabled VM".

### Create and publish a docker image to execute a bash script.

#### Install docker

First, you must install docker locally on your laptop: https://docs.docker.com/get-started/get-docker/.

Now create an account with docker so you can publish your own images.

#### Create your image

Firstly, create a folder to hold the files that are required by your docker.  For this exercise, this must include the source file, the makefile, and the input (image) file.

Then create a docker file in this folder. Here is the suggest docker file to build your container image for the sharpen exercise.   The following text is stored in a file named `docker` (no extension).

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

* `FROM` employs an existing docker container from nvidia.  This one is larger than other images as it includes compilers and libraries to build executables. Compilation _could_ be done in the VM; however, building within the container avoids any probable mismatches between the container environment and the VM environment.

* The first `RUN` command ensures the container is up-to-date

* The `WORKDIR` command creates a working directory within the container (namely `/app`) and changes directory to `/app`.

* The `COPY` command copies all files and directories from the current directory on your host machine (where the Docker build is executed) into the `/app` directory inside the Docker container. This should include the sharpen source code, Makefile, and any other necessary files.

* The `RUN` command executes the `make` command when building the container, which uses your Makefile to compile the code and the resultant executable is placed in the `/app` directory.

* The `CMD` command specifies the command to run.   It can only be one command.  Here, this one command is your own script which itself can include multiple commands.

#### Build the Docker image

Navigate to the directory containing your Dockerfile and run the following command, which builds the Docker image and tags it as my-sharpen-app:
```
docker build -t my-sharpen-app.
```

#### Publish your docker image.

Publishing your Docker image involves pushing it to a container registry.  For this example, we shall use the Docker Hub.  To create your own Docker Hub account, visit: https://app.docker.com/signup

Firstly, add a second tag to your image with your repository name.
```
docker tag your-dockerhub-username/my-sharpen-app:latest
```

Secondly use the docker login command to log in to your Docker Hub account, where you will be prompted to enter your Docker Hub username and password.
```
docker login
```

Thirdly, use the docker `push` command to upload your image to the specified repository on Docker Hub.
```
docker push your-dockerhub-username/my-sharpen-app:latest
```

Finally, verify that your image has been successfully pushed by browsing your Docker Hub repository page.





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
Note your the name of your project-namespace, as you will need it later.

### Creating a shared file space 

Our VM and our image do not, by default, share file space; however, we would like to retrieve any output, at the very least.

This shared file space is known as a Kubernetes' Persistent Volume, which is a storage resource in the cluster that provides storage to Kubernetes "pods", where a pod is a set of one or more docker containers (and their storage volumes) that share resources.

To create a persistent volume, we need to make a Persistent Volume Claim (PVC), which specifies the size and access modes (e.g., read/write) needed. NB This storage persists even after the pod has completed or updated.

#### Create a persistent volume via a PVC

A PVC must be submitted to Kubernetes to request the shared storage resources.

Copy the following example PVC into a YAML file named, say, `pvc-spec.yml`.

```
kind: PersistentVolumeClaim
apiVersion: v1
metadata:
 name: my-ceph-pvc
spec:
 accessModes:
  - ReadWriteMany
 resources:
  requests:
   storage: 2Gi
 storageClassName: csi-cephfs-sc
```
and now create the persistent volume, named my-ceph-pvc in this example, via the kubectl command:
```
kubectl -n <project-namespace> create pvc-spec.yml
```
which can be verified or deleted using
```
kubectl -n <project-namespace> get pvc my-ceph-pvc
kubectl -n <project-namespace> delete pvc my-ceph-pvc
```



#### Update myscript.sh

Before staging your files to the PVC, remember to update the myscript.sh script.  The default will compile and run the sharpen executable: 

XXX this is not the default!

```
#!/bin/bash
cp -r /source/* /app/
cd /app
make && ./sharpen
```



### Create a yaml file to pull and deploy your image  

We now create a Kubernetes deployment YAML file. For those with HPC experience, this is akin to creating a batch job script.  This YAML file is called the "pod template".

Create a YAML file, say sharpen.yml, containing the following text, taking care to ensure both your project-namespace is updated, and the image name is correct.

```
apiVersion: batch/v1
kind: Job
metadata:
 generateName: sharpen-job
 labels:
  kueue.x-k8s.io/queue-name:  <project-namespace>-user-queue
spec:
 completions: 1
 template:
  metadata:
   name: my-sharpen
  spec:
   containers:
   - name: my-sharpen-app
     image: your-dockerhub-username/my-sharpen-app:latest
     resources:
      requests:
       cpu: 2
       memory: '1Gi'
      limits:
       cpu: 2
       memory: '4Gi'
       nvidia.com/gpu: 1
   restartPolicy: Never
   volumes:
     - name: volume
       persistentVolumeClaim:
         claimName: my-ceph-pvc
```

#### Deploy image. 

In this example, this will run ./myscript.sh, as set in our docker file via its CMD instruction.
```
kubectl -n <project-namespace> create -f sharpen.yml
```

Running `kubectl -n <project-namespace> get jobs` to display your jobs and their given identifier.

Running `kubectl -n <project-namespace> get pods` to display your running pods along with their given name.

Inspect your job further using the command `kubectl -n <project-namespace> describe job sharpen-job-<identifier>`, updating the job name accordingly.

You can delete your job with `kubectl -n <project-namespace> delete job sharpen-job-<identifier>`, again updating the job name accordingly.

Running `kubectl -n <project-namespace> get pods` to display your running pods along with their given name.

Using your project-namespace, feel free to set-up an alias to save typing:
```
alias mykubectl='kubectl -n project-namespace'
```
then calling kubectl becomes shorter, e.g., `mykubectl create -f sharpen.yml`

#### Retrieve results from your persistent volume

To access the output file from this sharpen example, copy the output.dat file from the persistent volume to your VM.  This is done using the following `kubectl cp` command, remembering to replace the pod name with your pod name, and the job identifier.

```
kubectl -n <project-namespace> cp my-ceph-pvc-job-<identifier>:/mnt/ceph_rbd/output.dat /home/data/output.dat
```


#### Clean up the persistent volume and any stale containers     

```
kubectl -n <project-namespace> delete job my-ceph-pvc-job
kubectl -n <project-namespace> delete pvc my-ceph-pvc
```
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

The student can specify a specific GPU from this list
* nvidia.com/gpu.product: 'NVIDIA-A100-SXM4-80GB'
* nvidia.com/gpu.product: 'NVIDIA-A100-SXM4-40GB'
* nvidia.com/gpu.product: 'NVIDIA-A100-SXM4-40GB-MIG-3g.20gb'
* nvidia.com/gpu.product: 'NVIDIA-A100-SXM4-40GB-MIG-1g.5gb'
* nvidia.com/gpu.product: 'NVIDIA-H100-80GB-HBM3'
by adding the key `nodeSelector` at the bottom of the job submission yaml file, indented to the `restartPolicy` key.
```
      nodeSelector:
        nvidia.com/gpu.product: NVIDIA-A100-SXM4-40GB-MIG-1g.5gb
```
## Alias 

Repeatedly typing `-n project-namespace` is a pain, but the workaround currently suggested by the user guide is fiddly and involves sudo editing the kubernetes/config file. As such, we suggest students use an alias: 
```
alias mykubectl='kubectl -n project-namespace'
```
then calling kubectl becomes shorter, e.g., `mykubectl create -f sharpen.yml`.

## Staging data to the PV
```
kubectl -n <project-namespace> cp /home/data/test_data.csv my-ceph-pvc-job-<identifier>:/mnt/ceph_rbd
```

For this sharpen example, if the students wish to edit the source code, remake the executable, update myscript.sh, and/or change the input file, they must copy (kubectl cp) the relevant files to the PV.  However, to move the files you need the job id and the pod name, which is not known until the job is submitted.  This issue is being investigated.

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


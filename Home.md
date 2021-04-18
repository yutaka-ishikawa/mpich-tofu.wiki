# An Overview
MPICH-tofu is an MPI library based on the MPICH implementation, that utilizes the Tofu-D interconnect on Fugaku. It has been developed in the FS2020 project.
MPICH-tofu has been tested using gnu gcc and Fujitsu cross and native compilers.
The current Spack provides only Fujitsu native compiler. That is, the users must use a Fugaku.
Unfortunately, we found that it has a bug recently. Please wait for fixing this version.
The gcc version has been working.

# Limitations
It has been tested up to 65,536 processes.
The basic communications, point-to-point and collective operations, have been tested.

# How to Use
## Environment Setting
### single thread
    . /vol0004/apps/oss/spack/share/spack/setup-env.sh
     spack load mpich-tofu%fj

## Compiler
    mpicc, mpic++, mpif77, mpif90
### multiple thread
    . /vol0004/apps/oss/spack/share/spack/setup-env.sh
    spack load mpich-tofu%fj


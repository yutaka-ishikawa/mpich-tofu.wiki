# An Overview
MPICH-tofu is an MPI library based on the MPICH implementation, that utilizes the Tofu-D interconnect on Fugaku. It has been developed in the FS2020 project.
MPICH-tofu has been tested mainly using gnu gcc.
The current Spack provides only binariles built by gnu gcc compiler. That is, MPI applications may be compiled by gnu gcc compiler, not a Fujitsu compiler.
Unfortunately, we recently found that MPICH libraries built by Fujitsu compilers have a bug. Please wait for fixing this issue for using Fujitsu compilers.

# Limitations
It has been tested up to 65,536 processes.
The basic communications, point-to-point and collective operations, have been tested.
MPI-IO is not supported.

# How to Use
## Environment Setting
Please include the following commands on your .bashrc
### For single thread
    . /vol0004/apps/oss/spack/share/spack/setup-env.sh
     spack load mpich-tofu%gcc ~mt

### For multiple thread
    . /vol0004/apps/oss/spack/share/spack/setup-env.sh
    spack load mpich-tofu%gcc +mt
## Compilers
Spack cannot build a cross compiling environment, i.e., on a login node, in other words, you must login a compute node to use such a tool.
However, __mpicc__ for C and __mpic++__ for C++ compilers are available in a login node with additional shell environment variables.
Please include the following command in your .bashrc

    MPICH_CC=/opt/FJSVxos/devkit/aarch64/bin/aarch64-linux-gnu-gcc
    MPICH_CXX=/opt/FJSVxos/devkit/aarch64/bin/aarch64-linux-gnu-g++

## An example of batch script
    export MPICH_HOME=`which mpich_exec | sed -e "s/bin\/mpich_exec//"`
    export UTF_BG_LOAD=1
    mpich_exec ./a.out

## Runtime options
Several runtime options are shown using the following options:

    export MPIR_CVAR_CH4_OFI_CAPABILITY_SETS_DEBUG=1
    export MPICH_TOFU_SHOW_PARAMS=1

MPICH-Tofu implements two methods of receiver's message buffer allocation, called Reserved and Chained.
The Reserved method is faster than the Chained method, but the number of peers is limited to 127 processes.
If the application's communication patterns are neighbor's communication and collective communications, whose degree of peers is smaller than 127, the Reserved method works. If not, please specify the following option:

    export UTF_TRANSMODE=0          # Chained mode

MPICH implements two types of communication methods, called Active Message and Tagged Message.
Active and Tagged Messages are realized using libfabric message features, fi_msg (Message Queue) and fi_tagged (Tagged Message Queue), respectively. The user may select it at the run-time option. The default method is Active Message (It is slower but much robust than Tagged Message, currently). The following run-time option enables Tagged Message method:

    export MPIR_CVAR_CH4_OFI_ENABLE_TAGGED=1 

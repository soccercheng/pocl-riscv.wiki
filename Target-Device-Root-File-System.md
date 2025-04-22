Please follow the instruction in the following sections to parepare and install target device rootfs for x-build POCL on X86-64 host. The current target device for verification is banana-pi-f3 with Bianbu 2.1 (Codename: noble).

## Prepare rootfs on target device

The following packages must be installed on target device before you can deploy target device rootfs on development machine for cross build. 

```
# Install required packages
$ sudo apt install build-essential
$ sudo apt install zlib1g zlib1g-dev libtinfo-dev libncurses-dev libhwloc-dev
$ sudo apt install clinfo dialog libxml2-dev 
$ sudo apt-get install ocl-icd-libopencl1 ocl-icd-dev ocl-icd-opencl-dev opencl-headers
$ sudo apt-get install libopencv-core-dev
$ sudo apt install libopencv-dnn-dev libblas-dev
$ sudo apt-get install libzstd-dev

# Install the native LLVm compiler under /usr/local
$ cd /usr/local
$ tar -xvf <Build-LLVM-Native-Compiler-for-Risc>.tar

# TAR roofs
$ cd /
$ tar -cvf ~/banana-pi-f3-root.tar /usr/include /usr/lib /usr/share /usr/local
```

## Install rootfs on X86-64 host

```
$ cd ${PRJ_BASE_DIR}/banana-pi-f3-root

# get LLV native compiler from build machine
# Untar rootfs under banana-pi-f3-root
$ tar -xvf ../banana-pi-f3-root.tar

##
# Optional
#
$ sudo mv /usr/local/llvm_${LLVM_VERSION}_riscv_${BUILD_TYPE}/bin/llvm-config.orig \
      /usr/local/llvm_${LLVM_VERSION}_riscv_${BUILD_TYPE}/bin/llvm-config

$ ln -s ./usr/lib ./lib

$ cd usr/lib/riscv64-linux-gnu
$ rm liblapack.so.3
$ rm libblas.so.3
$ ln -s ./lapack/liblapack.so.3 ./liblapack.so.3
$ ln -s ./blas/libblas.so.3   ./libblas.so.3
```
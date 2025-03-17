You can x-build pocl for your target device by following the instructions below.

```
# change directory to ${PRJ_BASE_DIR}
$ cd ${PRJ_BASE_DIR}

# Environment Setup
$ source itri-tools/envsetup_pocl_build.sh

# Retrieve pocl-riscv code base
$ cd pocl
$ git clone git@github.com:soccercheng/pocl-riscv.git

$ cd pocl/pocl-riscv (${POCL_SRC})
$ mkdir build.banana-pi-f3
$ cd build.banana-pi-f3
$ cp ../../itri-tools/ToolchainRISCV.cmake .

#
# the following ISA is for banana-pi-f3, you could find the right ISA of your target device by 'cat /proc/cpuinfo'
#
export  RISCV_ISA=rv64imafdcv_zicbom_zicboz_zicntr_zicond_zicsr_zifencei_zihintpause_zihpm_zfh_zba_zbb_zbc_zbs_zkt_zvfh_zvkt_sscofpmf_sstc_svinval_svnapot_svpbmt

$ cmake -S .. -B . -G "Unix Makefiles"                   \
    -DHOST_DEVICE_BUILD_HASH=riscv64-unknown-linux-gnu   \
    -DHOST_CPU_SUPPORTS_DOUBLE=1                         \
    -DEXTRA_HOST_LLC_FLAGS="--march=${RISCV_ISA}"        \
    \
    -DENABLE_LLVM=1                                      \
    -DSTATIC_LLVM=ON                                     \
    -DLLC_HOST_CPU=generic-rv64                          \
    -DLLC_HOST_CUSTOM_CPU=spacemit_k1                    \
    -DHOST_CPU_TARGET_ABI=lp64d                          \
    -DCLANG_MARCH_FLAG=${RISCV_ISA}                      \
    -DCMAKE_TOOLCHAIN_FILE=./ToolchainRISCV.cmake        \
    -DENABLE_SLEEF=ON                                    \
    -DKERNELLIB_HOST_CPU_VARIANTS=generic-rv64           \
    -DLLC_TRIPLE=riscv64-unknown-linux-gnu               \
    -DLLVM_HOST_TARGET=riscv64-unknown-linux-gnu         \
    -DCMAKE_PREFIX_PATH=${LLVM_NATIVE_HOME}              \
    -DLLVM_BINDIR=${LLVM_CROSS_HOME}/bin                 \
    \
    -DENABLE_ICD=ON                   \
    -DENABLE_LOADABLE_DRIVERS=ON      \
    -DENABLE_POCL_FLOAT_CONVERSION=ON \
    -DPOCL_DEBUG_MESSAGES=ON          \
    -DENABLE_POCL_BUILDING=ON         \
    -DINSTALL_OPENCL_HEADERS=ON       \
    \
    -DCMAKE_BUILD_TYPE=Debug          \
    -DCMAKE_INSTALL_PREFIX=${HOME}/local/pocl-riscv

# Build
$ make -j $(nproc)

# install (to ${HOME}/local/pocl-riscv)
$ make install
```

## itri-tools/ToolchainRISCV.cmake

```
# This is an example Toolchain file to cross-compile for ARM/MIPS/other
# boards from x86_64. Copy & modify. Skip 4-8 if using LLVM less build
#
# x86_64 = "build"
# ARM/MIPS/other board = "host" or "board"
#
# Steps:
# (note: hwloc is now optional)
# 1) on build system, install g++ and gcc cross-compilers
#    (apt install gcc-arm-linux-gnueabihf g++-arm-linux-gnueabihf)
# 2) On the board, install ocl-icd and libhwloc (optional) + their development headers
# 3) copy the entire root filesystem of the board somewhere to the build system,
#    then set CMAKE_FIND_ROOT_PATH below to this path
# 4) Build clang and llvm for the build system and install them. ($BUILD_PREFIX)
# 5) Build clang and llvm for the host and install them. ($HOST_PREFIX)
# 6) copy llvm-config from build to host. (cp $BUILD_PREFIX/bin/llvm-config $HOST_PREFIX/bin/llvm-config)
# 7) Install pkg-config for build
# 8) Install hwloc, ocl-icd for host and set `PKG_CONFIG_PATH` env variable to the paths
#    eg: export PKG_CONFIG_PATH=/path/to/hwloc/prefix/lib/pkgconfig:/path/to/opencl/prefix/lib/pkgconfig
# 9) run cmake like this:
#          cmake -DHOST_DEVICE_BUILD_HASH=<SOME_HASH> (see below)
#           -DENABLE_LLVM=<0 if LLVM-less, 1 if with LLVM>
#           -DCMAKE_TOOLCHAIN_FILE=<path-to-this-file>
#           -DCMAKE_PREFIX_PATH=$HOST_PREFIX
#           -DLLC_TRIPLE=<your-triple (e.g.arm-gnueabihf-linux-gnu)
#           -DLLVM_HOST_TARGET=<your-triple (e.g.arm-gnueabihf-linux-gnu)
#           -DLLC_HOST_CPU=<your-cpu (e.g. armv7a)>
#           -DLLVM_BINDIR=$BUILD_PREFIX/bin
#           <path-to-pocl-source>
#
# ... where SOME_HASH is a string that can be set to anything;
# when loading OpenCL program binaries, PoCL uses it to check
# that the PoCL which built the binary is compatible with the
# PoCL that's loading the binary.

SET(CMAKE_CROSSCOMPILING TRUE)
SET(CMAKE_SYSTEM_NAME Linux)
SET(CMAKE_SYSTEM_PROCESSOR riscv64)

# specify the cross compiler
SET(CMAKE_C_COMPILER   /usr/bin/riscv64-linux-gnu-gcc-14)
SET(CMAKE_CXX_COMPILER /usr/bin/riscv64-linux-gnu-g++-14)

##SET(CMAKE_C_FLAGS "-march=rv64imafdcvzicsr_zvl256b_zifencei -mabi=lp64d")
##SET(CMAKE_CXX_FLAGS "-march=rv64imafdcvzicsr_zvl256b_zifencei -mabi=lp64d")
#SET(CMAKE_C_FLAGS "-march=rv64imafdcv_zicsr_zifencei_zihintpause_zba_zbb_zbc_zbs")
#SET(CMAKE_CXX_FLAGS "-march=rv64imafdcv_zicsr_zifencei_zihintpause_zba_zbb_zbc_zbs")
SET(CMAKE_C_FLAGS "-march=rv64imafdcv_zicbom_zicboz_zicntr_zicond_zicsr_zifencei_zihintpause_zihpm_zfh_zba_zbb_zbc_zbs_zkt_zvfh_zvkt_sscofpmf_sstc_svinval_svnapot_svpbmt -mabi=lp64d")
SET(CMAKE_CXX_FLAGS "-march=rv64imafdcv_zicbom_zicboz_zicntr_zicond_zicsr_zifencei_zihintpause_zihpm_zfh_zba_zbb_zbc_zbs_zkt_zvfh_zvkt_sscofpmf_sstc_svinval_svnapot_svpbmt -mabi=lp64d")

# should work, but does not yet. Instead set FIND_ROOT below
set(CMAKE_SYSROOT $ENV{TOP_DIR}/banana-pi-f3-root)
# where is the target environment
SET(CMAKE_FIND_ROOT_PATH $ENV{TOP_DIR}/banana-pi-f3-root)
# where to find libraries in target environment
SET(CMAKE_LIBRARY_PATH $ENV{TOP_DIR}/banana-pi-f3-root/lib)

set(ENV{PKG_CONFIG_DIR} "")
set(ENV{PKG_CONFIG_LIBDIR} "${CMAKE_SYSROOT}/usr/lib/pkgconfig:${CMAKE_SYSROOT}/usr/share/pkgconfig:${CMAKE_SYSROOT}/usr/lib/riscv64-linux-gnu/pkgconfig")
set(ENV{PKG_CONFIG_SYSROOT_DIR} ${CMAKE_SYSROOT})

# search for programs in the build host directories
SET(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
# for libraries and headers in the target directories
set(CMAKE_FIND_ROOT_PATH_MODE_PACKAGE ONLY)
SET(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
SET(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)
#SET(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY BOTH)
#SET(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE BOTH)
```
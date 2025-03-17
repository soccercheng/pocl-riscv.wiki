# Prerequisite
## POCL Directory Structure

Please follow the instructions below to constructure the necessary directure for building OpenCL conformance test for POCL.

```
$ mkdir ${PRJ_BASE_DIR}/pocl/pocl-test
$ mkdir ${PRJ_BASE_DIR}/pocl/pocl-test/src
$ mkdir ${PRJ_BASE_DIR}/pocl/pocl-test/build

${PRJ_BASE_DIR}
    ├── pocl
          ├── pocl-riscv  ${POCL_SRC}
          └── pocl-test   ${POCL_TEST}
                ├── src
                └── build
```

# X‐Build Conformance Test on Build Machine

You can x-build pocl for your target device by following the instructions below.

```
# change directory to ${PRJ_BASE_DIR}
$ cd ${PRJ_BASE_DIR}

# Environment Setup
$ source itri-tools/envsetup_pocl_build.sh

$ cd pocl/pocl-riscv (${POCL_SRC})
$ mkdir build.conformance
$ cd build.conformance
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
    -DENABLE_SPIRV=OFF                \
    -DENABLE_ICD=ON                   \
    -DENABLE_LOADABLE_DRIVERS=ON      \
    -DENABLE_POCL_FLOAT_CONVERSION=ON \
    -DPOCL_DEBUG_MESSAGES=ON          \
    -DENABLE_POCL_BUILDING=ON         \
    -DINSTALL_OPENCL_HEADERS=ON       \
    \
    -DENABLE_EXAMPLES=ON                                   \
    -DENABLE_CONFORMANCE=ON -DEXAMPLES_USE_GIT_MASTER=ON   \
    -DENABLE_TESTSUITES=conformance                        \
    -DTESTSUITE_SOURCE_BASEDIR=${POCL_TEST}/src            \
    -DTESTSUITE_BASEDIR=${POCL_TEST}/build                 \
    \
    -DCMAKE_BUILD_TYPE=Debug                               \
    -DCMAKE_INSTALL_PREFIX=/home/sting/local/pocl-riscv

$ make -j $(nproc)
$ make install

$ make -j $(nproc) conformance

```

# Running Test on Target Device

You can run conformance test cases on target device by following the instruction below.

```
# change directory to ${HOME}/<DEVICE_PRJ_BASE_DIR>
$ cd ${HOME}/<DEVICE_PRJ_BASE_DIR>

# Environment Setup
$ source itri-tools/envsetup_pocl_run.sh

# Clear cache if necessay
$ rm -r -f ${HOME}/.cache/pocl/kcache

#
# test, log can be found: build.conformance/examples/conformance/Testing/Temporary/LastTest.log.tmp 
#
$ cd ${POCL_SRC}/build.conformance/examples/conformance
$ cd ${HOME}/<DEVICE_PRJ_BASE_DIR>/pocl/pocl-riscv/build.conformance

# fastest, takes approx 10-30 minutes on current (desktop) hardware
#     use ctest -j <jobs>, --parallel <jobs>
#         to run the tests in parallel using the given number of jobs.
$ ctest -L conformance_suite_micro_main
```

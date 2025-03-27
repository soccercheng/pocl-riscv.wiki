## itri-tools/envsetup_pocl_build.sh

```
#!/bin/bash

# Absolute path to this script, e.g.  source envsetup.sh
SCRIPT="${BASH_SOURCE[0]}"
SCRIPT=$(realpath -q "${SCRIPT}")

#export LLVM_VERSION=18.x
#export LLVM_VERSION=19.x
export LLVM_VERSION=20.x
export LLVM_CROSS_HOME=/usr/local/llvm_${LLVM_VERSION}_cross.riscv_RelWithDebInfo
export LLVM_NATIVE_HOME=/usr/local/llvm_${LLVM_VERSION}_riscv_RelWithDebInfo

# Absolute path this script is in, thus /home/user/bin
export TOOLS_BASE_DIR=$(dirname "$SCRIPT")
export PRJ_BASE_DIR=$(realpath -q "${TOOLS_BASE_DIR=}/..")
export TOP_DIR=${PRJ_BASE_DIR}
export POCL_SRC=${PRJ_BASE_DIR}/pocl/pocl-riscv
export POCL_TEST=${PRJ_BASE_DIR}/pocl/pocl-test

export LLVM_HOME=${LLVM_CROSS_HOME}
export PATH=${LLVM_HOME}/bin:/usr/bin:/usr/sbin:/sbin:/bin
```

## itri-tools/envsetup_pocl_run.sh

```
#!/bin/bash

# Absolute path to this script, e.g.  source envsetup.sh
SCRIPT="${BASH_SOURCE[0]}"
SCRIPT=$(realpath -q "${SCRIPT}")

# Absolute path this script is in, thus /home/user/bin
export TOOLS_BASE_DIR=$(dirname "$SCRIPT")
export PRJ_BASE_DIR=$(realpath -q "${TOOLS_BASE_DIR=}/..")
export TOP_DIR=${PRJ_BASE_DIR}

#export LLVM_VERSION=18.x
#export LLVM_VERSION=19.x
export LLVM_VERSION=20.x
export LLVM_HOME=/usr/local2/llvm_${LLVM_VERSION}_riscv_RelWithDebInfo
export POCL_HOME=${HOME}/local/pocl-riscv
export POCL_PATH_CLANG=${LLVM_HOME}/bin/clang
export POCL_PATH_LLVM_OPT=${LLVM_HOME}/bin/opt
export POCL_PATH_LLVM_LLC=${LLVM_HOME}/bin/llc

# User specific environment and startup programs
_PATH_=.:${LLVM_HOME}/bin:${POCL_HOME}/bin
_PATH_=${_PATH_}:/usr/local/bin:~/local/bin:~/.local/bin
export PATH=${_PATH_}:${PATH}

export LD_LIBRARY_PATH=${POCL_HOME}/lib:${LD_LIBRARY_PATH}

# ICL --> POCL
export OCL_ICD_VENDORS=${POCL_HOME}/etc/OpenCL/vendors/

#
# pocl
#
# pock debug (pocl/lib/CL/pocl_debug.c
export POCL_BUILDING=0
export POCL_DEBUG="general,warn,err,almaif,mmap,llvm,memory"
export POCL_DEVICES="cpu"
export POCL_CPU_MAX_CU_COUNT=6
export POCL_LEAVE_KERNEL_COMPILER_TEMP_FILES=1
```
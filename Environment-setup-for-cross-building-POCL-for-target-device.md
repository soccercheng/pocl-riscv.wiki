## envsetup_pocl_build.sh
```
#!/bin/bash

# Absolute path to this script, e.g.  source envsetup.sh
SCRIPT="${BASH_SOURCE[0]}"
SCRIPT=$(realpath -q "${SCRIPT}")

export LLVM_CROSS_HOME=/usr/local/llvm_20.x_cross.riscv_RelWithDebInfo
export LLVM_NATIVE_HOME=/usr/local/llvm_20.x_riscv_RelWithDebInfo

# Absolute path this script is in, thus /home/user/bin
export TOOLS_BASE_DIR=$(dirname "$SCRIPT")
export PRJ_BASE_DIR=$(realpath -q "${TOOLS_BASE_DIR=}/..")
export TOP_DIR=${PRJ_BASE_DIR}
export POCL_SRC=${PRJ_BASE_DIR}/pocl/pocl-riscv
export POCL_TEST=${PRJ_BASE_DIR}/pocl/pocl-test

export LLVM_HOME=${LLVM_CROSS_HOME}
export PATH=${LLVM_HOME}/bin:/usr/bin:/usr/sbin:/sbin:/bin
```
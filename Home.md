# Project Directory Structure
```
${PRJ_BASE_DIR}
    ├── itri-tools  ${TOOLS_BASE_DIR}
          ├── envsetup_pocl_build.sh
          └── envsetup_pocl_run.sh
    ├── llvm
          ├── build_20.x_cross.riscv_RelWithDebInfo
          ├── build_20.x_riscv_RelWithDebInfo
          └── llvm-project  ${LLVM_SRC}
    ├── pocl
          ├── pocl-riscv  ${POCL_SRC}
          └── pocl-test   ${POCL_TEST}
    └── banana-pi-f3-root (target device root file system)
```

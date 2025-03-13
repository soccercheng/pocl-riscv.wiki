# Project Directory Structure (on development machine)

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

# Target Device

The current target device for verification is banana-pi-f3 with Bianbu 2.1 (Codename: noble), please follow the instructions below to get it ready for running pocl.
 
* [Build LLVm native compiler for target device](https://github.com/soccercheng/pocl-riscv/wiki/Build-LLVM-(Cross)-Compiler-for-Risc%E2%80%90V#build-llvm-native-compiler-for-risc-v)
* Install LLVM native compiler under /usr/local
* [Install required software packages](https://github.com/soccercheng/pocl-riscv/wiki/Target-Device-Root-File-System#prepare-rootfs-on-target-device)
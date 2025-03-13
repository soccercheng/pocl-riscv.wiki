# Project Directory Structure (on development machine)

```
${PRJ_BASE_DIR}
    ├── itri-tools  ${TOOLS_BASE_DIR}
          ├── envsetup_pocl_build.sh
          ├── envsetup_pocl_run.sh
          └── ToolchainRISCV.cmake
    ├── llvm
          ├── build_20.x_cross.riscv_RelWithDebInfo
          ├── build_20.x_riscv_RelWithDebInfo
          └── llvm-project  ${LLVM_SRC}
    ├── pocl
          ├── pocl-riscv  ${POCL_SRC}
          └── pocl-test   ${POCL_TEST}
    └── banana-pi-f3-root (target device root file system)
```

# Build Machine

The current build machine for verification is X86-64 with Ubuntu 22.04/24.04, please follow the instructions below to get it ready for x-building pocl.

* Put [envsetup_pocl_build.sh](https://github.com/soccercheng/pocl-riscv/wiki/Environment-setup-for-cross-building-POCL-for-target-device#itri-toolsenvsetup_pocl_buildsh), [envsetup_pocl_run.sh](https://github.com/soccercheng/pocl-riscv/wiki/Environment-setup-for-cross-building-POCL-for-target-device#itri-toolsenvsetup_pocl_runsh) and [ToolchainRISCV.cmake](https://github.com/soccercheng/pocl-riscv/wiki/X%E2%80%90Build-Pocl-on-Build-Machine#itri-toolstoolchainriscvcmake) under ${PRJ_BASE_DIR}/itri-tools
* [Build LLVM corss compiler](https://github.com/soccercheng/pocl-riscv/wiki/Build-LLVM-(Cross)-Compiler-for-Risc%E2%80%90V#build-llvm-cross-compiler-for-risc-v)
* [Install target device rootfs](https://github.com/soccercheng/pocl-riscv/wiki/Target-Device-Root-File-System#install-rootfs-on-x86-64-host) under ${PRJ_BASE_DIR}/banana-pi-f3-root
* [X‐Build Pocl on Build Machine](https://github.com/soccercheng/pocl-riscv/wiki/X%E2%80%90Build-Pocl-on-Build-Machine)

# Target Device

The current target device for verification is banana-pi-f3 with Bianbu 2.1 (Codename: noble), please follow the instructions below to get it ready for running pocl.
 
* [Build LLVm native compiler for target device](https://github.com/soccercheng/pocl-riscv/wiki/Build-LLVM-(Cross)-Compiler-for-Risc%E2%80%90V#build-llvm-native-compiler-for-risc-v)
* Install LLVM native compiler under /usr/local
* [Install required software packages](https://github.com/soccercheng/pocl-riscv/wiki/Target-Device-Root-File-System#prepare-rootfs-on-target-device)

## Target Device Directory Structure

The following table depicts the prefered directory structure on target device, for easier management, you can NFS mount ${HOME}/<DEVICE_PRJ_BASE_DIR> of target device to ${PRJ_BASE_DIR} of build machine.

```
/
 ├── user/local
      └── llvm_${LLVM_VERSION}_riscv_${BUILD_TYPE}
 ├── ${HOME}
      ├── local
            └── pocl-riscv (pocl installation, x-built on build machine)
      └── <DEVICE_PRJ_BASE_DIR>   (NFS mount to ${PRJ_BASE_DIR} of build machine)
            ├── itri-tools  ${TOOLS_BASE_DIR}
                  ├── envsetup_pocl_build.sh
                  ├── envsetup_pocl_run.sh
                  └── ToolchainRISCV.cmake
            └── pocl
                  ├── pocl-riscv  ${POCL_SRC}
                  └── pocl-test   ${POCL_TEST}
```
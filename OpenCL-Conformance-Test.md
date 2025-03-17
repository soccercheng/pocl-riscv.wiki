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
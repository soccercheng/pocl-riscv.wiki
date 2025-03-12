Please follow the instruction in the following sections to parepare and install target device rootfs for x-build POCL on X86-64 host.

## Prepare rootfs on target device
sdfhsf
## Install rootfs on X86-64 host

```
$ cd ${PRJ_BASE_DIR}/banana-pi-f3-root

# Untar rootfs under banana-pi-f3-root
$ tar -xvf ../banana-pi-f3-root.tar

$ ln -s ./usr/lib ./lib

$ cd usr/lib/riscv64-linux-gnu
$ rm liblapack.so.3
$ rm libblas.so.3
$ ln -s ./lapack/liblapack.so.3 ./liblapack.so.3
$ ln -s ./blas/libblas.so.3   ./libblas.so.3
```
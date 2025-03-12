

```
$ cd banana-pi-f3-root

# Untar rootfs under banana-pi-f3-root
$ tar -xvf ../banana-pi-f3-root.tar

$ cd usr/lib/riscv64-linux-gnu
$ rm liblapack.so.3
$ rm libblas.so.3
$ ln -s ./lapack/liblapack.so.3 ./liblapack.so.3
$ ln -s ./blas/libblas.so.3   ./libblas.so.3
```
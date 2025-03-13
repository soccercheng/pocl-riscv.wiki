You can running pocl examples on your target device by following the instructions below.

```
# change directory to ${HOME}/<DEVICE_PRJ_BASE_DIR>
$ cd ${HOME}/<DEVICE_PRJ_BASE_DIR>

# Environment Setup
$ source itri-tools/envsetup_pocl_run.sh

# Clear cache if necessay
$ rm -r -f ${HOME}/.cache/pocl/kcache

# Running pocl examples
$ cd ${HOME}/<DEVICE_PRJ_BASE_DIR>/pocl/pocl-riscv/build.banana-pi-BPI-F3
$ ./examples/vecadd/vecadd

$ ./examples/matadd/matadd
```
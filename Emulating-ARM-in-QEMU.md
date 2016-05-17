Raspberry Pi 1 (armv6)
----------------------

Use `arm1176` cpu to emulate armv6.

If you are using `arm-bcm270` toolchain, as described [here](https://github.com/roc-project/roc/wiki/Building-%28cross-compile%29#raspberry-pi-1-armv6):

```
$ LIBS="${TOOLCHAIN_DIR}/arm-bcm2708/arm-bcm2708-linux-gnueabi/arm-bcm2708-linux-gnueabi/sysroot/lib"
$ LD_LIBRARY_PATH="${LIBS}" qemu-arm -L "${LIBS}" -cpu arm1176 \
    ./bin/arm-bcm2708hardfp-linux-gnueabi/roc-test-core
```

Raspberry Pi 2 (armv7)
----------------------

Use `cortex-a15` cpu to emulate armv7.

If you are using `linaro` toolchain, as described [here](https://github.com/roc-project/roc/wiki/Building-%28cross-compile%29#raspberry-pi-2-banana-pi-orange-pi-armv7):

```
$ LIBS="${TOOLCHAIN_DIR}/arm-linux-gnueabihf/libc/lib"
$ LD_LIBRARY_PATH="${LIBS}" qemu-arm -L "${LIBS}" -cpu cortex-a15 \
    ./bin/arm-linux-gnueabihf/roc-test-core
```
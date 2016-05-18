### Raspberry Pi 1 (armv6)

Use `arm1176` cpu to emulate armv6, e.g.:

```
$ LD_LIBRARY_PATH="${TOOLCHAIN_SYSROOT}/lib" \
   qemu-arm -L "${TOOLCHAIN_SYSROOT}" -cpu arm1176 ./executable
```

If you're [using](https://github.com/roc-project/roc/wiki/Building-%28cross-compile%29#raspberry-pi-1-armv6) `rocproject/cross-raspberry` Docker image for cross-compiling, you can also use it to run QEMU:

```
$ docker run -ti --rm -u "${UID}" -v "${PWD}:${PWD}" -w "${PWD}" \
  rocproject/cross-raspberry \
  bash -c '
    TOOLCHAIN="arm-bcm2708hardfp-linux-gnueabi"; \
    SYSROOT="/opt/toolchains/${TOOLCHAIN}/${TOOLCHAIN}"; \
    CPU="arm1176"; \
    LD_LIBRARY_PATH="${SYSROOT}/lib" qemu-arm -L "${SYSROOT}" -cpu "${CPU}" \
      ./executable'
```

### Raspberry Pi 2 (armv7)

Use `cortex-a15` cpu to emulate armv7, e.g.:

```
$ LD_LIBRARY_PATH="${TOOLCHAIN_SYSROOT}/lib" \
   qemu-arm -L "${TOOLCHAIN_SYSROOT}" -cpu cortex-a15 ./executable
```

If you're [using](https://github.com/roc-project/roc/wiki/Building-%28cross-compile%29#raspberry-pi-2-banana-pi-orange-pi-armv7) `rocproject/cross-linaro` Docker image for cross-compiling, you can also use it to run QEMU:

```
$ docker run -ti --rm -u "${UID}" -v "${PWD}:${PWD}" -w "${PWD}" \
  rocproject/cross-linaro \
  bash -c '
    TOOLCHAIN="arm-linux-gnueabihf"; \
    SYSROOT="/opt/toolchains/${TOOLCHAIN}/${TOOLCHAIN}"; \
    CPU="cortex-a15"; \
    LD_LIBRARY_PATH="${SYSROOT}/lib" qemu-arm -L "${SYSROOT}" -cpu "${CPU}" \
      ./executable'
```
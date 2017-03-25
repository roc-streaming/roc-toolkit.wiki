### Raspberry Pi 1 (armv6)

Use `arm1176` cpu to emulate armv6, e.g.:

```
$ my_toolchain=name
$ my_sysroot_dir=~/work/toolchain/sysroot
$ my_roc_dir=~/work/roc

$ cd "${my_roc_dir}"
$ LD_LIBRARY_PATH="${my_sysroot_dir}/lib:${my_roc_dir}/3rdparty/${my_toolchain}/lib" \
   qemu-arm -L "${my_sysroot_dir}" -cpu arm1176 \
     "./bin/${my_toolchain}/my-executable"
```

If you're [using](https://github.com/roc-project/roc/wiki/Building-%28cross-compile%29#raspberry-pi-1-armv6) `rocproject/cross-raspberry` Docker image for cross-compiling, you can also use it to run QEMU:

```
$ cd ~/work/roc
$ docker run -ti --rm -u "${UID}" -v "${PWD}:${PWD}" -w "${PWD}" \
  rocproject/cross-raspberry \
  bash -c '
    TOOLCHAIN="arm-bcm2708hardfp-linux-gnueabi"; \
    SYSROOT="/opt/toolchains/${TOOLCHAIN}/${TOOLCHAIN}"; \
    CPU="arm1176"; \
    LD_LIBRARY_PATH="${SYSROOT}/lib:${PWD}/3rdparty/${TOOLCHAIN}/lib" \
      qemu-arm -L "${SYSROOT}" -cpu "${CPU}" \
        ./bin/${TOOLCHAIN}/my-executable'
```

### Raspberry Pi 2 (armv7)

Use `cortex-a15` cpu to emulate armv7, e.g.:

```
$ my_toolchain=name
$ my_sysroot_dir=~/work/toolchain/sysroot
$ my_roc_dir=~/work/roc

$ cd "${my_roc_dir}"
$ LD_LIBRARY_PATH="${my_sysroot_dir}/lib:${my_roc_dir}/3rdparty/${my_toolchain}/lib" \
   qemu-arm -L "${my_sysroot_dir}" -cpu cortex-a15 \
     "./bin/${my_toolchain}/my-executable"
```

If you're [using](https://github.com/roc-project/roc/wiki/Building-%28cross-compile%29#raspberry-pi-2-banana-pi-orange-pi-armv7) `rocproject/cross-linaro` Docker image for cross-compiling, you can also use it to run QEMU:

```
$ cd ~/work/roc
$ docker run -ti --rm -u "${UID}" -v "${PWD}:${PWD}" -w "${PWD}" \
  rocproject/cross-linaro \
  bash -c '
    TOOLCHAIN="arm-linux-gnueabihf"; \
    SYSROOT="/opt/toolchains/${TOOLCHAIN}/${TOOLCHAIN}"; \
    CPU="cortex-a15"; \
    LD_LIBRARY_PATH="${SYSROOT}/lib:${PWD}/3rdparty/${TOOLCHAIN}/lib" \
      qemu-arm -L "${SYSROOT}" -cpu "${CPU}" \
        ./bin/${TOOLCHAIN}/my-executable'
```
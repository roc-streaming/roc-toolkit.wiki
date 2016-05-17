### Raspberry Pi 1 (armv6)

It's simple:

    crossdev -S -v -t armv6j-hardfloat-linux-gnueabi --libc '=2.19*'

### Raspberry Pi 2, Banana Pi, Orange Pi (armv7)

1. Add `toolchain` overlay

        layman -a toolchain

    Raspbian for Orange Pi currently uses Glibc 2.13, which may be found in this overlay.

2. Downgrade `make`

        emerge -v =sys-devel/make-3.8*

   Our Glibc version doesn't build with recent make.

3. Create Glibc patch

        mkdir -p /etc/portage/patches/cross-armv7a-hardfloat-linux-gnueabi/glibc
        cat > /etc/portage/patches/cross-armv7a-hardfloat-linux-gnueabi/glibc/nosp.patch
        --- /dev/null	2016-05-15 11:33:43.820023781 +0300
        +++ configparms	2016-05-16 17:46:22.160347362 +0300
        @@ -0,0 +1 @@
        +CFLAGS += -fno-stack-protector
        ^D

    We need `-fno-stack-protector` flag to build our Glibc with recent GCC.

    See details here: [1](https://sourceware.org/ml/libc-help/2008-07/msg00075.html), [2](http://klaig.blogspot.ru/2011/07/how-to-apply-user-patches-in-portage.html).

4. Finally build a toolchain!

        crossdev -S -v -t armv7a-hardfloat-linux-gnueabi --libc '=2.13*'
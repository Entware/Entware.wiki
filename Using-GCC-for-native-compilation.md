## General Information
GCC package is considered beta in Openwrt, so it is beta in Entware. There are some limitations in GCC usage in Entware. It supports dynamic linking only. Static linking is not supported, there are no static libraries.

It is much more reliable to crosscompile binaries on a linux computer as it is described in the wiki - [[Compile packages from sources|Compile packages from sources]]

There are some caveats in using GCC from Entware, that are described in the following sections.

## Installation

```
opkg update
opkg install gcc
```

It is recommended to install `busybox`, `make`, `ldd`, `gawk`, `sed` packages before trying to use GCC

```
opkg install busybox ldd make gawk sed
```

Also, consider installing `patch`, `diffutils`, `coreutils-install` packages.

## Headers installation

There are no *dev packages in Entware (as it comes from Openwrt). Include files and static libs are not packed in ipk packages. There is a tar.gz archive of _all_ include files from Entware. If you use these include files, configure scripts may detect libraries that were not installed in Entware.

Here is a command to download and unpack headers form armv7

```
wget -qO- http://bin.entware.net/armv7sf-k3.2/include/include.tar.gz | tar xvz -C /opt/include
```

Substitute armv7sf-k3.2 with appropriate architecture for your feed/architecture from [here](http://bin.entware.net/).

## Environment

Binaries compiled in Entware _must_ use `rpath=/opt/lib` and a nonstandard dynamic linker. GCC package comes with `/opt/bin/gcc_env.sh` script that helps to setup appropriate options for building binaries. For armv7 it is

```
#!/bin/sh
export LDFLAGS="-Wl,-rpath=/opt/lib -Wl,--dynamic-linker=/opt/lib/ld-linux.so.3 -L/opt/lib"
export CFLAGS="-O2 -pipe -march=armv7-a -mtune=cortex-a9 -fno-caller-saves -mfloat-abi=soft "
```

To setup environment variables for GCC execute

```
source /opt/bin/gcc_env.sh
```

or use the flags from /opt/bin/gcc_env.sh manually when building binaries:

```
gcc $CFLAGS $LDFLAGS helloworld.c -o helloworld
```

**NOTE!** Environment variables are applied automatically in the latest gcc package. It is not necessary in many cases to explicitly specify them.

## Example

Let's use GCC to build `screen` binary. `screen` depends on `libncurses`, so install it first with `opkg install libncurses`. Suppose we have unpacked screen sources in the current directory.

Run configure script:

```
./configure --prefix=/opt
```

It is important to use `--prefix=/opt` in configuring binaries.

Now run make:

```
make
```

You will find `screen` binary in the current directory if all went fine. You can check what shared objects it uses:

```
ldd ./screen
  libncurses.so.6 => /opt/lib/libncurses.so.6 (0x76eaa000)
  libcrypt.so.1 => /opt/lib/libcrypt.so.1 (0x76e72000)
  libgcc_s.so.1 => /opt/lib/libgcc_s.so.1 (0x76e5c000)
  libc.so.6 => /opt/lib/libc.so.6 (0x76d21000)
  /opt/lib/ld-linux.so.3 (0x76ef9000)
```
Seems ok: it uses shared objects from `/opt/lib` and `/opt/lib/ld-linux.so.3 ` as a dynamic-linker. You can run and test compiled binary:

```
./screen
```

Now you can install it by:

```
make install
```

## Links
* GCC project - http://gcc.gnu.org/
* "Hello world" example - https://www.cs.cmu.edu/~awb/pub/minix/gcc.test
## General Information

The [gcc package](https://openwrt.org/packages/pkgdata/gcc) is a beta release in the Openwrt package repository, and it is treated likewise in Entware, primarily intended for advanced users who understand how to work around its limitations. Specifically, the GCC package in the Entware repositories only supports dynamic linking. Static linking, however, is not; there are no static libraries.

It is faster and much more reliable to cross-compile binaries on a GNU/Linux computer or virtual machine of a different architecture (x86_64, for instance), and a basic primer for doing so is provided [here](./Compile-packages-from-sources) in our Wiki.

There are some notable restrictions in what can be successfully compiled and how when using GCC on Entware, and most are described in the following sections.

## Installing GCC on Entware

### Minimal

> 💡 **Note:** As always, before attempting to install packages in Entware using opkg, first use the `opkg update` command to ensure that they will be the latest versions available.

A barebones install of the GCC compiler can be performed using these commands. It will install the `gcc` package as well as well as any of its dependencies (`binutils`, `libc`, `libpthread`, `librt`, `libssp`, and `libstdcpp`) that aren't already present on the system.

```sh
opkg install gcc
```

### Basic

In addition to installing the `gcc` packages plus its dependencies as shown above, users are strongly encouraged to also install the `binutils`, `busybox`, `gawk`, `ldd`, `make`, `sed` and `tar` packages before a successful compilation can be reasonably expected for even the simplest software.

```sh
opkg install binutils busybox gawk ldd make sed tar
```

### Recommended

While the above commands will prepare your Entware environment to perform basic compilation of software written in C/C++ from source code, it is still lacking some crucial utilities that most modern software projects rely on to configure the build process appropriately for the environment it will take place on. Some basic utilities that are often integral to the build process include the `coreutils-install`, `diffutils`, `ldconfig`, `patch` and `pkg-config` packages, which can be installed with the command below.

```sh
opkg install coreutils-install diffutils ldconfig patch pkg-config --force-overwrite
```

There are also several build configuration systems with widespread adoption of which it is highly likely that you will require at least one. Once you identify the one in use by the project you're seeking to compile, the following command snippets can help you install the required packages for each.

#### GNU Autotools

```sh
opkg install automake libintl-full libtool-bin
```

#### CMake

```sh
opkg install cmake icu libopenssl
```

#### Meson+Ninja

```sh
opkg install bash git python3-pip
python3 -m pip install -U wheel
cd /opt/tmp && git clone https://github.com/ninja-build/ninja.git && cd ./ninja
git checkout release
CONFIG_SHELL=/opt/bin/bash python3 ./configure.py --bootstrap
install -Dm0755 -t /opt/bin ./ninja
cd /opt/tmp && rm -Rf /opt/tmp/ninja
python3 -m pip install -U meson
```

## Installing development headers

There are no `*-dev` or `*-devel` packages in Entware (as it comes from Openwrt), unlike the majority of Linux distributions in use today. Those packages typically install the headers, static libraries and other development files that are produced along with the target ELF files when software is compiled and that are needed again to build software with dependencies on those packages. However, those files are not provided in the ipk packages used by Entware. Instead, there is a tar.gz archive of _all_ the headers and development files from the entirety of packages produced for Entware.

> 💡 **Note:** If you use these include files, configure scripts you run to prepare to compile something may produce false-positives when looking for libraries they depend on. The customary solution to that is to determine which package(s) in the Entware repository they are associated with and install them, then run the configure script again.

There is a different tar.gz archive for each of the architectures in the [Entware repository](https://bin.entware.net/). Expand the section below to find the link to the archive for your device's architecture and replace the one in the wget command with it. That will download the archive and unpack it in the correct location, requiring 400+ MiB of available storage.

<details>
<summary>Links to header archives for all Entware-supported architectures</summary><br />

| Architecture | Kernel Version |                          Archive Link                          |
|:------------:|:--------------:|:--------------------------------------------------------------:|
|   armv7sf    |       2.6      | <https://bin.entware.net/armv7sf-k2.6/include/include.tar.gz>  |
|     x86      |       2.6      |   <https://bin.entware.net/x86-k2.6/include/include.tar.gz>    |
|   armv5sf    |       3.2      | <https://bin.entware.net/armv5sf-k3.2/include/include.tar.gz>  |
|   armv7sf    |       3.2      | <https://bin.entware.net/armv7sf-k3.2/include/include.tar.gz>  |
|     x64      |       3.2      |   <https://bin.entware.net/x64-k3.2/include/include.tar.gz>    |
|  mipselsf    |       3.4      | <https://bin.entware.net/mipselsf-k3.4/include/include.tar.gz> |
|   mipssf     |       3.4      |  <https://bin.entware.net/mipssf-k3.4/include/include.tar.gz>  |
|  aarch64     |       3.10     | <https://bin.entware.net/aarch64-k3.10/include/include.tar.gz> |

</details>

```sh
wget -qO- http://bin.entware.net/armv7sf-k3.2/include/include.tar.gz | tar xvz -C /opt/include
```

## Environment

Binaries compiled in Entware _must_ use `rpath=/opt/lib` and a nonstandard dynamic linker. GCC package comes with `/opt/bin/gcc_env.sh` script that helps to setup appropriate options for building binaries. For armv7 it is

```shell-script
#!/bin/sh
export LDFLAGS="-Wl,-rpath=/opt/lib -Wl,--dynamic-linker=/opt/lib/ld-linux.so.3 -L/opt/lib"
export CFLAGS="-O2 -pipe -march=armv7-a -mtune=cortex-a9 -fno-caller-saves -mfloat-abi=soft "
```

To setup environment variables for GCC execute

```sh
source /opt/bin/gcc_env.sh
```

or use the flags from /opt/bin/gcc_env.sh manually when building binaries:

```sh
gcc $CFLAGS $LDFLAGS helloworld.c -o helloworld
```

**NOTE!** Environment variables are applied automatically in the latest gcc package. It is not necessary in many cases to explicitly specify them.

## Example

Let's use GCC to build `screen` binary. `screen` depends on `libncurses`, so install it first with `opkg install libncurses`. Suppose we have unpacked screen sources in the current directory.

Run configure script:

```sh
./configure --prefix=/opt
```

It is important to use `--prefix=/opt` in configuring binaries.

Now run make:

```sh
make
```

You will find `screen` binary in the current directory if all went fine. You can check what shared objects it uses:

```console
$ ldd ./screen
    libncurses.so.6 => /opt/lib/libncurses.so.6 (0x76eaa000)
    libcrypt.so.1 => /opt/lib/libcrypt.so.1 (0x76e72000)
    libgcc_s.so.1 => /opt/lib/libgcc_s.so.1 (0x76e5c000)
    libc.so.6 => /opt/lib/libc.so.6 (0x76d21000)
    /opt/lib/ld-linux.so.3 (0x76ef9000)
```
Seems ok: it uses shared objects from `/opt/lib` and `/opt/lib/ld-linux.so.3 ` as a dynamic-linker. You can run and test compiled binary:

```sh
./screen
```

Now you can install it with:

```sh
make install
```

## Links

- [The GNU C Compiler (GCC) Project](https://gcc.gnu.org/)
- ["Hello world" example](https://www.cs.cmu.edu/~awb/pub/minix/gcc.test)

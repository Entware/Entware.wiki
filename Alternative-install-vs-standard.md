# The two types of Entware installations

## Standard vs. Alternative

There are two levels of native filesystem integration supported by Entware, each with its own installation script: standard (or generic) and alternative. The fundamental distinction between the two is found in the management of user/group accounts. In the standard installation, Entware links to and uses the device firmware's user account database. In alternative installations, however, Entware's users/groups are independent (and sometimes duplicates) of the firmware's.

Alternative installations have their own `root` user account, whose default password is `12345`. To edit user accounts, their passwords and group memberships, Entware includes in its integrated [BusyBox](https://busybox.net/) utilities bundle its own copies of the `users`/`passwd`/`groups`, `adduser`/`moduser`/`deluser` and `addgroup`/`modgroup`/`delgroup` binaries and read/write account information to and from files kept within the Entware filesystem instead of those used by the firmware. The primary advantage of an alternative installation comes not from the separation of these users and groups from the firmware but rather that they are persistent, since most devices do not store theirs in non-volatile memory and revert to preset defaults at the start of each boot cycle.

The ability to add users and groups that survive a power loss or reboot is useful for packages that require dedicated system accounts in order to run, such as [`znc`](https://wiki.znc.in/ZNC), [`stubby`](https://dnsprivacy.org/dns_privacy_daemon_-_stubby/), [`tor`](https://www.torproject.org/) and [`gerbera`](https://gerbera.io/). For some devices, notably those that run [Android](https://www.android.com/) as well as [Keenetic](https://keenetic.com/global/) routers, alternative installation is the only known method to have a working Entware.

## Entware installation scripts for all supported architectures

| Architecture | Receiving updates | Kernel Version | GNU C Library Version |                         Standard Install Script                         |                            Alternative Install Script                             |
|:------------:|:-----------------:|:--------------:|:---------------------:|:-----------------------------------------------------------------------:|:---------------------------------------------------------------------------------:|
|[armv7sf](https://bin.entware.net/armv7sf-k2.6/Packages.html)|❌ (EoS)|       2.6      |          2.23         | [generic.sh](https://bin.entware.net/armv7sf-k2.6/installer/generic.sh)  | [alternative.sh](https://bin.entware.net/armv7sf-k2.6/installer/alternative.sh)  |
|[x86](https://bin.entware.net/x86-k2.6/Packages.html)|❌ (EoS)|       2.6      |          2.23         |   [generic.sh](https://bin.entware.net/x86-k2.6/installer/generic.sh)    |   [alternative.sh](https://bin.entware.net/x86-k2.6/installer/alternative.sh)    |
|[x86_64](https://bin.entware.net/x64-k3.2/Packages.html)|   ✅   |       3.2      |          2.27         |   [generic.sh](https://bin.entware.net/x64-k3.2/installer/generic.sh)    |   [alternative.sh](https://bin.entware.net/x64-k3.2/installer/alternative.sh)    |
|[arm**v5**sf](https://bin.entware.net/armv5sf-k3.2/Packages.html)|❌ (EoS)|       3.2      |          2.27         | [generic.sh](https://bin.entware.net/armv5sf-k3.2/installer/generic.sh)  | [alternative.sh](https://bin.entware.net/armv5sf-k3.2/installer/alternative.sh)  |
|[arm**v7**sf](https://bin.entware.net/armv7sf-k3.2/Packages.html)|   ✅   |       3.2      |          2.27         | [generic.sh](https://bin.entware.net/armv7sf-k3.2/installer/generic.sh)  | [alternative.sh](https://bin.entware.net/armv7sf-k3.2/installer/alternative.sh)  |
|[mipssf](https://bin.entware.net/mipssf-k3.4/Packages.html)|   ✅   |       3.4      |          2.27         | [generic.sh](https://bin.entware.net/mipssf-k3.4/installer/generic.sh)   | [alternative.sh](https://bin.entware.net/mipssf-k3.4/installer/alternative.sh)   |
|[mipselsf](https://bin.entware.net/mipselsf-k3.4/Packages.html)|   ✅   |       3.4      |          2.27         | [generic.sh](https://bin.entware.net/mipselsf-k3.4/installer/generic.sh) | [alternative.sh](https://bin.entware.net/mipselsf-k3.4/installer/alternative.sh) |
|[aarch64](https://bin.entware.net/aarch64-k3.10/Packages.html)|   ✅   |       3.10     |          2.27         | [generic.sh](https://bin.entware.net/aarch64-k3.10/installer/generic.sh) | [alternative.sh](https://bin.entware.net/aarch64-k3.10/installer/alternative.sh) |

<details><summary>📋 Older mips/mipsel kernel 2.6 repositories ⮛ <b><i>(click to expand)</i></b> ⮛</summary>
<br />

In addition, there's:
* Year 2017 [entware-ng repository](http://pkg.entware.net/binaries/) archive available at `pkg.entware.net`, useful for old mipsel routers (kernel 2.6.22, uClibc-ng 1.0.17)
* Year 2015 [entware mipsel and mips](http://old.entware.net/binaries/) repository archive at `old.entware.net`, for older mipsel routers (uClibc 0.9.32 from 2011).

</details>

## Notes

- To gain the majority of advantages offered by alternative installation, it is recommended to install an Entware package which provide a standalone SSH server, e.g. `dropbear` or `openssh-server`, and configure it to run at boot on a non-standard port. Doing this combined with an alternative installation fixes console screen blinking on ARM-based QNAP NASes, for example.
- The Entware [`busybox`](https://busybox.net/) package can also be installed on standard (generic) installations; it has many utilities that are commonly missing on the device's firmware that can be useful. Use caution, though, since the BusyBox version from Entware will almost certainly also contain many utilities which _are_ present in the firmware and can, in some rare cases, **interfere with firmware**. This is usually because the BusyBox provided by the firmware and the Entware version are compiled with different options that control default behaviors, and can sometimes be resolved by manipulating the `PATH` environment variable so that none of the Entware directories appear ahead of their firmware counterparts.
- The technical differences between standard and alternative installations are quite minor and simple to understand. Standard installations symlink their `/opt/etc/passwd` and `/opt/etc/group` files to the firmware's `/etc/passwd` and `/etc/group` files, while alternative installs create normal files for both that live in the Entware filesystem. This distinction also applies to the [shadow file](https://en.wikipedia.org/wiki/Passwd#Shadow_file) and some others.
- End-of-Service (EoS) repositories are frozen and [don't receive updates](https://github.com/Entware/Entware/discussions/1018#discussioncomment-8462375).
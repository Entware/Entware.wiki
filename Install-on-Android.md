***NOTE:** If your device is rooted using [Magisk](https://magiskmanager.com/), instead of following this guide you may find that it is more convenient to use the unofficial ["Entware Installer for Magisk" module](https://github.com/arbv/entware-installer-for-magisk). Please consult the [module's documentation](https://github.com/arbv/entware-installer-for-magisk/blob/master/README.md) at first.*


## Introduction

Entware-arm installation was checked on Tronsmart CX-919 TV stick with Finless ROM 1.6b (Android 4.2.2). The other Cortex-A9 based devices fits too. 


## Requirements

* Cortex-A7 (or higher) based device with rooted Android firmware,
* Busybox binary with WORKING wget applet,
* `adb shell` for command line root access (optional), or alternatives: Android Terminal Emulator, third-party SSH servers, etc.
* `init.d/su.d` scripts support to start Entware services automatically after boot (optional), or an Android application with this function (e.g., Tasker).


## Installation

We need the `/opt` folder to be writeable for installing packages and `/bin/sh` symlink for executing shell scripts:
```
adb shell
su
/system/bin/mount -o rw,remount /
mkdir /opt
mkdir /bin
ln -s /system/bin/sh /bin/sh
/system/bin/mount -o ro,remount /
```
It's safer to keep read-only access to rootfs, so `/opt` folder will be mounted from external SD card:
```
mkdir /mnt/external_sd/entware.arm
mount -o bind /mnt/external_sd/entware.arm /opt
```
(Alternatively, you can bind /opt to a new subdirectory in /data, or mount a loopback device with an associated ext2-image).

Run one of the installation scripts:
```
wget -O - http://bin.entware.net/armv7sf-k3.2/installer/alternative.sh | sh
```
(for armv7 devices, Linux kernel not older than 3.2)

```
wget -O - http://bin.entware.net/aarch64-k3.10/installer/alternative.sh | sh
```
(for aarch64 devices, the Linux kernel not older than 3.10)

```
wget -O - http://bin.entware.net/armv7sf-k2.6/installer/alternative.sh | sh
```
(for old kernels).

Then you can install and run dropbear SSH-server:
```
unset LD_LIBRARY_PATH
unset LD_PRELOAD
/opt/bin/opkg install dropbear
/opt/sbin/dropbear -p 22 -a
```
To connect to the SSH-server use 12345 as the default password for the user root. The password can be changed via the applet passwd:
```
/opt/bin/passwd
Changing password for root
New password:
Retype password:
passwd: password for root changed by root
```
Note that some Entware binaries will work incorrectly without an /etc/resolv.conf file (Android does not support it). The possible workarounds:
1. as by default /etc is a symlink to /system/etc, we need remount /system read-write and create a symlink /system/etc/resolv.conf to /opt/etc/resolv.conf. The latter is a file with your favorite DNS-services:
```
nameserver 8.8.8.8
nameserver 8.8.4.4
```
2. or, replace (on startup) the symlink /etc->/system/etc by the the symlink /etc->/data/local/etc, where /data/local/etc is a directory containing symlinks to both /system/etc/* and /opt/etc/*:
```
mkdir /data/local/etc
chmod 755 /data/local/etc
chcon u:object_r:system_file:s0 /data/local/etc
for i in $(ls /system/etc); do ln -s /system/etc/$i /data/local/etc/$i; done
ln -s /opt/etc/resolv.conf /data/local/etc/resolv.conf
```
3. or, recompile the libc-package with /opt/etc/resolv.conf-support. I myself do the global "bash-patch":
```
find -type f -name \*.h -exec sed -i -r 's/\/etc\//\/opt\/etc\//g' {} \;
find -type f -name \*.c -exec sed -i -r 's/\/etc\//\/opt\/etc\//g' {} \;
find -type f -name \*.h -exec sed -i -r 's/\/opt\/opt\//\/opt\//g' {} \;
find -type f -name \*.c -exec sed -i -r 's/\/opt\/opt\//\/opt\//g' {} \;
```
in the libc-source directory (after applying default Entware patches).

To run Entware services automatically after reboot provide an execution of the following script on startup:
```
#!/system/bin/sh
unset LD_PRELOAD
unset LD_LIBRARY_PATH
sleep 3
/system/bin/mount -o rw,remount /
sleep 1
/system/bin/chmod 777 /mnt/external_sd
/system/bin/mkdir /opt
/system/bin/mkdir /bin
ln -s /system/bin/sh /bin/sh
/system/bin/mount -o ro,remount /
sleep 3
/system/bin/mount -t ext2 -o rw /dev/block/mmcblk0p1 /mnt/external_sd
/system/bin/mount -o bind /mnt/external_sd/entware.arm /opt
sleep 2
/opt/etc/init.d/rc.unslung start
```


## Using Entware

Log-on to SSH console, configure and install desired packages:
```
opkg update
opkg install mc
```
![](http://www.zyxmon.org/wp-content/uploads/2015/03/mc_919.png)
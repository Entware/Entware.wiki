## Introduction

Entware-arm installation was checked on Tronsmart CX-919 TV stick with Finless ROM 1.6b (Android 4.2.2). The other Cortex-A9 based devices fits too. 


## Requirements

* Cortex-A7 (or higher) based device with rooted Android firmware,
* Busybox binary with WORKING wget applet,
* `adb shell` for command line root access (optional), or alternatives: Android Terminal Emulator, third-party SSH servers, etc.
* `init.d/su.d` scripts support to start Entware services automatically after boot (optional), or an Android application doing this (e.g., Tasker).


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
To connect to the SSH-server use the default password 12345 for the user root. The password can be changed via the command:
setup the password for root 
```
/opt/bin/passwd
Changing password for root
New password:
Retype password:
passwd: password for root changed by root
```
You may run Entware services automatically after reboot if custom firmware supports `/etc/init.d` scripts (this is optional too). Put the following contents to `/etc/init.d/100-Entware.sh` file:
```
#!/system/bin/sh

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
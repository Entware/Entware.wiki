## Introduction

It's related to any modern ASUS router with USB port: RT-N10U, RT-N13U, RT-N15U, RT-N16, RT-N56U, RT-N65U, RT-N66U, RT-AC66U and so on. Asus stock firmware partially based on TomatoUSB code, so we may use a custom start/stop scripts to ignite external services from USB drive.

Newer versions of routers (like RT-AX88U) with recent stock firmware don't seem to support installing because the /opt directory exists and is read-only. You will have to install Merlin and follow the respective guide.

Prepare USB disk with clean ext2/ext3/ext4 partition with some label (MYPART label is used in script below). USB partitions will be mounted by it's label.

## Start scripts

Open telnet/ssh console and copy & past following scripts:
```
cat << EOF > /tmp/script_usbmount.tmp
if [ \$1 = "/tmp/mnt/MYPART" ]
then
ln -sf \$1 /tmp/opt
/opt/etc/init.d/rc.unslung start
fi
EOF
nvram set script_usbmount="`cat /tmp/script_usbmount.tmp`"

cat << EOF > /tmp/script_usbumount.tmp
if [ \$1 = "/tmp/mnt/MYPART" ]
then
/opt/etc/init.d/rc.unslung stop
fi
EOF
nvram set script_usbumount="`cat /tmp/script_usbumount.tmp`"

nvram commit 
reboot
```

## Deploying Entware

First check your kernel version with `uname -rm`.
If your kernel is 4.1 or higher and your architecture is aarch64 use either aarch64-k3.10 (64-bit) or armv7sf-k3.2 (32-bit) repo.
If your kernel is 3.2 or higher and your architecture is arm use armv7sf-k3.2 repo.
If your kernel is 2.6.36 and your architecture is arm use armv7sf-k2.6 repo.
If your kernel is 2.6.22 and your architecture is mipsel you can use either [Entware-backports](https://github.com/maurerr/Entware-backports) or legacy Entware-ng (deprecated) repo.

After reboot, open telnet/ssh console and type following command.
* Standard install on aarch64 4.1+ devices (RT-AC86U, RT-AX88U, e.t.c):
```
wget -O - http://bin.entware.net/aarch64-k3.10/installer/generic.sh | sh
or
wget -O - http://bin.entware.net/armv7sf-k3.2/installer/generic.sh | sh
```
* Standard install on arm 3.2+ devices (RT-AC58U, e.t.c):
```
wget -O - http://bin.entware.net/armv7sf-k3.2/installer/generic.sh | sh
```
* Standard install on arm 2.6.36 devices (RT-AC66U B1, RT-AC68U, RT-AC56U, RT-AC87U, RT-AC3200, RT-AC88U, RT-AC3100, RT-AC5300, e.t.c):
```
wget -O - http://bin.entware.net/armv7sf-k2.6/installer/generic.sh | sh
```
* [Entware-backports](https://github.com/maurerr/Entware-backports) on mipsel 2.6.22 devices (RT-N66U, RT-AC66U, RT-N16, e.t.c):
> refer [README.md](https://github.com/maurerr/Entware-backports/blob/master/README.md)
* Entware-ng (deprecated) on mipsel 2.6.22 devices (RT-N66U, RT-AC66U, RT-N16, e.t.c):
```
wget -O - http://pkg.entware.net/binaries/mipsel/installer/installer.sh | sh
```

Other arm installers can be found here [[Alternative-install-vs-standard|Alternative-install-vs-standard]].
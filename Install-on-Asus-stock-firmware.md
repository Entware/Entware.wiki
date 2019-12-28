## Introduction

It's related to any modern ASUS router with USB port: RT-N10U, RT-N13U, RT-N15U, RT-N16, RT-N56U, RT-N65U, RT-N66U, RT-AC66U and so on. Asus stock firmware partially based on TomatoUSB code, so we may use a custom start/stop scripts to ignite external services from USB drive.

Newer versions of routers (like RT-AX88U) with recent stock firmware will show '/opt' directory exists and is read-only. So if this is the case for you then please continue reading for workaround. Because this is only a symbolic link that points to '/tmp/opt' (which doesn't exist by default), all we need to do is create/mount it and then '/opt' will work. So for the USB disk that you use, create an NTFS partition with the label 'opt' (I could not mount it manually as EXT2/3/4 so it must be NTFS.) After creating the NTFS partition and plugging the USB disk into your router. SSH/Telnet into your router and type the following:
```
cd /tmp
mkdir opt
blkid
```
That last command will show you the partitions of any storage on the router. Look for the 'opt' label(for the NTFS partition you created) and take note of the '/dev/sdX#' (where X is the partition letter and # the number) of the 'opt' partition. 
```
mount /dev/sdX# /tmp/opt
cd /root
chmod 644 .wget-hsts
```
Without doing that last command, you will get 'HSTS will be disabled' errors when running the entware install script below. To have 'opt' auto-mount after reboot you may need to edit '/etc/fstab'. So in SSH/Telnet, type 'blkid' again and copy the UUID of the 'opt' partition. Next type 'vi /etc/fstab' to edit the fstab file. Once the file is open to be edited, push the 'i' key on your keyboard so that you can begin typing. Now, type in the following (paste in the UUID inside the double quotes):
```
UUID="yourUUIDgoesHere" /tmp/opt auto nofail 0 0
```
Once you're done filling that in, hit the 'Esc' key and then type ':x' and hit 'Enter' to save the file and close Vi editor. To verify fstab, type 'mount -a' and you should see no output, this means everything mounted OK and 'opt' should auto-mount when you reboot your router. This workaround was done using firmware 3.0.0.4.385_10000 released 2019/11/26 for the ASUS RT-AC1900 aka RT-AC68U.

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
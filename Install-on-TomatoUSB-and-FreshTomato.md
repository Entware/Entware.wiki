# Entware on FreshTomato (and other TomatoUSB forks)

## Introduction

This page will take you through the process of installing Entware on a USB
storage device plugged in to a Broadcom-based router running the FreshTomato
open-source custom firmware. This content was originally adapted from
[this Gist](https://gist.github.com/dferg/833aade513965d78b43d).

## Requirements

- USB storage device - this can be a standard flash drive, external hard drive,
  or even a (micro)SD card inserted into a USB card reader. It should meet or
  exceed the USB version of the port it occupies, and be able to have its entire
  contents erased if they haven't been already. In years past, the size of the
  drive was a matter of concern, but as of 2021 the smallest storage devices on
  the market are at least 8 GiB which is more than enough, even for users who
  intend to install a large number of packages. A bare-bones Entware
  installation is slightly more than 100 MiB, and additional storage is needed
  only when you install new packages.
- USB-capable router running any TomatoUSB fork, such as FreshTomato, with
  Telnet or SSH enabled or a web-based shell for issuing the needed installation
  commands

## Installing Entware

Connect your storage device to the router. You should have already saved any
data on it that you wish to keep, it will henceforth be dedicated to your router
and completely erased by the following process. While USB 3.0 is much faster, it
should be noted that it also produced radio interference when in use on the same
2.4Ghz frequencies used by routers to communicate with wireless devices. If this
is a problem and you have a choice of USB 2.0 and 3.0 ports on your router, you
should use the USB 2.0 port.

### Configuring the Tomato firmware

In the web admin panel (found by default at <http://192.168.1.1/>), navigate to
"USB and NAS | USB Support" and make sure that the following options are set:

- [x] Core USB Support
  - [x] USB 3.0 Support _(only if using a USB 3.0 port)_
  - [x] USB 2.0 Support _(only if using a USB 2.0 port)_
  - [x] USB 1.1 Support _(only if using a USB 1.1 port)_

- [x] USB Storage Support

File Systems Support: _(select at least one of the following)_
- [x] Ext2 / Ext3 / Ext4
- [x] NTFS
- [x] FAT
- [x] HFS / HFS+

> _The choice of filesystem largely comes down to personal preference, but since
> the Tomato firmware uses the Linux kernel, most users find that using the
> native Linux "Extended File System," a/k/a ext4, produces the best results.
> However, it is sometimes useful to be able to power down the router and remove
> the drive to manipulate the Entware environment from a computer, so those with
> Windows computers may have good reason to choose NTFS or FAT here, likewise
> MacOS users to choose HFS / HFS+. These instructions will assume the use of
> ext4 going forward._

Click the "Save" button at the bottom of the page and then check the USB Status
section directly above. Your USB stick should be listed there, and if under
Mounted it says "Yes", click on the word Yes to unmount it. In subsequent steps
we are going to partition and format the drive, and neither can be done while it
is mounted.

### Partition and format the storage device

> ⚠️ **Attention: These next steps will <u>completely erase</u> the device's
> existing contents!**

#### Find the `/dev` assignment for your device

Connect to your router using Telnet/SSH or go to the shell available at "Tools |
 System Commands" in the web admin panel. Input the command `fdisk -l` and press
<kbd>Enter</kbd> to list all the block devices and their partitions. Here is an
example:

```text
# /sbin/fdisk -l

Disk /dev/mtdblock0: 512 KiB, 524288 bytes, 1024 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes

...

Disk /dev/sda: 115.69 GiB, 124218507264 bytes, 242614272 sectors
Disk model: Ultra Fit
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0x01234567

Device     Boot   Start       End   Sectors   Size Id Type
/dev/sda1            63 242613629 242613567 115.7G  b Win95 FAT32
```

There are typically many entries identified as "Disk /dev/mtdblock..." which you
can ignore, these are the router's internal storage partitions. However at the
end you can see a listing for "Disk /dev/sda" which is a \~116 GiB block device,
which is relatively close to the listed capacity of the 128 GiB USB flash drive
I have connected to it (all storage devices lose some capacity when formatted).
Since there are no other external devices connected to the router, it can be
concluded that the drive I want to install Entware on is mapped to `/dev/sda`.

### Create a new partition table and partition(s)

Issue the `/sbin/fdisk` command again, but follow it with the mapped address of
your storage device. From the results of the example above, that would be
`/sbin/fdisk /dev/sda`.

```text
# /sbin/fdisk /dev/sda

The number of cylinders for this disk is set to 15102.
There is nothing wrong with that, but this is larger than 1024,
and could in certain setups cause problems with:
1) software that runs at boot time (e.g., old versions of LILO)
2) booting and partitioning software from other OSs
   (e.g., DOS FDISK, OS/2 FDISK)

Command (m for help):
```

You can safely ignore the warning about the number of cylinders, which only
concerns operating systems several decades old. For reference purposes, here is
the output of the help command produced by the <kbd>M</kbd> key.

```text
Command Action
a       toggle a bootable flag
b       edit bsd disklabel
c       toggle the dos compatibility flag
d       delete a partition
l       list known partition types
n       add a new partition
o       create a new empty DOS partition table
p       print the partition table
q       quit without saving changes
s       create a new empty Sun disklabel
t       change a partition's system id
u       change display/entry units
v       verify the partition table
w       write table to disk and exit

Command (m for help):
```

First, press <kbd>O</kbd> and then <kbd>Enter</kbd> to create a new partition
table. When that is complete, press <kbd>N</kbd> and <kbd>Enter</kbd> to create
a new partition in that table. When asked, choose "Primary partition" and assign
it partition number "1". Unless you plan to create more partitions (such as a
swap partition or one to act as a kind of network-attached storage), accept the
default first and last sectors for the partition by just pressing
<kbd>Enter</kbd> at those prompts. When finished, press <kbd>P</kbd> to print
the new partition table and partition, and the output should resemble:

```text
Disk /dev/sda:  115.69 GiB, 124218507264 bytes, 242614272 sectors
15102 cylinders, 255 heads, 63 sectors/track
Units: sectors of 1 * 512 = 512 bytes

Device         Boot StartCHS    EndCHS        StartLBA     EndLBA    Sectors    Size Id Type
/dev/sda1           0,1,1       1023,254,63         63  242613629  236284020  115.7G 83 Linux

Command (m for help):
```

If all has gone as expected, complete the process by writing the new partition
table to the device by pressing <kbd>W</kbd> then <kbd>Enter</kbd>, which will
return you to the command prompt.

### Format the new partition

Several different commands are included with the Tomato firmware for the purpose
of formatting new partition so they can begin storing data, each for a different
filesystem. This example will show the creation of an ext4 filesystem, however
you can opt instead to use `/usr/sbin/mkntfs` for the Windows-compatible NTFS,
`/sbin/mkfs.vfat` for the older FAT, or `/usr/sbin/mkfs.hfs` /
`/usr/sbin/mkfs.hfsplus` for the MacOS-compatible HFS or HFS+, respectively, at
your discretion. The final argument should always be the device that was shown
at the bottom of the output received from pressing <kbd>P</kbd> in `fdisk`
above.

```sh
/usr/sbin/mkfs.ext4 -L ENTWARE -O^metadata_csum /dev/sda1
```

### Mount the new partition

Entware requires that the new partition be mounted at the `/opt` directory every
time the router powers on. That is accomplished by adding a line to its Init
script from within the web admin panel that references the new partition's UUID.
The `/sbin/blkid` command will tell you what that UUID is.

```sh
# /sbin/blkid
/dev/sda1: LABEL="ENTWARE" UUID="01234567-89ab-cdef-0123-456789abcdef"
```

Now navigate to "Administration | Scripts" in the admin console, make sure the
"Init" tab is selected, and add the follow there on its own line, using your
UUID from above.

```sh
echo 'UUID=01234567-89ab-cdef-0123-456789abcdef /opt ext4 rw,noatime 0 2' >>/etc/fstab
```

Click the "Save" button at the bottom of the page, and then click "Reboot..." at
the top to test that your device will be mounted automatically by the router at
`/opt`. When the reboot is complete, return to the "USB and NAS | USB Support"
page of the admin console and confirm that your device is listed under Attached
Devices and that something like what's below appears in the Description column.

> **"Partition 'ENTWARE' ext4 (115.69 GB / 115.69 GB free) is mounted on /opt"**

### Install Entware

Reconnect your Telnet/SSH session with the router or return to the
"Tools | System Commands" web shell and issue the following command:

* On ARM devices:
  ```sh
  /usr/bin/wget -O- http://bin.entware.net/armv7sf-k2.6/installer/generic.sh | sh
  ```
* On MIPS devices:

  These are not supported by the current Entware. You can, however, install the
  deprecated Entware-ng as described
  [here](https://github.com/Entware/Entware/wiki/Install-on-Asus-stock-firmware).

## Verify the installation

Reboot the router once again by clicking the "Reboot..." button at the top of
the admin console. Once it restarts, reconnect your Telnet/SSH session with the
router or return to the web shell at "Tools | System Commands" and run
`opkg list`. You should see a list of the possible packages that you can
install. If you don't, something went wrong; start by making sure that your
device is mounted to `/opt` (use the `/bin/mount` command).

## Starting and stopping Entware services automatically

Some of the most useful packages in the Entware repository are services which
should be started automatically by the system whenever it turns on and
gracefully shut down before it reboots or turns off. Luckily, all TomatoUSB
forks, including FreshTomato, will execute a file named `mount.autorun`
containing a shell script, if it is present, after mounting a device and likewise
with an `unmount.autostop` file before it reboots or shuts down. We can use this
to hook Entware's service management system into the Tomato firmware.

First, install a simple console text editor from the Entware repository. If you
don't already have a preference, two good options are `nano` and Midnight
Commander's `mcedit`, which you can install with `opkg install nano` and `opkg
install mc`, respectively. Once the installation is complete, use the editor to
create a file named `mount.autorun` in the root of your Entware partition
(`nano /opt/mount.autorun` or `mcedit /opt/mount.autorun`) with the following
contents:

```sh
#!/bin/sh
# SPDX-License-Identifier: BSD-2-Clause

/usr/bin/logger -t Entware "Starting Entware services..."

if [ -x /opt/etc/init.d/rc.unslung ]; then
  if /opt/etc/init.d/rc.unslung start; then
    /usr/bin/logger -t Entware "Successfully finished starting Entware services."
  else
    /usr/bin/logger -t Entware "ERROR: Unable to start Entware services."
  fi
fi

exit 0
```

Save the file and exit the editor (<kbd>Ctrl</kbd>+<kbd>O</kbd> then
<kbd>Ctrl</kbd>+<kbd>X</kbd> in `nano`, or <kbd>F2</kbd> then <kbd>F10</kbd>
in `mcedit`), then issue the following command to make the script executable:

```sh
/bin/chmod 0755 /opt/mount.autorun
```

The `logger` commands in the script will allow you to conveniently see from the
web admin console's "Status | Logs" page whether or not your Entware services
were successfully started any time the router turns on.

Now repeat the same process, but this time using the filename `unmount.autostop`
with these contents,...

```sh
#!/bin/sh
# SPDX-License-Identifier: BSD-2-Clause

if [ -x /opt/etc/init.d/rc.unslung ]; then
  /opt/etc/init.d/rc.unslung stop
fi

/bin/umount /opt || { /bin/umount -l /opt; sleep 10; }

exit 0
```

...and then make it executable as well with the `/bin/chmod` command.

```sh
/bin/chmod 0755 /opt/unmount.autostop
```

## Well done 🎉 

Congratulations, you've successfully completed the Entware setup process for
your Tomato-based router. We hope you find it useful and rewarding. 👍🏻 

# Installing Entware on ASUS stock firmware (a/k/a [ASUSWRT])

> 🗒️ A more
> [concise version of these instructions](./Install-on-ASUSWRT-step-by-step) is
> also available.

> ⚠️ On recent stock firmware the `script_usbmount` / `script_usbumount` NVRAM
> variables used below no longer work: the values are discarded a few seconds
> after `nvram set` / `nvram commit`, and the firmware no longer references
> them. This was
> [reported](https://www.snbforums.com/threads/asus-rt-ax3000-firmware-version-3-0-0-4-388-23403-2023-05-31.85267/#post-846078)
> from around 388_23403 (2023) and confirmed on an RT-AX95Q (ZenWiFi XT8) with
> 3.0.0.4.388_24814. On such firmware use the
> [asusware.arm init script](#alternative-asuswarearm-init-script-recent-firmware)
> method instead. The original instructions are kept for older firmware.

## Introduction

It's related to any modern ASUS router with USB port: RT-N10U, RT-N13U, RT-N15U,
RT-N16, RT-N56U, RT-N65U, RT-N66U, RT-AC66U and so on. ASUS stock firmware
partially based on TomatoUSB code, so we may use a custom start/stop scripts to
ignite external services from USB drive.

Newer versions of routers (like RT-AX88U) with recent stock firmware will show
`/opt` directory exists and is read-only. So if this is the case for you then
please continue reading for workaround. Because this is only a symbolic link
that points to `/tmp/opt` (which doesn't exist by default), all we need to do is
create/mount it and then `/opt` will work. So for the USB disk that you use,
create a partition with the label 'opt'. NTFS works with the `/tmp/opt` mount
below. An EXT2/3/4 partition also works if you mount it directly with
`mount /dev/sdX# /opt` (tested with ext3 on an RT-AX95Q, 388_24814). After
creating the partition and plugging the USB disk into your router. SSH/Telnet
into your router and type the following:

```console
# mkdir -pv /tmp/opt
  mkdir: created directory '/tmp/opt'

# blkid
  …
  /dev/sda1: LABEL="ENTWARE" UUID="01234567-89ab-cdef-0123-456789abcdef"
  …
```

That last command will show you the partitions of your USB storage drive. Look
for the 'opt' label (for the NTFS partition you created) and take note of the
`/dev/sdX#` (where X is the partition letter and # the number) of the `opt`
partition:

```sh
mount /dev/sdX# /tmp/opt
cd /root
chmod 644 .wget-hsts
```

Without doing that last command, you will get 'HSTS will be disabled' errors
when running the Entware install script below. To have `/opt` auto-mount after
reboot, you will need to create a startup script and add it to nvram so it
survives reboots.

So what we want to do first is create the startup script, to do that we will use
vi since it is the only text editor installed by default. In SSH, type
`vi /jffs/scripts/mountOpt` to create and start editing the script. Once it's
open hit the 'i' key on your keyboard, this allows us to begin editing.
Copy/Paste the following and make sure to edit `/dev/sdX#` to what you used
before to mount your `/opt` partition.

```sh
#!/bin/sh
# recreate the opt dir after every reboot
mkdir /tmp/opt
# where /dev/sdX# is your usb opt partition
mount /dev/sdX# /tmp/opt
```

_If the command_ `mount /dev/sdX# /tmp/opt` _raises an error - read-only, use
`mount /dev/sdX# /opt` (working with EXT2/3/4)

Once you have finished editing then hit the <kbd>Esc</kbd> key and type
<kbd>:</kbd>, <kbd>x</kbd> and then <kbd>Enter</kbd> to save the file and close
the text editor. Finally, these are the commands that will run the startup
script each time your USB drive is connected, which includes each time your
router boots up with your USB drive attached.

```sh
nvram set script_usbmount="/jffs/scripts/mountOpt" && nvram commit
```

You're all set! Each time your router is rebooted, it will mount `/opt` so that
Entware and the apps you install can be used. If you had to do this workaround
then you can skip the next section and go directly to deploying Entware. Good
luck!

Prepare USB disk with clean ext2/ext3/ext4 partition with some label (MYPART
label is used in script below). USB partitions will be mounted by it's label.

## Start scripts

Open a Telnet/SSH console and copy & paste the following scripts:

```sh
cat <<EOF >/tmp/script_usbmount.tmp
if [ \$1 = "/tmp/mnt/MYPART" ]; then
  ln -sf \$1 /tmp/opt
  /opt/etc/init.d/rc.unslung start
fi
EOF
nvram set script_usbmount="$(cat /tmp/script_usbmount.tmp)"

cat <<EOF >/tmp/script_usbumount.tmp
if [ \$1 = "/tmp/mnt/MYPART" ]; then
  /opt/etc/init.d/rc.unslung stop
fi
EOF
nvram set script_usbumount="$(cat /tmp/script_usbumount.tmp)"
nvram commit 
reboot
```

## Alternative: asusware.arm init script (recent firmware)

Where `script_usbmount` is ignored, the app folder mechanism used by Download
Master/Optware still works. Put a directory named `asusware.arm` at the root of
a USB partition. The suffix follows the architecture: `asusware.mipsbig` for
big-endian MIPS, plain `asusware` for mipsel. The firmware detects it and,
while exposing it as `/opt`, runs its `/opt/etc/init.d/S*` scripts through
`/usr/sbin/app_init_run.sh`: with `start` at boot/mount and `stop` at unmount.
Each script is copied to `/opt/<Sname>.1` and run as e.g.
`sh /opt/S50usb-mount-script.1 start`. For `start`, a script is skipped unless
`/opt/lib/ipkg/info/<name>.control` contains `Enabled: yes`, where `<name>` is
the script name without the `S<nn>` prefix (`S50usb-mount-script` →
`usb-mount-script`).

Minimal layout:

```
asusware.arm/
├── .asusrouter                              (empty file, must exist)
├── etc/init.d/S50usb-mount-script           (handles start/stop)
└── lib/ipkg/info/usb-mount-script.control   (must contain "Enabled: yes")
```

Create it on the auto-mounted partition (`/tmp/mnt/<LABEL>`, here a partition
labelled `opt`; adjust to yours):

```sh
cd /tmp/mnt/opt
mkdir -p asusware.arm/etc/init.d asusware.arm/lib/ipkg/info
touch asusware.arm/.asusrouter
echo "Enabled: yes" > asusware.arm/lib/ipkg/info/usb-mount-script.control
vi asusware.arm/etc/init.d/S50usb-mount-script
chmod +x asusware.arm/etc/init.d/S50usb-mount-script
```

Example `S50usb-mount-script` (set `/dev/sdX#` to your Entware partition, see
`blkid`):

```sh
#!/bin/sh
TAG=S50usb-mount-script

case "$1" in
  start)
    logger -t "$TAG" "Starting..."
    mount /dev/sdX# /opt
    # Optional: activate a swap partition
    # swapon /dev/sdY#
    /opt/etc/init.d/rc.unslung start
    ;;
  stop)
    logger -t "$TAG" "Stopping..."
    /opt/etc/init.d/rc.unslung stop
    ;;
esac
```

Reboot and check the system log. During detection the firmware unmounts and
remounts the partition holding `asusware.arm`, then runs the script:

```
asusware: umount partition /dev/sda1...
asusware: Automatically scan partition /dev/sda1...
asusware: re-mount partition /dev/sda1...
asusware: done.
S50usb-mount-script: Starting...
```

Anything mounted from that partition before this point gets unmounted, so do
the mounting inside the init script.

Tested on an RT-AX95Q (ZenWiFi XT8), 3.0.0.4.388_24814, Entware armv7sf-k3.2.
The tested folder also contained `etc/ipkg.conf`, `lib/ipkg/status` and
`lib/ipkg/lists/optware.asus`; whether they are needed was not checked.
Not tested here, but reported by jacklul: sometimes it doesn't work straight
away, and installing Download Master once on another USB stick, then swapping
back, has helped. `nvram set stop_fsck=1` skips the fsck delay at mount.

Credits: [jacklul](https://github.com/jacklul/asuswrt-scripts/tree/master/asusware-usbmount)
and [irq5](https://irq5.io/2018/12/28/extending-asuswrt-functionality-part-2/).

## Deploying Entware

First check your kernel version with `uname -rm`.
- If your kernel is 4.1 or higher and your architecture is aarch64 use either
  aarch64-k3.10 (64-bit) or armv7sf-k3.2 (32-bit) repo.
- If your kernel is 3.2 or higher and your architecture is arm use armv7sf-k3.2
  repo.
- If your kernel is 2.6.36 and your architecture is arm use armv7sf-k2.6 repo.
- If your kernel is 2.6.22 and your architecture is mipsel you can use either
  [Entware-backports](https://github.com/maurerr/Entware-backports) or legacy
  Entware-ng (deprecated) repo.

After reboot, open telnet/ssh console and type following command.
- Standard install on aarch64 4.1+ devices (RT-AC86U, RT-AX88U, e.t.c):

  ```sh
  wget -O - http://bin.entware.net/aarch64-k3.10/installer/generic.sh | sh
  ```

- Standard install on arm 3.2+ devices (RT-AC58U, e.t.c):

  ```sh
  wget -O - http://bin.entware.net/armv7sf-k3.2/installer/generic.sh | sh
  ```

- Standard install on arm 2.6.36 devices (RT-AC66U B1, RT-AC68U, RT-AC56U,
  RT-AC87U, RT-AC3200, RT-AC88U, RT-AC3100, RT-AC5300, e.t.c):

  ```sh
  wget -O - http://bin.entware.net/armv7sf-k2.6/installer/generic.sh | sh
  ```

- [Entware-backports](https://github.com/maurerr/Entware-backports) on mipsel
  2.6.22 devices (RT-N66U, RT-AC66U, RT-N16, e.t.c):

  > ❗Refer to
  > [README.md](https://github.com/maurerr/Entware-backports/blob/master/README.md)

- Entware-ng (deprecated) on mipsel 2.6.22 devices (RT-N66U, RT-AC66U, RT-N16,
  etc.):

  ```sh
  wget -O - http://pkg.entware.net/binaries/mipsel/installer/installer.sh | sh
  ```

Other arm installers can be found on the [Two types of Entware
installations](./Alternative-install-vs-standard) page.

## Cron jobs and LD_LIBRARY_PATH

Stock `/etc/profile` exports `LD_LIBRARY_PATH=/lib:/usr/lib:/lib/aarch64`, and
`crond` passes it to every `cru` job. Entware's `/opt/etc/profile` unsets it,
but only for login shells, so cron jobs running Entware binaries load the
firmware's older glibc. For example, with Python 3.13:

```
/opt/bin/python3: /lib/libc.so.6: version `GLIBC_2.27' not found (required by /opt/lib/libpython3.13.so.1.0)
```

Put `unset LD_LIBRARY_PATH` at the top of cron scripts that call Entware
binaries. Don't export `LD_LIBRARY_PATH=/opt/lib` script-wide instead: the
firmware's busybox then segfaults.

[ASUSWRT]: https://www.asus.com/us/content/asuswrt/

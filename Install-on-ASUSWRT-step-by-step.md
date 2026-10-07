# Step-by-step Entware installation on [ASUSWRT] (ASUS stock firmware)

> 🗒️ A more
> [explanatory version of these instructions](./Install-on-ASUS-stock-firmware) is
> also available.

> ⚠️ On recent stock firmware (reported from around 388_23403, 2023; confirmed
> on an RT-AX95Q (ZenWiFi XT8) with 3.0.0.4.388_24814) the `script_usbmount` /
> `script_usbumount` values are discarded after `nvram set` / `nvram commit`,
> so the startup steps below won't run. Use the
> [asusware.arm init script](./Install-on-ASUS-stock-firmware#alternative-asuswarearm-init-script-recent-firmware)
> method instead. These steps are kept for older firmware.

1. Format a USB storage drive using the Linux ext3 or ext4 filesystem. (On
   Windows, use a utility like [Rufus](https://rufus.ie/en/) or [EASEUS
   Partition Master Free](https://www.easeus.com/partition-manager/epm-free.html).
   Assign the label `ENTWARE` to your new partition once formatting is complete.
1. Insert the USB storage drive into the ASUS router.
1. Install **[Download Master](https://www.asus.com/us/support/faq/114001/)**
   via the **[web interface](http://www.asusrouter.com/)** (USB Application
   menu) of your ASUS router.
1. Enable **SSH access** via the [web interface](http://www.asusrouter.com/) of
   your ASUS router (Administration menu → System tab). While there, also enable
   the "Allow password login" option, and use the same username/password as for
   the web portal.
1. Use a suitable SSH client (e.g.
   [Putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) to
   login to your ASUS router's root shell.
1. Run the following sequence of commands:

   ```sh
   ipkg update && ipkg install nano
   chmod 0775 /tmp
   mkdir -pv /tmp/opt
   ```

1. Use the `blkid` command to determine the `/dev` address of your USB drive.

   ```console
   # blkid
     /dev/sda1: LABEL="ENTWARE" UUID="01234567-89ab-cdef-0123-456789abcdef"
     …
   ```

1. Mount your ext3/4 partition at `/tmp/opt`. The command to do so will follow
   the pattern: `mount -t <filesystem> <dev_address> /tmp/opt`, where
    _&lt;filesystem&gt;_ is either `ext3` or `ext4` to match the partition created in
   step 1 and _<dev_address>_ is the first element from the `blkid` output line
   that included `LABEL="ENTWARE"` (`/dev/sda1` in the sample output above).
1. Run the following sequence of commands:

   ```sh
   touch /root/.wget-hsts && chmod 0644 /root/.wget-hsts
   chmod 0775 /jffs && mkdir -pv /jffs/scripts
   chmod 0775 /jffs/scripts
   jsmO="/jffs/scripts/mountOpt"
   echo -e '#!/bin/sh\n# Recreate /tmp/opt on boot\nmkdir /tmp/opt\n' >"${jsmO}"
   echo -e 'OPT_PART="$(blkid -t LABEL="ENTWARE" | cut -d: -f1)"' >>"${jsmO}"
   echo -e 'mount "${OPT_PART}" /tmp/opt' >>"${jsmO}"
   chmod 0775 "${jsmO}"
   nvram set script_usbmount="${jsmO}" && nvram commit
   ```

1. Paste the script below:

   ```sh
   cat << EOF >/tmp/script_usbmount.tmp
   if [ \$1 = "/tmp/mnt/ENTWARE" ]; then
     ln -sf \$1 /tmp/opt
     /opt/etc/init.d/rc.unslung start
   fi
   EOF
   nvram set script_usbmount="$(cat /tmp/script_usbmount.tmp)"

   cat << EOF >/tmp/script_usbumount.tmp
   if [ \$1 = "/tmp/mnt/ENTWARE" ]; then
     /opt/etc/init.d/rc.unslung stop
   fi
   EOF
   nvram set script_usbumount="$(cat /tmp/script_usbumount.tmp)" && nvram commit
   reboot
   ```

1. Wait until the reboot is finished (the SSH will disconnect).
1. Reconnect to the router using SSH.
1. Select a suitable installation command below for your system:
   - aarch64 4.1:

     `wget -O - http://bin.entware.net/aarch64-k3.10/installer/generic.sh | sh`
   - armv7 3.2 (RT-AC58U):

     `wget -O - http://bin.entware.net/armv7sf-k3.2/installer/generic.sh | sh`
   - armv7 2.6 (RT-AC66U B1, RT-AC68U, RT-AC56U, RT-AC87U, RT-AC3200, RT-AC88U, RT-AC3100, RT-AC5300):

     `wget -O - http://bin.entware.net/armv7sf-k2.6/installer/generic.sh | sh`
   - mipsel (RT-N66U, RT-AC66U, RT-N16):

     `wget -O - http://pkg.entware.net/binaries/mipsel/installer/installer.sh | sh`
1. `opkg update && opkg install nano`
1. Entware is ready to use.

[ASUSWRT]: https://www.asus.com/us/content/asuswrt/

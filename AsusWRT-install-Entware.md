# AsusWRT install Entware

1.  format a usb drive as ext3 or ext4<br>
use e.g. [rufus](https://rufus.ie/en/) or [easeus partition manager](https://www.easeus.com/partition-manager/epm-free.html)<br>

2.  insert the usb drive **into the Asus router**

3.  install the **Download Manager** via the **web-interface** (USB Application) of your Asus router

4.  under administration>system, enable **SSH access** via the web-interface of your Asus router. Remember to tick "allow password login", and use the same username and password for web portal to login SSH.

5.  login to SSH using a suitable client e.g. [Putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)

6.  `ipkg update`

7.  `ipkg install nano`

8.  `cd /tmp`

9.  `mkdir opt`

10. `blkid`

11. `mount /dev/sda /tmp/opt`<br>
    run "df" to check if "sda" is your USB drive, if not, change it<br>

12. `cd /root`

13. `touch ~/.wget-hsts`

14. `chmod 644 .wget-hsts`

15. `cd /jffs` (if you "cannot cd" into it, you may need to run `chmod o+x /jffs` first to give permission)

16. `mkdir scripts`

17. `chmod 0775 ./scripts`

18. `vi ./mountOp`

**19. paste this script:**
```
#!/bin/sh
# recreate the opt dir after every reboot
mkdir /tmp/opt
# where /dev/sdX# is your usb opt partition
mount /dev/sdX# /tmp/opt
```

20. press "esc"

21. type ":x"

22. press "enter"

23. `chmod 0775 ./mountOp`

24. `nvram set script_usbmount="/jffs/scripts/mountOpt"`

25. `nvram commit`

**26. paste the script below:**

```
cat << EOF > /tmp/script_usbmount.tmp
if [ \ = "/tmp/mnt/MYPART" ]
then
ln -sf \ /tmp/opt
/opt/etc/init.d/rc.unslung start
fi
EOF
nvram set script_usbmount="cat /tmp/script_usbmount.tmp"

cat << EOF > /tmp/script_usbumount.tmp
if [ \ = "/tmp/mnt/MYPART" ]
then
/opt/etc/init.d/rc.unslung stop
fi
EOF
nvram set script_usbumount="cat /tmp/script_usbumount.tmp"

nvram commit

reboot
```


27. wait until the reboot is finished (the SSH will disconnect)

28. reconnect to the router using SSH

29. select a suitable installation command below for your system

aarch64 4.1:<br>
     `wget -O - http://bin.entware.net/aarch64-k3.10/installer/generic.sh | sh`<br>
      or<br>
     `wget -O - http://bin.entware.net/armv7sf-k3.2/installer/generic.sh | sh`<br>
<br>
    RT-AC66U B1, RT-AC68U, RT-AC56U, RT-AC87U, RT-AC3200, RT-AC88U, RT-AC3100, RT-AC5300:<br>
     `wget -O - http://bin.entware.net/armv7sf-k2.6/installer/generic.sh | sh<br>`
<br>
    RT-AC58U:<br>
     `wget -O - http://bin.entware.net/armv7sf-k3.2/installer/generic.sh | sh<br>`
<br>
    RT-N66U, RT-AC66U, RT-N16:<br>
     `wget -O - http://pkg.entware.net/binaries/mipsel/installer/installer.sh | sh<br>`
<br>

30. `opkg update`

31. `opkg install nano`

32. Entware opkg is ready to use


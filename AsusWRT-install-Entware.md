1.  format a usb drive as ext3 or etx4<br>
     use i.e. https://www.easeus.com/partition-manager/epm-free.html<br>

2.  insert the usb drive into the Asus router**

3.  install the Download Manager via the web-interface of your Asus router**

4.  enable SSH access via the web-interface of your Asus router**

5.  setup a SSH connection & login using i.e. Putty<br>
    https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html<br>

6.  i`pkg update`

7.  `ipkg install nano`

8.  `cd /tmp`

9   `mkdir opt`

10. b`lkid`

11. `mount /dev/sda /tmp/opt`<br>
    run "df" to check if "sda" is your USB drive, if not, change it<br>

12. `cd /root`

13. `touch ~/.wget-hsts`

14. `chmod 644 .wget-hsts`

15. `cd /jffs/scripts`

16. `mkdir scripts`

17. `chmod 0775 ./scripts`

18. `vi ./mountOp`

**19. paste this script:**<br>
`    #!/bin/sh`<br>
    `# recreate the opt dir after every reboot`<br>
    `mkdir /tmp/opt`<br>
    `# where /dev/sdX# is your usb opt partition`<br>
    `mount /dev/sdX# /tmp/opt`<br>

20. press "esc"

21. type ":x"

22. press ënter"

23 `chmod 0775 ./mountOp`

24. `nvram set script_usbmount="/jffs/scripts/mountOpt"`

25. `nvram commit`

**26. paste the srcipt below:**

`cat << EOF > /tmp/script_usbmount.tmp`<br>
`if [ \ = "/tmp/mnt/MYPART" ]`<br>
`then`<br>
`ln -sf \ /tmp/opt`<br>
`/opt/etc/init.d/rc.unslung start`<br>
`fi`<br>
`EOF`<br>
`nvram set script_usbmount="`cat /tmp/script_usbmount.tmp`"`<br>
<br>
`cat << EOF > /tmp/script_usbumount.tmp`<br>
`if [ \ = "/tmp/mnt/MYPART" ]`<br>
`then`<br>
`/opt/etc/init.d/rc.unslung stop`<br>
`fi`<br>
`EOF`<br>
`nvram set script_usbumount="`cat /tmp/script_usbumount.tmp`"`<br>
<br>
`nvram commit `<br>
`reboot`<br>
<br>
27. wait until the reboot is finished

28. reconnnect to the router using SSH

29. aarch64 4.1|+:<br>
     `wget -O - http://bin.entware.net/aarch64-k3.10/installer/generic.sh | sh`<br>
      or<br>
     `wget -O - http://bin.entware.net/armv7sf-k3.2/installer/generic.sh | sh`<br>
<br>
    RT-AC66U B1, RT-AC68U, RT-AC56U, RT-AC87U, RT-AC3200, RT-AC88U, RT-AC3100, RT-AC5300:<br>
     `wget -O - http://bin.entware.net/armv7sf-k2.6/installer/generic.sh | sh`<br>
<br>
    RT-AC58U:<br>
     `wget -O - http://bin.entware.net/armv7sf-k3.2/installer/generic.sh | sh`<br>
<br>
    RT-N66U, RT-AC66U, RT-N16:<br>
     `wget -O - http://pkg.entware.net/binaries/mipsel/installer/installer.sh | sh`<br>
<br>
30. `opkg update`

31. `opkg install nano`

32. finished
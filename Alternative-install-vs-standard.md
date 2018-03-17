There are two types of installation scripts in Entware - standard (or generic) and alternative.

In many cases one can select the appropriate script to install entware. In standard installation all users in entware and firmware are common. In alternative installations entware users are independent from firmware users. In alternative installation entware comes with root user with password 12345. To edit users, groups, password in this case (alternative installation) entware version of busybox is automatically installed. Use `/opt/bin/passwd`, `/opt/sbin/adduser`, `/opt/sbin/addgroup`.... to manipulate entware users. Adding users and groups is usefull for packages that require special users and groups to run. For android and keenetic routers alternative installation is the only possible method to install Entware.

**NOTE1** To take full benefits of alternative installation it is recommended to install Entware version of ssh server (dropbear or openssh-server) and use it on nonstandard port. Alternative installation in this case fixes console screen blinking for arm QNAP NASes for example.

**NOTE2** Entware busybox version can in some rare cases interfear with firmware, because busybox applets in firmware and entware may be compiled with different options. Busybox from Entware can be also installed for standard (generic) installations. It has many applets that are usually missing in firmware.

**NOTE3** Technical differences between standard and alternative installations is simple. In standard case `/opt/etc/passwd` is a symlink to `/etc/passwd` file. In alternative case it is a separate file that belongs to entware. This rule also applies to group, shadow and some other files.

**NOTE4** Scripts to install entware
* aarch64 (kernel >= 3.10)
* generic or standard install script - http://bin.entware.net/aarch64-k3.10/installer/generic.sh
* alternative - http://bin.entware.net/aarch64-k3.10/installer/alternative.sh

* armv5 (kernel >= 3.2)
* generic - http://bin.entware.net/armv5sf-k3.2/installer/generic.sh
* alternative - http://bin.entware.net/armv5sf-k3.2/installer/alternative.sh

* armv7 (kernel >= 3.2)
* generic  - http://bin.entware.net/armv7sf-k3.2/installer/generic.sh
* alternative - http://bin.entware.net/armv7sf-k3.2/installer/alternative.sh

* armv7 (kernel >= 2.6.36)
* generic - http://bin.entware.net/armv7sf-k2.6/installer/generic.sh
* alternative - http://bin.entware.net/armv7sf-k2.6/installer/alternative.sh

* mips (kernel >= 3.4)
* generic - http://bin.entware.net/mipssf-k3.4/installer/generic.sh
* alternative - http://bin.entware.net/mipssf-k3.4/installer/alternative.sh

* mipsel (kernel >= 3.4)
* generic - http://bin.entware.net/mipselsf-k3.4/installer/generic.sh
* alternative - http://bin.entware.net/mipselsf-k3.4/installer/alternative.sh

* x64 (kernel >= 3.2)
* generic - http://bin.entware.net/x64-k3.2/installer/generic.sh
* alternative - http://bin.entware.net/x64-k3.2/installer/alternative.sh

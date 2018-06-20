## Introduction

I used the described procedure to install Entware on my NAS542 with firmware version 5.21

## Installing Entware

**1**. First create a file named `USRPKG_DEPS_START` under `/i-data/.system/zy-pkgs` and make it executable. Put a line in that file called `entware`. This is the name of the script that the system will run when it boots.
```
touch /i-data/.system/zy-pkgs/USRPKG_DEPS_START
chmod +x /i-data/.system/zy-pkgs/USRPKG_DEPS_START
echo entware > /i-data/.system/zy-pkgs/USRPKG_DEPS_START
```

**2**. Now create the script that creates the directories `/opt` and starts Entware. This script has to be placed in `/i-data/.system/zy-pkgs/` in order to be executed. The content of the script is as follows:

```
#!/bin/sh

mkdir -p /i-data/da290f2e/opt > /dev/null 2>&1
mkdir -p /opt
mount -o bind /i-data/da290f2e/opt /opt
/opt/etc/init.d/rc.unslung start
exit 0
```

**3**. Reboot your NAS. After it has booted run the command `mount` and check if you have the line bellow. This will mean the steps above worked for you and you can continue with the installation of Entware.

```
/i-data/da290f2e/opt on /opt type none (rw,bind)
```

**4**. To install Entware on the device run the installation script:
```
wget -O - http://bin.entware.net/armv7sf-k3.2/installer/generic.sh | /bin/ash
```
**5**. One last thing is to modify the PATH variable to include  `/opt/bin` and `/opt/sbin`. I use the following code to do that. It is not the best way, because it has to be done again on every login. Probably a script to modify `/etc/profile` at boot time will do it.
```
#!/bin/sh

echo Setting new PATH
PATH=$PATH:/opt/bin:/opt/sbin
echo $PATH
export PATH
```
**6**. That's it. Now you can use `opkg` to install packages. The repo of the packages with description is at [Entware Packages](https://bin.entware.net/armv7sf-k3.2/Packages.html)

TO DO: One last thing will be to create a file `USRPKG_DEPS_SHUTDOWN` under `/i-data/.system/zy-pkgs` and put another script in it with command `/opt/etc/init.d/rc.unslung stop`. In this way Entware will be shut down when the device shuts down.
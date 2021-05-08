## Introduction

From now on, you can secure connection between Entware repo and your device(s) by switching from HTTP to HTTPS. 
This feature can be useful for users, who concern downloading binaries via HTTP as a bad idea.

## Installation

`opkg` package manager uses `wget` to fetch packages from repo, so you need full-blown `wget` with HTTPS support:
```
opkg install wget-ssl ca-certificates
```
Open `/opt/etc/opkg.conf` with your favorite text editor and replace `http://bin.entware.net/…` address by  `https://bin.entware.net/…`.

## Using opkg

The system PATH variable may need to be reordered, This is because, for many systems, the paths to Entware binaries may be at the end of the PATH variable. Because `opkg` calls `wget`, the shell might use the system's `wget` instead of Entware's `wget` (`wget` returned 1, not a http or ftp URI).

If it is not possible to permanently change the default PATH variable (read-only filesystem), one has to adjust the current shell PATH every time. You can store the modified PATH variable somewhere and then import it whenever you want, for example:

Take a look at your current shell paths

```
# $PATH
-sh: /bin:/usr/bin:/sbin:/usr/sbin:/jffs/sbin:/jffs/bin:/jffs/usr/sbin:/jffs/usr/bin:/opt/sbin:/opt/bin:/opt/usr/sbin:/opt/usr/bin
```

Reorder them and form the "export PATH=" line, and use echo to write that to a file, like /opt/PATH

```
# echo export PATH=/opt/sbin:/opt/bin:/opt/usr/sbin:/opt/usr/bin:/bin:/usr/bin:/sbin:/usr/sbin:/jffs/sbin:/jffs/bin:/jffs/usr/sbin:/jffs/usr/bin: > /opt/PATH
```

Whenever you need the shell to prioritize Entware, you can quickly change it

`# source /opt/PATH`

To bring it back to normal, start a new shell or restart the current one

Now `opkg` should secure connection to repo:

```
# opkg update
Downloading https://bin.entware.net/mipselsf-k3.4/Packages.gz
Updated list of available packages in /opt/var/opkg-lists/entware
```

## Links

* HTTPS wiki page - https://en.wikipedia.org/wiki/HTTPS
* Basic opkg usage - https://github.com/Entware/Entware/wiki#using-repo
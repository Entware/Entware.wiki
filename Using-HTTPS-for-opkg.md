## Introduction

From now on, you can secure connection between Entware repo and your device(s) by switching from HTTP to HTTPS. 
This feature can be useful for users, who concern downloading binaries via HTTP as a bad idea.

## Installation

`opkg` package manager uses `wget` to fetch packages from repo, so you need full-blown `wget` with HTTPS support:
```
opkg install wget ca-certificates
```
Open `/opt/etc/opkg.conf` with your favorite text editor and replace `http://bin.entware.net/…` address by  `https://bin.entware.net/…`.

## Using opkg

Now `opkg` should secure connection to repo:

```
# opkg update
Downloading https://bin.entware.net/mipselsf-k3.4/Packages.gz
Updated list of available packages in /opt/var/opkg-lists/entware
```

## Links

* HTTPS wiki page - https://en.wikipedia.org/wiki/HTTPS
* Basic opkg usage - https://github.com/Entware/Entware/wiki#using-repo
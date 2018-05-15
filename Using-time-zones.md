## Introduction

If some of Entware daemons uses GMT time instead of local time, you may fix it by following this manual.


## Using time zones in Entware

List available time zone packages:
```
opkg list zoneinfo*
```
Install desired one:
```
opkg install zoneinfo-europe
```
Create `/opt/etc/localtime` symlink to chosen time zone:
```
ln -sf /opt/share/zoneinfo/Europe/Moscow  /opt/etc/localtime 
```

## Links

* GNU C Library: TZ variable - http://www.gnu.org/software/libc/manual/html_node/TZ-Variable.html
## Introduction

If some Entware daemons uses GMT time instead of local time, you can fix it by following these instructions:

## Using time zones in Entware

List available time zone packages:

```sh
opkg list zoneinfo*
```

Install desired one:

```sh
opkg install zoneinfo-europe
```

Create `/opt/etc/localtime` symlink to the chosen time zone:

```sh
ln -sf /opt/share/zoneinfo/Europe/Moscow /opt/etc/localtime 
```

## Links

* GNU C Library: TZ variable - http://www.gnu.org/software/libc/manual/html_node/TZ-Variable.html
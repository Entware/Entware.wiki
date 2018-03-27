## Introduction

[OwnCloud](https://owncloud.org/) provides universal access to your files via the web, computer or mobile devices — wherever you are. 


## Requirements

* Ability to open TCP81 port to access ownCloud from internet. 


## Installation

* Install necessary packages:
```
opkg install \
bzip2 \
php7-cgi \
lighttpd-mod-fastcgi \
lighttpd-mod-access \
php7-mod-ctype \
php7-mod-curl \
php7-mod-dom \
php7-mod-fileinfo \
php7-mod-gd \
php7-mod-hash \
php7-mod-iconv \
php7-mod-json \
php7-mod-mbstring \
php7-mod-pdo \
php7-mod-pdo-sqlite \
php7-mod-session \
php7-mod-simplexml \
php7-mod-sqlite3 \
php7-mod-xml \
php7-mod-xmlwriter \
php7-mod-xmlreader \
php7-mod-zip
```
   For owncloud 10.0.7,need install php7-openssl and php7-mod-intl.

* Download and unpack ownCloud files:
```
wget -O - http://download.owncloud.org/community/owncloud-8.2.1.tar.bz2 | \
bzip2 -cd | tar -xvC /opt/share/www/
```
* Add following strings at the end of `/opt/etc/lighttpd/conf.d/owncloud.conf`:
```
server.port = 81

fastcgi.server = (
  ".php" =>
    ( "localhost" =>
      ( "socket" => "/tmp/php-fcgi.sock",
        "bin-path" => "/opt/bin/php-fcgi",
        "max-procs" => 1,
        "bin-environment" =>
          ( "PHP_FCGI_CHILDREN" => "2",
            "PHP_FCGI_MAX_REQUESTS" => "1000"
          )
        )
     )
 )

$HTTP["url"] =~ "^/owncloud/data/" {
  url.access-deny = ("")
}

$HTTP["url"] =~ "^/owncloud($|/)" {
  dir-listing.activate = "disable"
}
```
* Edit `/opt/etc/php.ini`:
```
upload_max_filesize = 100M
post_max_size = 100M
memory_limit = 32M
```
* Start lighttpd:
```
/opt/etc/init.d/S80lighttpd start
```

## Using Owncloud

Open `http://<ip address of device>:81/owncloud` and create new account. You can access your files via Web interface or [Desktop/Mobile clients](https://owncloud.org/install/#install-clients).
## Upgrade Owncloud
   If use the occ upgrade,we should chang the first line of /opt/share/www/owncloud/occ to '#!/usr/bin/env php-cli'  
   For upgrade,we maybe put the data dir in the non-owncloud dir.

* https://doc.owncloud.org/server/10.0/admin_manual/maintenance/upgrade.html
* https://docs.nextcloud.com/server/10/admin_manual/maintenance/manual_upgrade.html  


## Links

* ownCloud project page - https://owncloud.org/
* ownCloud on asuswrt-merlin - http://www.snbforums.com/threads/how-to-owncloud-on-router.10403/
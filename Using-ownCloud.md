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
php7-cli \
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
php7-mod-openssl \
php7-mod-intl \
php7-mod-zip
```

* Download and unpack ownCloud files. Alternatively, get the Nextcloud server package.
```
wget -O - http://download.owncloud.org/community/owncloud-10.2.1.tar.bz2 | \
bzip2 -cd | tar -xvC /opt/share/www/
```


* Add following strings at the end of `/opt/etc/lighttpd/lighttpd.conf`:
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

### Using the `occ` Command

ownCloud’s occ command (ownCloud console) is ownCloud’s command-line interface. You can perform many common server operations with occ, such as installing and upgrading ownCloud, managing users and groups, encryption, passwords, LDAP setting, and more.

It's located at `/opt/share/www/owncloud/occ`. For Entware, you need to change the first line to
```
#!/usr/bin/env php-cli
```

## Upgrade Owncloud

Move your data and config out of the owncloud directory before upgrading.
For more info, see

* https://doc.owncloud.org/server/10.0/admin_manual/maintenance/upgrade.html
* https://docs.nextcloud.com/server/10/admin_manual/maintenance/manual_upgrade.html  

## Setup SSL
Instead of using port 81, you can setup HTTPS on port 443 with LetsEncrypt based on these instructions: https://redmine.lighttpd.net/projects/lighttpd/wiki/HowToSimpleSSL.

## Advanced: improving performance

### Redis cache
Install redis and start the redis server.
```
opkg install redis php7-pecl-redis
/opt/etc/init.d/S70redis start
```
Add this snippet to `/opt/share/www/owncloud/config/config.php`
```
  'memcache.locking' => '\OC\Memcache\Redis',
  'memcache.local' => '\OC\Memcache\Redis',
  'redis' => [
    'host' => 'localhost',
    'port' => '6379',
  ],
```
After browsing around a bit in ownCloud, verify that the redis cache is in use with
```
redis-cli keys "*"
```

## Links

* ownCloud project page - https://owncloud.org/
* ownCloud on asuswrt-merlin - http://www.snbforums.com/threads/how-to-owncloud-on-router.10403/
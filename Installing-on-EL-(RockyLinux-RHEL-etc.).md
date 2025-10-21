# Installing on Enterprise Linux derivatives (Fedora, RHEL, etc.)

## Packages

```
dnf install wget nginx php-cli php-common php-fpm php-pecl-memcache php-pecl-memcached php-ldap php-process php-xml memcached
systemctl enable --now memcached
```

## Installation

```
# Download (use latest version from tags)
cd /tmp
wget https://github.com/benapetr/dnsphpadmin/releases/download/2.0.1/dnsphpadmin_2.0.1.tar.gz

tar -xf dnsphpadmin_2.0.1.tar.gz

# Move to your http root
mv dnsphpadmin_2.0.1 /var/www/html/dns
cd /var/www/html/dns

# Modify config.php afterwards - configure your DNS zones
cp config.default.php config.php
```
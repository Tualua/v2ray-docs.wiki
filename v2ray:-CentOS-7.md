# Configure CentOS 7

## NTP

    yum -y install ntp
    systemctl enable ntpd
    systemctl start ntpd
## Configure firewalld
### Allow access to Webmin from external networks

    firewall-cmd --permanent --zone=external --change-interface=ens160
    firewall-cmd --permanent --new-service=webmin
    firewall-cmd --permanent --service=webmin --add-port=10000/tcp
    firewall-cmd --permanent --zone=external --add-service=webmin

### Allow access to HTTP and HTTPS ports

    firewall-cmd --permanent --zone=external --add-service=http
    firewall-cmd --permanent --zone=external --add-service=https

## Configure additional repositories

    rpm --import https://www.elrepo.org/RPM-GPG-KEY-elrepo.org
    yum -y install yum-utils epel-release 
    yum -y install https://rpms.remirepo.net/enterprise/remi-release-7.rpm
    yum -y install https://www.elrepo.org/elrepo-release-7.0-3.el7.elrepo.noarch.rpm

## Install Apache

    yum -y install httpd

## Install PHP 7.3

    yum-config-manager --enable remi-php73
    yum -y --enablerepo=remi-php73 install php

## Install certbot
    yum -y install certbot

## V2Ray
### Install v2ray
    cd ~
    wget https://install.direct/go.sh
    bash ./go.sh
#### Output

    Installing V2Ray v4.18.0 on x86_64
    Downloading V2Ray: https://github.com/v2ray/v2ray-core/releases/download/v4.18.0/v2ray-linux-64.zip
      % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                     Dload  Upload   Total   Spent    Left  Speed
    100   608    0   608    0     0    540      0 --:--:--  0:00:01 --:--:--   540
    100 10.5M  100 10.5M    0     0   715k      0  0:00:15  0:00:15 --:--:--  663k
    Updating software repo
    Installing unzip
    Extracting V2Ray package to /tmp/v2ray.
    Archive:  /tmp/v2ray/v2ray.zip
      inflating: /tmp/v2ray/config.json
       creating: /tmp/v2ray/doc/
      inflating: /tmp/v2ray/doc/readme.md
      inflating: /tmp/v2ray/geoip.dat
      inflating: /tmp/v2ray/geosite.dat
       creating: /tmp/v2ray/systemd/
      inflating: /tmp/v2ray/systemd/v2ray.service
       creating: /tmp/v2ray/systemv/
      inflating: /tmp/v2ray/systemv/v2ray
      inflating: /tmp/v2ray/v2ctl
     extracting: /tmp/v2ray/v2ctl.sig
      inflating: /tmp/v2ray/v2ray
     extracting: /tmp/v2ray/v2ray.sig
      inflating: /tmp/v2ray/vpoint_socks_vmess.json
      inflating: /tmp/v2ray/vpoint_vmess_freedom.json
    PORT:xxxxx
    UUID:xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
    Created symlink from /etc/systemd/system/multi-user.target.wants/v2ray.service to /etc/systemd/system/v2ray.service.
    V2Ray v4.18.0 is installed.

### Configure v2ray
    # cat /etc/v2ray/config.json
    {
      "log" : {
          "access": "/var/log/v2ray/access.log",
          "error": "/var/log/v2ray/error.log",
          "loglevel": "warning"
      },
      "inbounds": [{
        "port": 35730,
        "listen": "127.0.0.1",
        "protocol": "vmess",
        "settings": {
          "clients": [
            { #User UUID - use https://www.uuidgenerator.net/ to create
              "id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
              "level": 1,
              "alterId": 64
            }      
          ]
        },
        "streamSettings": {
            "network": "ws",
            "wsSettings": {
            "path": "/ray"
            }
          }
      }],
      "outbounds": [{
        "protocol": "freedom",
        "settings": {}
      },{
        "protocol": "blackhole",
        "settings": {},
        "tag": "blocked"
      }],
      "routing": {
        "rules": [
          {
            "type": "field",
            "ip": ["geoip:private"],
            "outboundTag": "direct"
          }
        ]
      }
    }

## Configure Apache
### Create directory structure for website

    mkdir -p /var/www/host.domain.tld/public_html
    chown -R apache:apache /var/www/

### Create virtual host

     nano /etc/httpd/conf.d/host.domain.tld.conf

Edit file

    <VirtualHost *:80>
        ServerName host.domain.tld
        ServerAdmin admin@host.domain.tld
        DocumentRoot /var/www/host.domain.tld/public_html
        <Directory /var/www/host.domain.tld/public_html>
            Options -Indexes +FollowSymLinks
            AllowOverride All
        </Directory>
        ErrorLog /var/log/httpd/host.domain.tld-error.log
        CustomLog /var/log/httpd/host.domain.tld-access.log combined
    </VirtualHost>
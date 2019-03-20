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
    yum -y install certbot python2-certbot-apache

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

Check syntax

    httpd -t

Start and enable httpd

    systemctl enable httpd
    systemctl start httpd

Check website by opening http://host.domain.tld in browser

## Configure SSL

     certbot --apache -d host.domain.tld

Enter your email, agree with ToS and decide, would you be willing to share your email address with the Electronic Frontier
Foundation and choose no redirect when certbot asks you to choose whether or not to redirect HTTP traffic to HTTPS

Check renewal procedure
    
    certbot renew --dry-run

If everything is OK create cron job

    crontab -e

Add following

    30 2 * * * /usr/bin/certbot renew >> /var/log/letsencrypt/le-renew.log

Save and exit (it is vim, so press ESC, input :wq and press ENTER)

Check your website - https://host.domain.tld

Edit host.domain.tld-le-ssl.conf

    nano /etc/httpd/conf.d/host.domain.tld-le-ssl.conf

Make it look like this. Change domain name, port number, log and certificate files path according to your requirements

    <IfModule mod_ssl.c>
    <VirtualHost *:443>
        ServerName host.domain.tld
        ServerAdmin admin@host.domain.tld
        ErrorLog /var/log/httpd/v2ray_host.domain.tld-error.log
        CustomLog /var/log/httpd/v2ray_host.domain.tld-access.log combined
        Include /etc/letsencrypt/options-ssl-apache.conf

        RewriteEngine On
        RewriteCond %{HTTP:Upgrade} =websocket [NC]
        RewriteRule /(.*)           ws://localhost:35730/$1 [P,L]
        RewriteCond %{HTTP:Upgrade} !=websocket [NC]
        RewriteRule /(.*)           http://localhost:80/$1 [P,L]

        SSLProxyEngine On
        Proxypass /ray http://127.0.0.1:35730
        ProxyPassReverse /ray http://127.0.0.1:35730

        SSLCertificateFile /etc/letsencrypt/live/host.domain.tld/cert.pem
        SSLCertificateKeyFile /etc/letsencrypt/live/host.domain.tld/privkey.pem
        SSLCertificateChainFile /etc/letsencrypt/live/host.domain.tld/chain.pem

    </VirtualHost>
    </IfModule>

Edit options-ssl-apache.conf

    nano /etc/letsencrypt/options-ssl-apache.conf

Change to following

    SSLProtocol             -All +TLSv1.2
    SSLCipherSuite          HIGH:!aNULL:!MD5

Test config syntax and restart httpd

    httpd -t
    systemctl restart httpd

Configure seLinux to allow httpd scripts and modules to connect to the network

    setsebool -P httpd_can_network_connect 1

Et voilà - it works!
# Configure CentOS 7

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

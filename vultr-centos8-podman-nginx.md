dnf update 
reboot
dnf install nano mc wget podman nginx
systemctl enable nginx
systemctl start nginx

firewall-cmd --permanent --zone=public --add-service=http
firewall-cmd --permanent --zone=public --add-service=https
firewall-cmd --reload

redirect

mkdir /etc/v2ray
nano /etc/v2ray/config.json

paste config

podman run -d --name v2ray -v /etc/v2ray:/etc/v2ray -p 10539:10539 v2ray/official  v2ray -config=/etc/v2ray/config.json

firewall-cmd --permanent --zone=trusted --add-interface=cni-podman0
firewall-cmd --permanent --zone=public --add-masquerade
firewall-cmd --reload

podman exec v2ray ping www.google.com

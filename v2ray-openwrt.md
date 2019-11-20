dnsmasq-full_2.80-1.4_mipsel_24kc.ipk
libgmp_6.1.2-1_mipsel_24kc.ipk
libnettle_3.4-1_mipsel_24kc.ipk
kmod-nfnetlink_4.14.151-1_mipsel_24kc.ipk
kmod-ipt-ipset_4.14.151-1_mipsel_24kc.ipk
libnfnetlink_1.0.1-1_mipsel_24kc.ipk
kmod-nf-conntrack-netlink_4.14.151-1_mipsel_24kc.ipk
libmnl_1.0.4-1_mipsel_24kc.ipk
libnetfilter-conntrack_2017-07-25-e8704326-1_mipsel_24kc.ipk

opkg install dnsmasq-full --download-only 
opkg remove dnsmasq odhcpd-ipv6only 
opkg install dnsmasq-full --cache . 
rm /etc/config/dhcp
mv /etc/config/dhcp-opkg /etc/config/dhcp
rm *.ipk

v2ray-core:

ca-bundle

luci-app-v2ray:
opkg install ip-tiny
opkg install libipset
opkg install ipset
opkg install kmod-ipt-tproxy
opkg install iptables-mod-tproxy
opkg install resolveip

uci: Parse error (section of different type overwrites prior section with same name) at line 128, byte 50
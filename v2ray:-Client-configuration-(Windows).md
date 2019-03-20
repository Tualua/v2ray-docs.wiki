# v2ray - Windows client configuration

### Download client

Grab latest v2ray-core from https://github.com/v2ray/v2ray-core/releases (32-bit or 64-bit, depending on your Windows version)

Grab latest release of v2rayN from https://github.com/2dust/v2rayN/releases

## ATTENTION

If you are behind sophisticated firewall like Golden Shield aka Great China Firewall, you may need either use another VPN service to download these files or download them to your own server first! If you followed my guide how to setup v2ray server on CentOS 7, you can do following:

#### ssh to your v2ray server

#### Download v2ray-core and v2rayN to public_html folder

    cd /var/www/host.domain.tld/public_html/
    wget https://github.com/v2ray/v2ray-core/releases/download/v4.18.0/v2ray-windows-64.zip
    wget https://github.com/2dust/v2rayN/releases/download/2.25/v2rayN.zip
    chown -R apache:apache ./*

#### Grab them from your client computer

    https://host.domain.tld/v2rayN.zip
    https://host.domain.tld/v2ray-windows-64.zip

### Unpack v2rayN and v2ray-core to the same folder (Desktop\v2rayN for example)
Run `v2rayN.exe`
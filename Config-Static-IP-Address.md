# dhcpcd (RPiOS default)
Edit `/etc/dhcpcd.conf` with the following configuration
```yaml
interface <interface name>  # eth0 for wired connection, wlan0 for wireless
static ip_address=<desired ip address, eg, 192.168.0.111/24>  # STATIC_IP 
static routers=<network gateway, eg, 192.168.0.1>  # ROUTER_IP
static domain_name_servers=<eg, 161.31.28.25>  # DNS_IP, can be found in /etc/resolv.conf
```

# nmcli (recommend for RPiOS)
Needs to be enabled using `sudo raspi-config`.
1. To connect to a (wifi) network:
```bash
sudo nmcli dev wifi connect <network-ssid> password "<network-password>"
```
2. To set static IP address:
```bash
sudo nmcli con mod <network ssid> ipv4.addresses <desired ip address, eg, 192.168.0.111/24>
sudo nmcli con mod <network ssid> ipv4.gateway <gateway/router address, e.g. 192.168.0.1>
sudo nmcli con mod <network ssid> ipv4.dns “8.8.8.8”
sudo nmcli con mod <network ssid> ipv4.method manual
```

# networkd (recommend for Ubuntu)
1. Edit netplan configuration file: `sudo nano /etc/netplan/50-cloud-init.yaml`. The following is a template, make sure to edit contents in "<>" brackets.
```yaml
# This file is generated from information provided by the datasource.  Changes
# to it will not persist across an instance reboot.  To disable cloud-init's
# network configuration capabilities, write a file
# /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg with the following:
# network: {config: disabled}
network:
    ethernets:
        eth0:
            dhcp4: true
            optional: true
    version: 2
    wifis:
        wlan0:
            addresses:  # static ip
                - <ip address, eg, 192.168.0.111/24>  # set last digit to a number between 2 and 200
            gateway4: <gateway/router address, eg, 192.168.0.1> 
            nameservers:
                addresses: 8.8.8.8  #  you need these to connect to the internet
            optional: true
            access-points:
                "<networ ssid>":
                    password: "<network password>"
```  
2. Apply the changes
```bash
sudo netplan apply
```
# dhcpcd

# nmcli
1. To connect to a (wifi) network:
```bash
sudo nmcli dev wifi connect <network-ssid> password "<network-password>"
```
2. To set static IP address:
```bash
sudo nmcli con mod <network-ssid> ipv4.addresses <desired ip address, e.g. 192.168.0.111/24>
sudo nmcli con mod <network-ssid> ipv4.gateway <gateway/router address, e.g. 192.168.0.1>
sudo nmcli con mod <network-ssid> ipv4.dns “<dns, e.g. 8.8.8.8>”
sudo nmcli con mod <network-ssid> ipv4.method manual
```

## networkd (Ubuntu)
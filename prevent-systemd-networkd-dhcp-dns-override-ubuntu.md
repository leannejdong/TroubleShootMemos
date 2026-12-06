# Preventing systemd-networkd DHCP Overwrites on Domain-Joined Ubuntu (ens33)

Overrides catch-all `systemd-networkd` DHCP (`zzzz-dracut-default.network`) and aligns `ens33` static IP, DNS (`192.168.0.1`), and search domain (`carbon.com`) for `carbon.com` domain servers.

## Commands for Preventing This on Future Servers & VMs
Use these on a new Ubuntu VM/server before joining Active Directory so systemd-networkd doesn't grab an unwanted DHCP lease, RequiredForOnline=no avoids boot delays, and DNS/search domains are explicitly set:

### 1. Create an explicit systemd-networkd override for your domain NIC (replace ens33 and values as needed)
```
sudo tee /etc/systemd/network/10-ens33.network >/dev/null <<'EOF'
[Match]
Name=ens33

[Link]
RequiredForOnline=no

[Network]
DHCP=no
DNS=192.168.0.1
Domains=carbon.com
EOF
```

### 2. Ensure the NetworkManager profile for ens33 matches and doesn't grab unintended interfaces
```
sudo nmcli connection modify "ens33" \
  connection.interface-name ens33 \
  ipv4.method manual \
  ipv4.addresses "192.168.0.10/24" \
  ipv4.dns "192.168.0.1" \
  ipv4.dns-search "carbon.com" \
  ipv4.ignore-auto-dns yes \
  connection.autoconnect yes
```

### 3. Apply and reboot, then run post-boot verification
```
sudo systemctl restart systemd-networkd systemd-resolved
sudo nmcli connection up "ens33"
sudo reboot
```

Post-boot verification checklist to run after the reboot:
```
networkctl status ens33
resolvectl status ens33
resolvectl query carbon.com
```

## Summary of the Commands Used to Fix usual DNS Issue

Later

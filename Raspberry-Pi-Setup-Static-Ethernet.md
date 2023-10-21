# Setting up Static Ethernet for a new Raspberry Pi

### Ubuntu Server 20.04 and Above
 - create a new file (or edit if it already exists) at `/etc/netplan/01-netcfg.yaml`, with the following added contents under network (spacing, indentation [2 or 4 spaces] and spelling are very important!):
```
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:
      dhcp4: false
      dhcp6: false
      addresses: [10.207.210.101/24]
```
 - finally, run:
```
sudo netplan generate
sudo netplan apply
reboot
```
# Setting up Wifi for a new Raspberry Pi

### Ubuntu Server 20.04 and Above

 - burn image of Ubuntu server 20.04 onto SD card (use Raspberry Pi Imager)
 - boot RasPi with keyboard and HDMI monitor attached
 - create new file at `/etc/cloud/cloud.cfg.d/99-disable-network-config.cfg`
    - write single line: `network: {config: disabled}`
 - create a new file (or edit if it already exists) at `/etc/netplan/01-netcfg.yaml`, with the following added contents under network (spacing, indentation [2 or 4 spaces] and spelling are very important!):
```
network:
  version: 2
  renderer: networkd
  wifis:
    wlan0:
      dhcp4: true
      dhcp6: true
      optional: true
      access-points: 
        "******":
          password: "**********"
```
 - finally, run:
```
sudo netplan generate
sudo netplan apply
reboot
```
 - when wifi and internet access are available, make sure to install the following:
```
sudo apt-get install make cmake
sudo apt-get install net-tools
sudo apt-get install avahi-daemon
```

### Enabling i2c without needing sudo
```
sudo usermod -aG i2c $USER
```
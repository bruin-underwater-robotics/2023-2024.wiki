# Setting up a new Username and Hostname for a new Raspberry Pi

### Ubuntu Server 20.04 and Above

##### Set the New Hostname
 - to set the new hostname (changing it from `ubuntu`), you simply have to run the following commands:
```
sudo hostnamectl set-hostname platypus
```
 - you then edit the `/etc/hosts` file and replace any instances of the old name with the new name
 - finally, reboot with `sudo reboot`

##### Set the New Username
 - to set the new username (changing it from `ubuntu`), first set the password for the `root` account (keep it the same as the regular username password):
```
sudo passwd root 
```
 - exit the userspace with `exit`
 - login to the root userspace with `root` and your previously set password
 - then change the username with the following command:
```
usermod -l whoiuser -d /home/whoiuser  -m ubuntu
```
 - and change the groupname with the following command:
```
groupmod -n whoiuser ubuntu
```
 - finally, exit the root userspace with `exit`, and login with the new username
## Download the pigpio library following the instructions [here](http://abyz.me.uk/rpi/pigpio/download.html)

# Method 1 #

1. Paste this into a terminal

```
sudo systemctl enable pigpiod

```

### Tutorial based on [this](https://raspberrypi.stackexchange.com/questions/70568/how-to-run-pigpiod-on-boot)

# Method 2 #

1. SSH into the RasPi or use a screen
2. Navigate to home directory with:
3. Create a file called rc.local in /etc with:
```
sudo nano /etc/rc.local
```
c
```
#!/bin/sh -e
sudo pigpiod
exit 0
```

5. Save
6. Give permissions:

```
sudo chmod +x /etc/rc.local
```
7. Reboot to test

### Tutorial based on [this](https://askubuntu.com/questions/956237/run-terminal-sudo-command-at-startup)
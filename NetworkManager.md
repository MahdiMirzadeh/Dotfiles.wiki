<img src="https://raw.githubusercontent.com/mahdymirzade/mahdymirzade/main/assets/dotfiles/networkmanager.gif">

[networkmanager](https://wiki.gnome.org/Projects/NetworkManager) is a network connection manager and user applications.

## Installation
**Using pacman:**
```
$ pacman -S networkmanager \
network-manager-applet
```
**Using install.sh:**
```
$ ./install.sh install network
```

## Enable Service
```
$ systemctl enable NetworkManager
```

## Start Service
If it didn't Start - Without Reboot:
```
$ systemctl start NetworkManager
```
<img src="https://raw.githubusercontent.com/mahdymirzade/mahdymirzade/main/assets/dotfiles/picom.gif">

[Picom](https://github.com/yshui/picom) is a X compositor which is forked from the original [Compton](https://github.com/chjj/compton) because it seems to have become unmaintained.

## Installation
**Using pacman:**
```
$ pacman -S picom
```
**Using dot.sh:**
```
$ ./dot.sh install picom
```
## Confuration
**If you used pacman:**
```
$ ./dot.sh config picom
```
**If you used dot.sh:**
> No need for extra config, it will install config files within the last command.
## Start Service
If it didn't Start - Without Reboot:
```
$ picom -b
```
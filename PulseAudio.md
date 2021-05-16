<img src="https://raw.githubusercontent.com/mahdymirzade/mahdymirzade/main/assets/dotfiles/pulseaudio.gif" alt="PulseAudio Gif">

[PulseAudio](https://www.freedesktop.org/wiki/Software/PulseAudio/) is a featureful, general-purpose sound server.

[pavucontrol](https://freedesktop.org/software/pulseaudio/pavucontrol/) is the PulseAudio Volume Control.

## Installation
**Using pacman**
```
$ pacman -S pulseaudio pavucontrol
```
**Using install.sh**
```
$ ./install.sh install audio
```

## Start Serivce
If it didn't Start - Without Reboot
```
$ pulseaudio --start
```
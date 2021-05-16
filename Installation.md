# Installation

You can use these ways to setup my dotfiles.
- [Automatic Installation](#auto-install)
- [Manual Installation](#manual-install)

## Auto Install

You can use one of these ways to install packages and configuration.

### Method 1: One-line install command:
```
$ curl -Ls https://git.io/J3UPC | bash
```
> If you are using this as a non-root user:
```
$ curl -Ls https://git.io/J3UPC | sudo bash
```

### Method 2: Using install.sh

```
$ git clone https://github.com/mahdymirzade/dotfiles.git
$ cd dotfiles
$ ./install.sh full
```

## Manual Install
These are the instructions for manual installation.

### Step 1: Update databases
You should be sure that your package databases are up-to-date:
```
$ pacman -Sy
```

### Step 2: Install requirements
This command is for installing all requirements in arch linux:
```
$ pacman -S git vim xorg lightdm lightdm-gtk-greeter \
i3-gaps dmenu scrot nitrogen rofi dunst sbxkb \
picom kitty zsh qutebrowser \
mpv mpd youtube-dl xarchiver \
thunar gvfs thunar-archive-plugin \
thunar-media-tags-plugin thunar-volman \
pulseaudio pavucontrol \
networkmanager network-manager-applet \
noto-fonts noto-fonts-cjk \
noto-fonts-emoji noto-fonts-extra pango \
ttf-dejavu ttf-liberation ttf-hack
```

### Step 3: Clone this repository
Clone this repo and start setting up configurations:
```
$ git clone https://github.com/mahdymirzade/dotfiles.git
$ cd dotfiles
$ ./install.sh config full
```

### Step 4: Enable services using systemd
Enable NetworkManager, LightDM (GUI):
```
$ systemctl enable lightdm
$ systemctl enable NetworkManager
```

#### Step 4.1: Start services
Start GUI, NetworkManager - Without Reboot:
```
$ systemctl start lightdm
$ systemctl start NetworkManager
```

#### Step 4.2: Start audio-server daemon
Start Audio Server - Without Reboot:
```
$ pulseaudio --start
```

#### Step 5: You're Done
Now that you've finished take some rest.<br/>
I highly suggest you to take a moment and star this project It's so fun to do :)
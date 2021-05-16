<img src="https://raw.githubusercontent.com/mahdymirzade/mahdymirzade/main/assets/dotfiles/qbittorrent.gif" alt="QBittorrent Gif">

[QBittorrent](https://www.qbittorrent.org) is an advanced BitTorrent client programmed in C++, based on Qt toolkit and libtorrent-rasterbar.

[How to create your theme? - Reference](https://github.com/qbittorrent/qBittorrent/wiki/Create-custom-themes-for-qBittorrent)<br/>​
This theme is added to [qbittorrent](https://github.com/qbittorrent/qBittorrent)'s wiki page on github. [Click Here](https://github.com/qbittorrent/qBittorrent/wiki/List-of-known-qBittorrent-themes)

## Installation
**Using pacman:**
```
$ pacman -S qbittorrent
```
**Using dot.sh:**
```
$ ./dot.sh i qbittorrent
```

## Theme Usage
1. [Click Here to Download .qbtheme File](https://github.com/mahdymirzade/dotfiles/raw/main/.config/qbittorrent/qbittorrent.qbtheme)
2. Enable theme selection from menu: → Tools → Options → Behavior → Interface → Use custom UI Theme
3. In 'UI Theme file' click on the file icon and select your '.qbtheme' file
4. Restart qbittorrent to apply theme

## Development
Qbittorrent theme is orginally a single '.qbtheme' file
that you can select and use in qbittorrent preferences,
which you need to compile a '.qrc' file with [rcc](https://doc.qt.io/qt-5/rcc.html).

You can edit stylesheet.qss, config.json to start
making your very own qbittorrent theme!

My theme contains:
| Name			| Desc				|
| --------------------- | ----------------------------- |
| Icons/		| Contains GUI Icons		|
| Icons/qss/		| // //				|
| stylesheet.qss	| Full theming			|
| config.json		| Custom GUI colors		|
| resources.qrc		| Resources for compiling	|



## Compile
Compiling this theme requires [rss](https://doc.qt.io/qt-5/rcc.html).

You can install this tool with:
```
$ pacman -S qt5-base
```

Now we can generate our theme:
```
$ rcc resources.qrc -o example.qbtheme -binary
# resouces.qrc: list of the files
# example.qbtheme: name of your theme
```

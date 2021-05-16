<a href="https://giphy.com/gifs/7OUJtOFzBU4uY"><img src="https://raw.githubusercontent.com/mahdymirzade/mahdymirzade/main/assets/dotfiles/zsh.gif" alt="ZSH Gif"></a>

[Zsh](https://www.zsh.org) is a shell designed for interactive use, although it is also a powerful scripting language.

## Installation
**Using pacman:**
```
$ pacman -S zsh
```
**Using dot.sh:**
```
$ ./dot.sh i zsh
```

## Configuration
**If you used pacman:**
```
$ ./dot.sh c zsh
```
**If you used dot.sh:**
> No need for extra config, it will install config files within the last command.

## CheatSheet
> Fast Aliases

| Key                       | Functionality                                 |
| ------------------------- | --------------------------------------------- |
| $ e [file]                | $ vim [file]                                  |
| $ sue [file]              | $ sudo vim [file]                             |
| $ pacman                  | $ sudo pacman                                 |
| $ p [options]             | $ pacman [options]                            |
| $ t [options]             | $ trizen [options]                            |
| $ myip                    | $ curl http://ipecho.net/plain; echo          |

## ~/.zshrc
**Main configuration of ZSH**
**Fix useful commands colorizing:**
```
alias pacman='sudo pacman --color=auto'
alias grep='grep --color=auto'
alias ip='ip -color=auto'
alias diff='diff --color=auto'
```
**Set useful aliases:**
```
alias e="vim"
alias sue="sudo vim"
alias p="pacman"
alias t="trizen"
alias myip="curl http://ipecho.net/plain; echo"
```
**Set favorite theme:**
```
ZSH_THEME="fwalch"
```
**Set terminal editor, language:**
```
export LANG=en_US.UTF-8
export EDITOR='vim'
```

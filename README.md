# Naiwa Cursor Theme for Linux

English | [简体中文](README.zh-CN.md)

A Linux adaptation of the Naiwa cursor theme, with 17 cursor states. The original Windows files are also included.

![Preview of the 17 Naiwa cursor states](%E6%80%BB%E8%A7%88.png)

## Install

**Linux (GNOME):** Run from the repository directory:

```sh
mkdir -p ~/.local/share/icons ~/.icons
cp -a linux/Naiwa ~/.local/share/icons/
ln -s ~/.local/share/icons/Naiwa ~/.icons/Naiwa
gsettings set org.gnome.desktop.interface cursor-theme 'Naiwa'
```

Tested on Ubuntu GNOME with X11. If a `Naiwa` theme already exists, remove or rename it first.

**Windows:** Run `install.cmd` to install or `restore.cmd` to restore the default cursor.

Artwork and Windows pack: [65636/naiwa-cursor](https://github.com/65636/naiwa-cursor). The original repository does not specify a license.



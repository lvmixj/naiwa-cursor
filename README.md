# Naiwa Cursor Theme

English | [简体中文](README.zh-CN.md)

A Naiwa cursor theme with 17 character illustrations and cursor states. This fork adds an Xcursor theme for Linux to the original Windows cursor pack.

![Preview of the 17 Naiwa cursor states](%E6%80%BB%E8%A7%88.png)

## Linux

The `linux/Naiwa` directory contains Xcursor images at 32, 48, 64, 96 and 128 pixels. It was tested on Ubuntu GNOME with an X11 session. Other desktop environments may require selecting the theme in their appearance settings.

To install for the current user:

```sh
mkdir -p ~/.local/share/icons ~/.icons
cp -a linux/Naiwa ~/.local/share/icons/
ln -s ~/.local/share/icons/Naiwa ~/.icons/Naiwa
```

If either destination already exists, remove or rename the existing theme or link before installing.

On GNOME, record the current theme so you can restore it later, then apply Naiwa:

```sh
gsettings get org.gnome.desktop.interface cursor-theme
gsettings set org.gnome.desktop.interface cursor-theme 'Naiwa'
```

Some applications may need to be reopened to pick up the change. To restore your previous theme, set `cursor-theme` to the value recorded above.

## Windows

The original Windows 10/11 cursor pack and installer remain in the repository. Run `install.cmd` to install it, or `restore.cmd` to restore the default Windows cursors. Keep the repository files together so the scripts can find the cursor assets.

## Attribution and license

The artwork and Windows cursor pack are from [65636/naiwa-cursor](https://github.com/65636/naiwa-cursor). The upstream repository did not declare a license when this fork was created. No additional license for the artwork is implied by this fork; check with the original author before reuse beyond the permissions applicable to the original repository.



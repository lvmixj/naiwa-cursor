# 奶蛙鼠标指针主题

[English](README.md) | 简体中文

一套包含17种奶蛙形象和指针状态的鼠标主题。本派生仓库在原有Windows指针套装的基础上，增加了适用于Linux的Xcursor主题。

![17种奶蛙指针状态预览](%E6%80%BB%E8%A7%88.png)

## Linux

`linux/Naiwa`目录包含32、48、64、96和128像素的Xcursor指针，已在Ubuntu GNOME的X11会话中测试。其他桌面环境可能需要在外观设置中选择主题。

为当前用户安装：

```sh
mkdir -p ~/.local/share/icons ~/.icons
cp -a linux/Naiwa ~/.local/share/icons/
ln -s ~/.local/share/icons/Naiwa ~/.icons/Naiwa
```

如果目标位置已经存在同名主题或链接，请先移除或重命名原有项目。

在GNOME中，先记下当前主题，以便日后恢复，再启用奶蛙主题：

```sh
gsettings get org.gnome.desktop.interface cursor-theme
gsettings set org.gnome.desktop.interface cursor-theme 'Naiwa'
```

部分应用可能需要重新打开才会显示新指针。如需恢复，将`cursor-theme`设回之前记下的值即可。

## Windows

仓库保留了原版Windows 10/11指针套装和安装程序。运行`install.cmd`安装，或运行`restore.cmd`恢复Windows默认指针。请将仓库文件保留在一起，以便脚本找到指针素材。

## 来源与授权

插画和Windows指针套装来自[65636/naiwa-cursor](https://github.com/65636/naiwa-cursor)。创建此派生仓库时，上游仓库未声明许可证。本派生仓库不额外授予插画使用许可；如果需要在原仓库适用的权限之外使用，请先咨询原作者。

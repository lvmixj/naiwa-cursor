# 奶蛙鼠标指针：Linux适配版

[English](README.md) | 简体中文

奶蛙鼠标指针的Linux适配版，包含17种指针状态。

![17种奶蛙指针状态预览](%E6%80%BB%E8%A7%88.png)

## 安装

**Linux（GNOME）：**在仓库目录中运行：

```sh
mkdir -p ~/.local/share/icons ~/.icons
cp -a linux/Naiwa ~/.local/share/icons/
ln -s ~/.local/share/icons/Naiwa ~/.icons/Naiwa
gsettings set org.gnome.desktop.interface cursor-theme 'Naiwa'
```

已在Ubuntu GNOME的X11会话中测试。如果已有同名主题，请先移除或重命名。

原版插画来自[65636/naiwa-cursor](https://github.com/65636/naiwa-cursor)，原仓库未声明许可证。

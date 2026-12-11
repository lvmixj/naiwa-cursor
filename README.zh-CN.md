# 奶蛙鼠标指针主题

[English](README.md) | 简体中文

一套包含17种状态的奶蛙鼠标指针，支持Linux和Windows。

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

**Windows：**运行`install.cmd`安装，运行`restore.cmd`恢复默认指针。

插画及Windows套装来自[65636/naiwa-cursor](https://github.com/65636/naiwa-cursor)，原仓库未声明许可证。

---
title: Linux Mint 27升级体验
date: 2026-12-23 10:23:08
tags: [Linux]
categories: [Linux]
---

前几天，Linux Mint 27发布了，说是Cinnamon桌面终于支持Wayland了，于是我满怀期待地从22.3升级（重装）到了27。然而好像有很多小问题。这篇我就简单记录一下我重装的过程以及一些问题。

## 升级前的准备

我的有两个磁盘，256G + 1T，之前是使用了双系统的方式：

| 磁盘       | 大约大小   | 文件系统 | 挂载点              | 说明                         |
| ---------- | ---------- | -------- | ------------------- | ---------------------------- |
| 1T SN580   | 512 GiB    | NTFS     | `/media/cola/数据`  | 保持不动，不格式化           |
| 1T SN580   | 约 512GiB | ext4     | `/`                 | Linux Mint 22.3系统所在分区 |
| 256G SN530 | 约 175GiB  | NTFS     | `/mnt/<hash>`       | Steam 游戏库，系统启动时挂载 |
| 256G SN530 | 80GiB      | NTFS     | /media/cola/Windows | Windows 10系统               |

经过半年Linux的使用，我看到网上建议`/`和`/home`推荐分成两个分区，这样升级系统时就不会影响到`/home`，但是我之前没有这么做，所以这次升级我还是选择了重装。

把`/`分区重要的数据备份到`/media/cola/数据`之后，我便格式化并重新划分了`/`分区：

| 磁盘       | 大约大小   | 文件系统 | 挂载点              | 说明                         |
| ---------- | ---------- | -------- | ------------------- | ---------------------------- |
| 1T SN580   | 120 GiB    | ext4     | `/`                 | 根分区，重装时格式化         |
| 1T SN580   | 约 290 GiB | ext4     | `/home`             | 独立家目录分区               |

安装过程没任何问题，安装完成后我便开始配置系统。

## 软件源

我把Linux软件分为几类：apt直接安装、apt添加自定义源安装、多步下载安装、官网下载、GitHub下载。

apt直接安装的软件无须多言。`git htop tmux vim zsh`之类的都直接用官方的仓库即可。

apt添加自定义源安装的软件。官方源很可能已经有这些软件，但是它们往往都是很旧的版本。我把这些软件分为两类：

1. PPA源。例如`obs-studio` `ghostty`。目前我没找到能用的PPA镜像，不过白天安装的速度还可以接受。
2. 推荐使用对应软件的官方源。例如`docker-ce` `nginx` `redis` `typora` `yazi`等。这类软件的数量也很多，但可以总结为如下的配置方式（以`docker-ce`为例）：
    ```bash
    # 从系统获取Linux Mint对应Ubuntu的代号（`resolute`）
    export UBUNTU_CODENAME="$(. /etc/os-release && printf '%s' "$UBUNTU_CODENAME")"

    # 添加官方源的公钥
    sudo install -m 0755 -d /etc/apt/keyrings
    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
    sudo chmod a+r /etc/apt/keyrings/docker.gpg

    # 添加官方源
    tee /etc/apt/sources.list.d/docker.sources <<EOF
    Types: deb
    URIs: https://mirrors.tuna.tsinghua.edu.cn/docker-ce/linux/ubuntu
    Suites: $UBUNTU_CODENAME
    Components: stable
    Signed-By: /etc/apt/keyrings/docker.gpg
    Architectures: amd64
    EOF

    # 或传统.list方式
    # echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/docker.gpg] https://mirrors.tuna.tsinghua.edu.cn/docker-ce/linux/ubuntu $UBUNTU_CODENAME stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

    sudo apt update
    sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
    ```
    值得注意的是，推荐添加`Architectures: amd64`（`arch=amd64`），否则在安装部分软件时可能会警告这个软件源不支持`i386`架构，甚至报错无法安装。
3. 软件安装后自动添加源的软件。例如Visual Studio Code、Google Chrome，它们在安装后会自动添加官方源，无需手动添加。

多步下载安装的软件。我把需要用官方提供脚本，或需要手动配置一些东西的软件都归为这一类。包括Golang、NVM（Node Version Manager）、uv、lazygit等。这些软件的安装方式各不相同，通常需要参考官方文档。

官网下载和GitHub下载。这里我把从官网或GitHub下载`.deb`或`.AppImage`的方式归为这一类。我个人觉得Flatpak比AppImage麻烦且庞大，所以一直没用过，便没介绍它。

## 遇到的各种问题

1. Wayland非整数百分比缩放清晰度问题。主要是部分界面的字体模糊，包括系统设置等xapps原生应用、Chrome的收藏夹和终端，看着不太舒服。目前没有解决办法。

2. 新的日历软件`Clockenstein`不支持ICS格式日历的导入。我之前使用`YangH9/ChinaCalendar`提供的中国农历、法定节假日信息，但是它居然不支持添加`.ics`格式的日历文件（网络和本地文件都不行）。目前GitHub上已经有人提出了这个问题 [[47]](https://github.com/xapp-project/clockenstein/issues/47) [[8]](https://github.com/xapp-project/clockenstein/issues/8)，但官方将其列为`Accepted` [[9]](https://github.com/xapp-project/clockenstein/issues/9)，优先级较低，估计需要一段时间才能解决。

3. CopyQ在Wayland下失效。这似乎是CopyQ的已知问题，所以我换到了一个新软件：`MedAdemBHA/satchel`。它的Release明确说明了Cinnamon Wayland下的实验性支持，根据其指引安装辅助软件（`ydotool`，但这东西也需要一点点折腾）后，剪切板的问题完美解决了。

4. Mark Shot截图软件在Wayland下无法使用。经过AI大人的排查后，我为相关的仓库提了issue：
    - [mark-shot](https://github.com/jswysnemc/mark-shot/issues/265)
    - [cinnamon-screencast](https://github.com/SeniorMatt/cinnamon-screencast/issues/1)
    - [muffin](https://github.com/linuxmint/muffin/issues/934)
    Mint开发者的意思是Wayland下Muffin目前不支持Screencast功能，所以我只能等`cinnamon-screencast`的开发者patch了。
    目前在Wayland下我只能使用Cinnamon自带的截图工具。

5. `we-layerd`的壁纸被盖在了桌面壁纸的下方。我已经提了issue，且Mint开发者进行了答复，估计之后会得到官方修复。
    - [we-layerd](https://github.com/Aromatic05/we-layerd/issues/100)
    - [muffin](https://github.com/linuxmint/muffin/issues/935)

6. 飞书和腾讯会议共享屏幕在Wayland下无法使用。点击共享屏幕后，系统会弹出是否允许共享屏幕的提示框，但是点击允许后，它们都无法共享屏幕；而OBS录屏是可以正常使用的。不知道是哪边的问题。

## 值得关注的变化

1. 现在，`输入法`程序中，可以直接选择`fcitx5`作为输入法框架，而不再需要手动安装相关软件包了。在22.3时，这里的`fcitx`是`fcitx4`。

2. 动态挂载的分区现在挂载到`/run/media/<user>/<卷标>`，而不是`/media/<user>/<卷标>`了。

3. `/tmp`目录现在是一个`tmpfs`，即内存文件系统。以前的Linux Mint版本中，`/tmp`似乎是一个普通的目录，存储在磁盘上。

## 总结

Linux Mint发布周期改为一年后，Mint 27确实带来了很多新软件的重写和一些特性，社区对此也是满怀期待。然而，就我个人而言，Cinnamon桌面在Wayland下的体验并不理想，开发了一年却仍然存在很多问题，对Wayland协议的支持也不完善。至于其他软件的更新，我并不是很在意，之前也不用它们，现在也用不到。或许对我来说最大的变化就是基于的Ubuntu版本升级到26.04 LTS了吧，这能让我目前使用的软件版本、Linux内核版本更加新。

---

下一次重装系统，我可能试试CachyOS :)

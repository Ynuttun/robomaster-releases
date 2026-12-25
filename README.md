# RoboMaster 上位机

[下载最新版本](https://github.com/Ynuttun/robomaster-releases/releases/latest) · Windows 和 CachyOS · 无需登录

## 首次安装或从旧版升级

先退出旧版，保留原安装目录和个人证书。下载对应系统的完整包，更新用的小包无需手动解压。

- **Windows 10/11 x64** 下载 [Windows 完整包](https://github.com/Ynuttun/robomaster-releases/releases/latest/download/RoboMaster-Control-Windows.zip)，解压到临时目录，运行 `RoboMaster.cmd`，选择可写的安装父目录。以后从开始菜单启动。
- **CachyOS x64** 下载 [Linux 完整包](https://github.com/Ynuttun/robomaster-releases/releases/latest/download/RoboMaster-Control-CachyOS.tar.gz)，解压后在含 `install.sh` 的目录执行下列命令。以后从应用菜单启动。

```bash
sudo pacman -S --needed openvpn polkit iputils wmctrl pyside6 python-psutil python-cryptography python-yaml python-grpcio python-protobuf
bash install.sh
```

老用户如未自动迁移，请选择旧程序目录下的 `windows-player/settings.json`。双方使用 1.0.2 或更高版本时，新用户只需导入队员私发的 .rmjoin。旧接入文件仍需单独导入队伍配置。不要公开上传队伍配置、证书或密钥。

启动时会检查新版。可以稍后提醒、跳过此版本，或在「网络设置 → 关于与更新」手动检查。断开比赛连接再安装更新。回退入口在同一页面，有上一版时显示。

从 v1.0.1 起，点击 × 或按 Alt+F4 会直接断开比赛网络并退出，不再驻留托盘。要保持连接请使用最小化。

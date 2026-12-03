# AlienControl Releases (macOS x86_64)

本仓库仅用于托管 **AlienControl** 编译完成的 `macOS x86_64` 二进制安装包与客户端在线自动更新清单（不包含源码）。

## 在线自动更新
已安装 `AlienControl.app` 的设备会自动连接本公开仓库的 **Releases** 频道检查新版本，检测到更新后可在应用内一键下载、校验 `SHA-256` 并自动替换重启完成升级。

## 手动下载安装
请前往右侧 **[Releases](https://github.com/coffice12/AlienControl-Releases/releases/latest)** 下载最新版本：
- `AlienControl-v*-macOS-x86_64.dmg`：日常升级主程序镜像（拖入 `/Applications` 即可）。
- `AlienControl-FullSuite-v*-macOS-x86_64.tar.gz`：完整离线一键装机包（解压后执行 `sudo ./install.sh` 自动检测机型安装全套驱动）。
- `AlienControl-App-v*-macOS-x86_64.zip`：主应用与核心驱动压缩包。

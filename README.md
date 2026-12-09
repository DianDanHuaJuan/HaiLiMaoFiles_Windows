# 海狸猫文件（Windows）

将Windows设备变为局域网下的轻量级NAS的一款APP,支持文件上传下载预览，支持按媒体墙和目录访问，支持全盘访问，兼容以虚拟局域网实现的远程访问方式。

## 许可证

- 本项目源代码：**Apache License 2.0**（[`LICENSE`](LICENSE)、[`licenses/Apache-2.0.txt`](licenses/Apache-2.0.txt)、[`NOTICE`](NOTICE)）
- **商标**：Apache-2.0 不授予「海狸猫文件」等商标权，详见 `NOTICE`
- **LGPL**：自带 [`assets/ffmpeg.exe`](assets/ffmpeg.exe) 与 media_kit/libmpv — 见 [`THIRD_PARTY.md`](THIRD_PARTY.md)、[`licenses/LGPL-2.1.txt`](licenses/LGPL-2.1.txt)；复现构建用 [`tool/build_ffmpeg_lgpl_wsl.sh`](tool/build_ffmpeg_lgpl_wsl.sh)

## Windows 构建

见 [`packaging/windows/README.md`](packaging/windows/README.md) 与 `packaging/windows/build_installer.ps1`。  
产物示例：`HaiLiMaoFiles-Setup-<version>.exe`。

本地 ffmpeg 请放在 `assets/ffmpeg.exe`（勿依赖 bootstrap 自动下载覆盖）。签名密钥、品牌待办等内部备忘仅在私有仓维护，不会进入公开仓。

# YOLO 目标检测 GUI · 公开下载

本工具支持单张图片、图片文件夹、本地视频和电脑摄像头检测，检测结果可保存为带框图片或 MP4。

## 0.2.2 CPU 便携版

前往 [v0.2.2 Release](https://github.com/Guohao23/yolo-detection-gui-downloads/releases/tag/v0.2.2) 选择 Windows 或 Linux 压缩包。两版均已通过对应系统验证。

- **Windows x64**：解压整个 ZIP，双击目录中的 `yolo-detection-gui.exe`。
- **Linux x86-64**：解压 TAR.GZ，进入 `yolo-detection-gui` 目录并运行 `./yolo-detection-gui`。

便携包包含 CPU 运行库、模型和演示素材。启动后可点「试用演示视频」，检测完成后将带框结果导出成 MP4。

## 对应源码与许可

在同一 Release 的 Assets 下载 `yolo-detection-gui-0.2.2-corresponding-source.zip`。该文件包含 0.2.2 程序源码、构建脚本、构建依赖说明和上游源码获取方式。GitHub 自动生成的 Source code ZIP 是本下载仓的文档快照。可使用 `SHA256SUMS.txt` 核对三个发布包。

本项目自有代码采用 [AGPL-3.0-only](LICENSE)。第三方组件和演示素材保留各自的许可，详见压缩包内 `THIRD-PARTY.md` 和 `demo/README.md`。

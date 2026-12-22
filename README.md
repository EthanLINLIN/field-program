# Field Program：面部情绪识别与 ESP32 控制

Field Program 是一个用于交互展示和开发实验的项目：它通过摄像头进行面部情绪识别，在本地网页呈现结果，并通过 ESP32 控制预设的实体装置效果。

## 快速开始

本项目以 Windows 安装包的形式提供，支持 64 位 Windows 10/11，无需安装 Python，也无需联网下载模型。

1. 在[发布页](https://github.com/EthanLINLIN/field-program/releases/tag/v1.0.1)下载 `EmotionDemo_Setup.exe`。
2. 双击运行，在权限提示中点“是”，按提示完成安装。
3. 双击桌面的“面部情绪识别系统”启动。

安装、按键和常见问题见 [Windows 使用说明](Windows/README.md)。使用 AI 协助安装时，可让它先阅读 [Windows/AGENTS.md](Windows/AGENTS.md)。

在当前测试阶段，硬件流程由人工按键触发，尚未根据情绪识别结果自动选择动作。EEG 波形目前为仿真展示，系统已预留真实 EEG 设备数据接入的扩展接口，具体设备对接与功能集成有待后续开发。

## 许可证与帮助

项目自有代码和经确认的自有媒体素材采用 [MIT 许可证](LICENSE)，版权声明见许可证文件；第三方模型和依赖适用各自的许可证。安装包内置 FERPlus 模型，其上游许可标注存在冲突，仍需进一步确认，详见[第三方声明](Windows/THIRD_PARTY_NOTICES.md)。

使用或安装遇到问题时，请先阅读 [Windows 使用说明](Windows/README.md)，也可以通过本仓库的 Issues 报告问题。请在反馈中提供 Windows 版本和错误信息，并移除个人信息。

## Star History

<a href="https://www.star-history.com/#EthanLINLIN/field-program&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=EthanLINLIN/field-program&type=Date&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=EthanLINLIN/field-program&type=Date" />
    <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=EthanLINLIN/field-program&type=Date" />
  </picture>
</a>

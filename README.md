# ThinkPad Maintenance Utilities Kit

本仓库是我个人整理的 ThinkPad 换板维护工具包，用于在更换主板后恢复机器类型和型号（MTM）、整机序列号、主板条码、机型名称和 UUID。目录按版本分为 **V1.11（x64）** 与 **V1.20（Lenovo Golden Key U1 3.5.78）** 两个文件夹，每个版本下包含可直接下载的压缩包和对应的 `analysis/` 反汇编分析目录，根目录附带中英双语教程与双击即可运行的 Windows 只读查询脚本 [`Get-ThinkPadIdentity.cmd`](Get-ThinkPadIdentity.cmd)。

This is my personal ThinkPad board-replacement maintenance kit for restoring the machine type model (MTM), system serial number, board barcode, product name, and UUID after a system board swap. It is organized into two version folders—**V1.11 (x64)** and **V1.20 (Lenovo Golden Key U1 3.5.78)**—each holding a ready-to-download package and an `analysis/` folder with full disassemblies, alongside a bilingual guide and the double-click Windows read-only checker [`Get-ThinkPadIdentity.cmd`](Get-ThinkPadIdentity.cmd).

| 版本 / Version | 用户下载包 / Package | EFI 分析 / EFI Analysis |
| --- | --- | --- |
| **V1.11（x64）** | [`v1.11/n1ctm07w.zip`](v1.11/n1ctm07w.zip)（精简独立包） | [`v1.11/analysis/EFI-Analysis.md`](v1.11/analysis/EFI-Analysis.md) |
| **V1.20（Golden Key U1 3.5.78）** | [`v1.20/Lenovo-Golden-Key-U1-3.5.78.zip`](v1.20/Lenovo-Golden-Key-U1-3.5.78.zip)（完整 U1 工具，含 V1.20 与 2025 机型表） | [`v1.20/analysis/EFI-Analysis.md`](v1.20/analysis/EFI-Analysis.md) |

- [使用教程 / User Guide](Guide.md)
- EFI 分析笔记 / EFI Analysis：[V1.11](v1.11/analysis/EFI-Analysis.md) · [V1.20](v1.20/analysis/EFI-Analysis.md)

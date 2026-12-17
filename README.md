# ViVeTool 中文汉化版

基于 thebookisclosed/ViVe 源码修改的简体中文汉化版。
非官方版本，与原项目作者无关。

## 这是什么
ViVeTool 是用于管理 Windows 10/11 A/B 功能实验机制的命令行工具。
本仓库在官方源码基础上，仅对界面提示和帮助文本进行了简体中文翻译，
命令行参数和核心逻辑保持不变。

## 基于版本
- 上游仓库：thebookisclosed/ViVe
- 基线版本：v0.3.4
- 修改日期：2026-12-15

## 修改内容
- 汉化 `/help` 帮助文本及命令行提示信息
- 保留全部命令行参数原样（`/enable`、`/disable`、`/query` 等）
- 未改动功能逻辑与 NTDLL 调用

## 使用方法
1. 下载 Release 中的 `vivetool.exe`
2. 以管理员身份运行 CMD 或 PowerShell
3. 查看帮助：`vivetool /?`
4. 示例：
   - `vivetool /enable /id:XXXX`
   - `vivetool /query`

## 兼容性
- Windows 10 内部版本 18963 或更高
- 建议 Windows 11 最新版

## 注意事项
- 修改系统功能开关有风险，请自行备份、谨慎操作
- 需要管理员权限
- `/appupdate`、`/dictupdate` 可能指向原版更新源，自动更新会覆盖汉化版，建议谨慎使用

## 许可证
原项目及本汉化版均以 GNU GPL v3 发布。
保留原版权声明与 LICENSE 全文。
本仓库修改内容：仅文本汉化，修改日期见上。

## 免责声明
本工具按“现状”提供，不作任何明示或暗示的担保。
使用本工具修改 Windows 功能开关可能导致系统异常、功能失效或数据丢失，
因使用本工具导致的任何电脑损坏、数据丢失或其他损失，作者概不负责。
请自行备份并在了解风险的前提下使用。

## 致谢
- 原作者 thebookisclosed 及 ViVe 贡献者
- 汉化：问都系（Windows）二班火伞 抖音号：yikelaoying886

English RAEDME is as follows:

# ViVeTool Chinese Localization

A Simplified Chinese localization based on the source code of thebookisclosed/ViVe.
Unofficial version, not affiliated with the original author.

## What is this
ViVeTool is a command-line tool for managing the Windows 10/11 A/B feature experiment mechanism.
This repository is based on the official source code and only translates the interface prompts and help text into Simplified Chinese.
All command-line arguments and core logic remain unchanged.

## Based on
- Upstream repository: thebookisclosed/ViVe
- Baseline version: v0.3.4
- Modification date: 2026-12-15

## Changes
- Localized `/help` help text and command-line prompts into Simplified Chinese
- Preserved all command-line arguments (`/enable`, `/disable`, `/query`, etc.)
- No changes to functional logic or NTDLL calls

## Usage
1. Download `vivetool.exe` from Releases
2. Run CMD or PowerShell as Administrator
3. View help: `vivetool /?`
4. Examples:
   - `vivetool /enable /id:XXXX`
   - `vivetool /query`

## Compatibility
- Windows 10 build 18963 or newer
- Latest Windows 11 recommended

## Notes
- Modifying system feature flags carries risks; back up and proceed with caution
- Administrator privileges required
- `/appupdate` and `/dictupdate` may point to the upstream update source and overwrite the localized version; use with caution

## License
Both the original project and this localization are released under GNU GPL v3.
Original copyright notices and the full LICENSE text are retained.
Modifications in this repository: text localization only; see modification date above.

## Disclaimer
This tool is provided "as is", without warranty of any kind, express or implied.
Using this tool to modify Windows feature flags may cause system instability,
feature failures, or data loss. The author is not responsible for any computer
damage, data loss, or other losses caused by the use of this tool.
Please back up your system and use it at your own risk.

## Credits
- Original author thebookisclosed and ViVe contributors
- Localization: 问都系（Windows）二班火伞, Douyin ID: yikelaoying886
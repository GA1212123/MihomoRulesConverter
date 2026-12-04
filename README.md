# Mihomo 规则集转换器 (MihomoRulesConverter)

把 mihomo / Clash.Meta 规则集在 **txt / yaml ⇄ mrs** 之间批量转换的 Windows 小工具，
并支持从网络**批量下载规则文件**。单文件安装包，自带 mihomo 内核，支持内核在线更新、镜像加速与版本回滚。

> 本软件 100% 由 [DeepSeek Harness](https://www.deepseek.com/harness/) 制作与维护。
> 仅用于个人学习与规则整理，请遵守当地法律法规及所用服务商条款。

## 功能

| 功能 | 说明 |
| --- | --- |
| 批量正向转换 | 文本 / YAML 规则集 → MRS（自动识别 domain / ipcidr） |
| 批量反向转换 | MRS → 文本 / YAML（自动尝试 domain / ipcidr，失败自动换 behavior） |
| 批量下载规则 | 粘贴多个链接（txt / yaml / mrs，支持 GitHub 原始链接）一键下载到自选目录，支持镜像前缀预设或自定义 |
| 进度条 | 实时显示 已完成/总数 与百分比 |
| 内置内核 | 安装包自带 mihomo 内核，安装即用，无需手动配置 |
| 内核管理 | 在线检查更新（GitHub API + 网页回退、镜像前缀预设/自定义）、本地 zip 安装、版本回滚（保留 5 个备份） |
| 软件更新 | 帮助 → 检查软件更新…（查询 GitHub Release，可跳转下载页） |
| 预检 | 启动时检查 .NET 运行库与 mihomo 内核是否可用 |
| 日志 | 中文前台日志 + 原始英文日志两级显示；自动保存到 `logs\*.log` |
| 单文件安装 | 选择安装路径、桌面/开始菜单快捷方式、卸载程序、自动识别旧版本覆盖升级；无管理员权限时自动询问提权 |
| 菜单栏 | 文件 / 工具 / 帮助 二级菜单，界面整洁 |
| 关于窗口 | DeepSeek Harness 制作声明 + GitHub / Telegram 联系方式 |

## 截图

```
（可在此处添加界面截图）
```

## 系统要求

- Windows 10 / 11（Windows 7 需 .NET Framework 4.5+，Windows 10/11 自带 4.8）
- 无需管理员权限（安装到用户目录时）；安装到受保护目录时安装向导会提示自动提权

## 安装

1. 从 [Releases](../../releases) 下载 `MihomoRulesConverter-Setup-vX.Y.exe`；
2. 双击运行（SmartScreen 提示时点「更多信息 → 仍要运行」）；
3. 选择安装位置（默认用户目录，无需管理员），勾选快捷方式，完成；
   若目标目录需要管理员权限，向导会弹窗询问「以管理员身份重新运行」，点「是」即可。
4. 旧版本会被自动识别并覆盖升级（保留 `settings.ini`）。

## 便携版

下载 zip 解压后直接运行 `MihomoRulesConverter.exe` 即可（内核在同级 `mihomo\` 目录）。

## 使用

- **转换**：选择方向 → 选输入目录 → （可选）输出目录 → 开始转换；
- **下载**：「工具 → 批量下载规则文件…」→ 每行粘贴一个链接 → 选保存目录 → 开始下载；
- **内核**：「工具 → 内核管理…」更新 / 回滚内核；
- **日志**：「工具 → 原始日志…」查看英文原始输出，「工具 → 保存日志…」导出日志。

命令行示例：

```powershell
# 正向转换
MihomoRulesConverter.exe --cli D:\rules --out D:\out
# 反向转换（MRS → 文本）
MihomoRulesConverter.exe --cli D:\mrs --direction from-mrs-text --out D:\out
# 批量下载
MihomoRulesConverter.exe --download D:\rules https://raw.githubusercontent.com/xxx/rule.txt --mirror https://gh-proxy.com
```

## 联系方式

- GitHub：<https://github.com/GA1212123?tab=repositories>
- Telegram 频道：<https://t.me/+D-DQp_q8Dow0MDI1>
- Telegram 群组：<https://t.me/+ne6OitTRi4EyMzA1>

（软件内「关于」窗口同样提供可点击链接）

## 构建

需要：Windows + .NET Framework 4.x（自带 `csc.exe`），无需第三方工具。

```powershell
# 1. 下载 mihomo 内核（可选镜像前缀）
powershell -ExecutionPolicy Bypass -File build\fetch-kernel.ps1 -Version v1.19.34

# 2. 构建（生成 dist\ 便携版 + 单文件安装包）
powershell -ExecutionPolicy Bypass -File build\build.ps1
```

- 内核固定版本见 `build\fetch-kernel.ps1` 的默认参数，也可手动把 `mihomo.exe` 放到 `kernel\`；
- 构建产物：`MihomoRulesConverter-Setup-vX.Y.exe`（单文件安装包）、`dist\`（便携版）、`MihomoRulesConverter-vX.Y-win.zip`。

GitHub Actions 会在 `workflow_dispatch` 或推送 `v*` 标签时自动构建并上传 Release 资产。

## 项目结构

```
src\Program.cs        主程序（GUI / CLI / 下载 / 内核管理 / 转换逻辑）
src\Setup.cs          单文件安装向导（内嵌主程序+压缩内核，自动识别旧版本升级，按需提权）
src\Uninstaller.cs    卸载程序
src\app.manifest      DPI 感知清单
build\build.ps1       一键构建脚本
build\fetch-kernel.ps1 下载指定版本 mihomo 内核
build\make-icon.ps1   生成程序图标
build\fake-mihomo\    测试用模拟内核
使用说明.txt           面向最终用户的说明
```

## 致谢

- 本软件 100% 由 [DeepSeek Harness](https://www.deepseek.com/harness/) 制作。
- 感谢每一位使用的用户！

## 免责声明与许可

- 本项目采用 [MIT License](LICENSE)。
- mihomo 内核来自 [MetaCubeX/mihomo](https://github.com/MetaCubeX/mihomo)（GPL-3.0），本项目不修改内核，发布产物中内置的内核遵循其原许可证；内核源码见其官方仓库。
- 本项目与 MetaCubeX 官方无关，仅为第三方小工具。

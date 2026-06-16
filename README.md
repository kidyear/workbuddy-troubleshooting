# WorkBuddy 安装后打不开 · 排查与修复指南

腾讯云 WorkBuddy(桌面 AI 智能体工作台)在 Windows 上**安装成功但双击没反应、任务管理器找不到进程**时的排查与修复步骤整理。

👉 **在线查看:** https://kidyear.github.io/workbuddy-troubleshooting/

## 内容包括

- 系统要求核对
- 无效操作避坑(别白费功夫)
- **先排查再补依赖**:命令行跑 exe / 事件查看器 / 应用日志 / 依赖检查
- 对症补运行库(VC++、.NET Desktop Runtime、Python)官方直链
- 深度卸载 + 全新重装(含数据保护提醒)
- 操作顺序速记

> 本文档为非官方整理,仅供排查参考。资料来源:腾讯云开发者社区、腾讯软件中心、微软官方文档、python.org。

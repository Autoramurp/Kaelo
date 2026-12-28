# Kaelo

**Kaelo** 是一款专为 Android 设计的极简原生 AI Agent 客户端，支持多云端大模型、局域网本地模型、角色/技能体系、联网搜索、多模态附件与 MCP 工具生态。

> 本仓库仅用于发布 **Kaelo 官方安装包（APK）**、更新日志与使用说明，不包含应用源代码。

---

## 下载与安装

前往右侧 **[Releases](../../releases)** 页面下载最新版本的 `Kaelo-v*-android.apk`。

- **系统要求**：Android 12（API 31）及以上
- **架构支持**：通用 APK（支持主流 arm64-v8a / x86_64 设备）
- **安装提示**：首次从浏览器或文件管理器安装时，请按系统提示允许「安装未知应用」。
- **完整性校验**：每个 Release 均附带 `SHA256SUMS.txt`，可在安装前核对文件哈希。

---

## 核心特性

- **极简对话体验**：纯净画布、无气泡全宽回复、实时流式输出与思考过程折叠、输入框原位思考档位滑块、右滑拉出会话历史抽屉。
- **多服务商与模型自由切换**：
  - 支持主流官方云端平台（OpenAI、Anthropic、Gemini、DeepSeek 等）以及第三方中转/自定义 OpenAI 兼容接口。
  - 支持手动添加模型 ID、自动拉取模型列表与对话内实时搜索切换。
- **局域网本地模型与 Basalt 免密配对**：
  - 支持局域网自建推理服务发现（UDP / 扫码 / 链接导入）与 **Basalt 控制台免密配对**，一键导入本地大模型服务。
- **内置 7 大专业角色 & 技能体系**：
  - 覆盖综合助手、代码架构、写作演示、学习辅导等场景，支持独立角色能力、自定义技能与长短期记忆管理。
- **多模态与实用工具**：
  - 支持相册/文件附件上传、多引擎联网搜索、HTML 沙箱预览与下载，以及 MCP（Model Context Protocol）扩展工具接入。
- **本地隐私与安全**：
  - API Key 使用 Android Keystore + Google Tink 加密存储在本地设备，支持防截屏开关（`FLAG_SECURE`），不经过任何第三方中转服务器。

---

## 界面预览

| 对话首页与联网搜索 | 模型搜索与快速切换 |
| :---: | :---: |
| ![Chat Home](assets/chat-home.png) | ![Model Switcher](assets/model-switcher.png) |

| 多服务商接入 | 角色与 Agent 中心 |
| :---: | :---: |
| ![Providers](assets/providers.png) | ![Personas](assets/personas.png) |

---

## 问题反馈

如在使用过程中遇到崩溃、协议兼容问题或功能建议，欢迎在本仓库提交 **[Issue](../../issues)**，并附上设备型号、Android 版本与复现步骤。

---

## 版权声明

Copyright © 2026 Kaelo. All rights reserved.  
本软件以闭源免费安装包形式分发，未经授权禁止反编译、二次打包或用于商业再分发。

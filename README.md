# Antigravity iOS Workflow

[在线三语指南 · 中文 / English / 日本語](https://guogxy.github.io/antigravity-ios-workflow/)

这套模板把 iOS 项目的开发和测试留在本地 macOS 与 Xcode。用 Codex CLI 做同步复核，用 Gemini Tasks 做研究，按需通过已连接的 Slack 或 GitHub 集成交接给 dots 或 Grok Build。

## 安装 iOS Handoff 插件

[下载 macOS 一键安装包](https://github.com/guogxy/antigravity-ios-workflow/releases/latest/download/iOS-Handoff-macOS.zip)。解压整个 ZIP，然后双击 **Install.command**。也可以用 Antigravity CLI 从本仓库安装：

```sh
agy plugin install https://github.com/guogxy/antigravity-ios-workflow
```

在 Antigravity 打开实际 iOS 项目，新建对话并输入 **`/ios-handoff 初始化`**。连接派单邮箱和结果文件夹，在 Gemini Tasks 与 Grok 网页各配置一次触发规则。接下来可以说：

> /ios-handoff 为这个 Issue 派一次双模型研究任务。让 Gemini 查 Apple API 约束，让 Grok 查同版本回归。收到两份报告后核对来源和提交，再给我本地验证方案。

每单记录 Issue、基准提交和两家的状态。插件可以共用一次邮件派单，也可以用 Grok 的签名 Webhook。收件按任务编号和完整 Git SHA 匹配。插件支持已有 Gmail/Drive 工具或自行授权的 Google Desktop OAuth。执行脚本需要 Git 和 Python 3.9 或更新版本。安装不会代替第三方账号授权。[首次设置和触发提示词](skills/ios-handoff/SETUP.md)

| 文件 | 用途 |
| --- | --- |
| [index.html](index.html) | 可切换中文、英文和日文的指南 |
| [examples/mcp_config.json](examples/mcp_config.json) | Antigravity 的 MCP 配置模板 |
| [AGENTS.md](AGENTS.md) | iOS 项目里的实现、验证与交接规则 |
| [TRIGGER_RULES.md](TRIGGER_RULES.md) | 本地上手步骤与可选的 Gmail、Slack、GitHub 集成 |

先阅读触发规则，再将模板合并到自己的 iOS 项目。远程 MCP 和 Xcode 桥接默认关闭。云端交接需要在各平台配置账号和权限，仓库提供插件、模板和指南。

指南与初始模板来自 Gemini Canvas 和 MCP 配置包。发布版将已移除的 `codex mcp-server` 更新为 `codex exec`，并补充了各平台的触发条件。指南里的版本、价格和额度来自 2026 年 12 月 3 日的原稿，实际可用性以提供商和账号为准。

## English

Install the native plugin with the command above, open your app repository and invoke `/ios-handoff setup`. The macOS ZIP also contains a double-click installer.

A local-first workflow kit for Swift, SwiftUI, and Metal. Use Antigravity and Xcode for implementation and testing, Codex CLI for synchronous review, and optional Gemini, dots, and Grok Build integrations for asynchronous handoffs. Start with [the guide](https://guogxy.github.io/antigravity-ios-workflow/) and the [setup rules](TRIGGER_RULES.md).

## 日本語

上記のコマンドでプラグインをインストールし、対象のリポジトリで `/ios-handoff 初期設定` を実行してください。macOS用ZIPにはダブルクリックで起動するインストーラも含まれます。

Swift、SwiftUI、Metal 向けのローカル中心の開発テンプレートです。実装とテストは Antigravity と Xcode で行い、同期レビューには Codex CLI、非同期の依頼には Gemini、dots、Grok Build の連携を利用できます。[ガイド](https://guogxy.github.io/antigravity-ios-workflow/)と[設定手順](TRIGGER_RULES.md)をご覧ください。

[MIT License](LICENSE)

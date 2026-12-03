# Antigravity iOS Workflow

[在线三语指南 · 中文 / English / 日本語](https://guogxy.github.io/antigravity-ios-workflow/)

这套模板把 iOS 项目的开发和测试留在本地 macOS 与 Xcode。用 Codex CLI 做同步复核，用 Gemini Tasks 做研究，按需通过已连接的 Slack 或 GitHub 集成交接给 dots 或 Grok Build。

| 文件 | 用途 |
| --- | --- |
| [index.html](index.html) | 可切换中文、英文和日文的指南 |
| [mcp_config.json](mcp_config.json) | Antigravity 的 MCP 配置模板 |
| [AGENTS.md](AGENTS.md) | iOS 项目里的实现、验证与交接规则 |
| [TRIGGER_RULES.md](TRIGGER_RULES.md) | 本地上手步骤与可选的 Gmail、Slack、GitHub 集成 |

先阅读触发规则，再将模板合并到自己的 iOS 项目。远程 MCP 和 Xcode 桥接默认关闭。云端交接需要在各平台配置账号和权限，公开仓库只发布模板和指南。

指南与初始模板来自 Gemini Canvas 和 MCP 配置包。发布版将已移除的 `codex mcp-server` 更新为 `codex exec`，并补充了各平台的触发条件。指南里的版本、价格和额度来自 2026 年 12 月 3 日的原稿，实际可用性以提供商和账号为准。

## English

A local-first workflow kit for Swift, SwiftUI, and Metal. Use Antigravity and Xcode for implementation and testing, Codex CLI for synchronous review, and optional Gemini, dots, and Grok Build integrations for asynchronous handoffs. Start with [the guide](https://guogxy.github.io/antigravity-ios-workflow/) and the [setup rules](TRIGGER_RULES.md).

## 日本語

Swift、SwiftUI、Metal 向けのローカル中心の開発テンプレートです。実装とテストは Antigravity と Xcode で行い、同期レビューには Codex CLI、非同期の依頼には Gemini、dots、Grok Build の連携を利用できます。[ガイド](https://guogxy.github.io/antigravity-ios-workflow/)と[設定手順](TRIGGER_RULES.md)をご覧ください。

[MIT License](LICENSE)

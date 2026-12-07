# Flutter AI Coding Kit

**面向 Flutter 开发者的 AI 辅助编程实践指南**

> 姊妹仓库：[ios-ai-coding-kit](https://github.com/SSLoong/ios-ai-coding-kit) — iOS/Swift AI 工作流合集

## 📖 关于本仓库

这是一个收集 Flutter/Dart 开发中与 AI（Cursor、Claude、GPT）协作的实战工作流、提示词模板和最佳实践的开源仓库。目标是让你用 AI 更高效、更可靠地完成：

- 📝 Widget 测试与单元测试生成
- 🏗️ 状态管理重构（Riverpod、Bloc）
- 🧭 路由与导航优化
- 🎨 主题与 UI 一致性
- ⚡ 性能分析与优化
- ♿ 无障碍适配

**定位**：日更或高频更新，持续沉淀实战经验，欢迎 PR 和讨论。

---

## 📂 目录结构

```
flutter-ai-coding-kit/
├── workflows/          # 完整工作流文档（从场景→步骤→验证）
├── prompts/            # 可复用提示词模板库
├── templates/          # 项目模板与配置示例（.cursor/rules、AGENTS.md）
├── examples/           # 最小示例代码片段
└── docs/               # 原理与最佳实践文章
```

---

## 🚀 快速开始

1. **浏览 workflows/**：找到你当前场景（如补测试、重构状态管理）
2. **复制 prompts/**：拿到可直接使用的提示词片段
3. **套用 templates/**：在项目里配置 Cursor Rules 或 AGENTS.md
4. **看 docs/**：理解上下文工程、验证标准前置等核心理念

---

## ✅ 推荐工作流

| 工作流 | 状态 | 说明 |
|--------|------|------|
| [Widget 测试生成](workflows/widget-test-generation.md) | ✅ | 用 AI 为业务组件自动生成测试用例 |
| [Riverpod 状态重构](workflows/riverpod-state-refactor.md) | ✅ | 从 setState 迁移到 Riverpod |
| [go_router 导航改造](workflows/gorouter-navigation.md) | ✅ | 类型安全路由 + AI 辅助迁移 |
| [Golden 测试实践](workflows/golden-test-practice.md) | ✅ | UI 快照测试与多尺寸验证 |
| [Patrol UI 自动化](workflows/patrol-ui-automation.md) | ✅ | 端到端测试流程 + 原生交互 |
| [Flavor 多环境配置](workflows/flavor-multi-env.md) | ✅ | dev/staging/prod 环境隔离 |
| [性能 Timeline 分析](workflows/performance-timeline.md) | ✅ | AI 辅助解读 DevTools Performance 数据（先查应用代码/时间线问题） |
| [Impeller 桌面默认渲染器验证](workflows/impeller-desktop-default.md) | ✅ | 验证 3.47+ 桌面 Impeller 默认渲染器并在必要时临时回退（互补于 Timeline 工作流） |
| [Semantics 无障碍](workflows/semantics-accessibility.md) | ✅ | 可访问性标签与测试 |
| [主题与 UI 一致性](workflows/theme-consistency.md) | ✅ | Material 3 主题迁移与明暗色支持 |
| [material_ui / cupertino_ui 独立包迁移](workflows/material-cupertino-ui-packages.md) | ✅ | 从框架内设计库迁移到独立发布的组件包(Flutter 3.50 官方 breaking change) |
| [L10n 国际化](workflows/l10n-internationalization.md) | ✅ | 用 AI 走完官方 gen-l10n / ARB 国际化路径 |
| [Dio 网络层与统一错误处理](workflows/dio-network-layer.md) | ✅ | 用 AI 搭建可维护的 Dio 网络层 |
| [freezed 数据模型与代码生成](workflows/freezed-codegen.md) | ✅ | 不可变模型 + JSON 序列化代码生成 |
| [Drift 本地数据库](workflows/drift-local-database.md) | ✅ | 类型安全的 SQLite 与 Schema 迁移 |
| [get_it + injectable 依赖注入](workflows/get-it-injectable-di.md) | ✅ | 服务层解耦与依赖注入架构 |
| [Isolate 与后台计算](workflows/isolate-background-compute.md) | ✅ | 把耗时任务移出 UI isolate，保持流畅 |
| [Pigeon 类型安全平台通道](workflows/pigeon-platform-channels.md) | ✅ | 用 Pigeon 生成 HostApi / FlutterApi，并在 Dart 侧 mock 验证 |
| [Pigeon Native Interop 预览](workflows/pigeon-native-interop.md) | 预览 | 同步调用、后台 isolate、高频数据流（仅 Android/iOS/macOS，preview 特性，官方尚未推荐作为默认） |
| [FFIgen / JNIgen 直接原生互操作](workflows/ffigen-jnigen-native-interop.md) | ✅ | 从已有 C/Objective-C/Java/Kotlin API 生成 Dart 绑定，实现低延迟同步调用 |
| [Shorebird Code Push / OTA 补丁](workflows/shorebird-code-push.md) | ✅ | 即时热修复与功能迭代，无需等待商店审核，支持分阶段放量 |
| [官方 Flutter AI Agent 插件与 Package Skills](workflows/flutter-ai-agent-plugins.md) | ✅ | 安装官方插件、配置 MCP/Skills/Rules、与项目模板并存 |
| [Flutter Widget Previewer](workflows/flutter-widget-previewer.md) | ✅ | 用 @Preview 注解在预览器中实时查看组件，快速迭代设计变体 |
| [Flutter Web Wasm 与缓存](workflows/flutter-web-wasm-and-caching.md) | ✅ | Wasm 编译、内容哈希缓存破坏与 JS interop 审计迁移 |
| [Flutter Web viewport-fit=cover 与 SafeArea](workflows/web-viewport-fit-cover-safearea.md) | ✅ | 3.50 起若已声明 viewport-fit=cover，需用 SafeArea 避开刘海，或去掉该属性 |
| [dart migrate SDK 语言版本升级](workflows/dart-migrate-sdk-upgrade.md) | ✅ | 自动迁移项目的 Dart 语言版本约束并应用必要修复 |
| [Swift Package Manager 迁移](workflows/swift-package-manager-migration.md) | ✅ | 从 CocoaPods 迁移到 SwiftPM,审计插件支持并安全移除 CocoaPods |
| [Flutter iOS UIScene 生命周期迁移](workflows/uiscene-lifecycle-migration.md) | ✅ | 应对 Xcode 27 强制要求，从 AppDelegate 迁移到 UIScene，含 add-to-app 与插件迁移路径 |
| [AGP 9 与 Built-in Kotlin 迁移](workflows/agp9-built-in-kotlin-migration.md) | ✅ | 应用与插件迁移到 Android Gradle Plugin 9 新 DSL 与 Built-in Kotlin |
| [A2UI 1.0 与 a2ui_flutter 生成式 UI](workflows/a2ui-flutter-generative-ui.md) | ✅ | 在 Flutter 应用里渲染 Agent 生成的交互界面，实现动态、个性化的用户体验 |
| [Flutter 客户端对话功能技术方案选型](workflows/agent-conversation-ui-selection.md) | ✅ | 对话功能选型与分层决策：会话壳、事件协议、GenUI、确定性页面的组合（区别于 A2UI 接入工作流，本文讲选型与架构） |
| [Android HCPP 平台视图启用与验证](workflows/android-hcpp-platform-views.md) | ✅ | 启用 Hybrid Composition++ 合成策略，解决 Platform View 滚动撕裂与输入问题（需先用 Timeline 排除应用层问题） |
| [Android Intent 入口校验与 Release 引擎旗标](workflows/android-intent-security.md) | ✅ | Flutter 3.50：release 校验入口 extras、忽略引擎旗标；匹配清单的深链仍可用 |

---

## 💡 核心理念

### 1. 上下文工程优先
把项目结构、依赖、规范喂给 AI，而不是让它猜。参考 [docs/context-engineering.md](docs/context-engineering.md)。

### 2. 验证标准前置
先约定测试通过标准（`flutter test --coverage`、Golden 无变化），再让 AI 生成代码。

### 3. 迭代改进
AI 第一版输出通常需人工校正；记录问题改进提示词，下次更准确。

---

## 📅 日更说明

本仓库采用**日更或高频更新**模式：
- 每次提交聚焦一个实战工作流或提示词改进
- Issue 区欢迎提问和场景建议
- PR 欢迎补充你的 Flutter AI 协作经验

---

## 🤝 贡献方式

1. Fork 本仓库
2. 创建 feature 分支：`git checkout -b feature/your-workflow`
3. 提交：`git commit -m "新增：XXX 工作流"`
4. Push：`git push origin feature/your-workflow`
5. 提交 PR

所有贡献者将列入致谢。

---

## 📄 License

MIT License - 详见 [LICENSE](LICENSE)

Copyright (c) 2026 Loong (SSLoong)

---

## 📧 联系

- GitHub: [@SSLoong](https://github.com/SSLoong)
- Issues: [flutter-ai-coding-kit/issues](https://github.com/SSLoong/flutter-ai-coding-kit/issues)

---

**一起让 Flutter 开发更智能 🚀**

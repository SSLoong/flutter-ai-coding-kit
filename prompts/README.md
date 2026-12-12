# 提示词模板库

**可直接复用的 Flutter AI 协作提示词片段**

---

## 📂 目录

### Testing（测试）

- [generate-widget-test.md](testing/generate-widget-test.md) — 生成 Widget 测试用例
- [fix-flaky-widget-test.md](testing/fix-flaky-widget-test.md) — 修复不稳定测试
- [generate-golden-test.md](testing/generate-golden-test.md) — 生成 Golden（UI 快照）测试
- [fix-golden-diff.md](testing/fix-golden-diff.md) — 修复 Golden 测试快照差异
- [generate-patrol-test.md](testing/generate-patrol-test.md) — 生成 Patrol 端到端测试
- [fix-patrol-flaky.md](testing/fix-patrol-flaky.md) — 修复不稳定的 Patrol 测试
---

### State（状态管理）

- [refactor-to-riverpod.md](state/refactor-to-riverpod.md) — 将现有代码重构到 Riverpod
- [generate-riverpod-provider.md](state/generate-riverpod-provider.md) — 为新功能生成 Riverpod Provider

---

### Navigation（路由）

- [migrate-to-gorouter.md](navigation/migrate-to-gorouter.md) — 迁移到 go_router
- [add-typed-route-and-features.md](navigation/add-typed-route-and-features.md) — 添加类型安全路由与功能
---

### Flavor（多环境配置）

- [generate-flavor-config.md](flavor/generate-flavor-config.md) — 从零生成 Flavor 配置
- [debug-flavor-build-error.md](flavor/debug-flavor-build-error.md) — 排查 Flavor 构建错误
---

### Performance（性能）

- [interpret-timeline.md](performance/interpret-timeline.md) — 解读 DevTools Timeline 性能数据
- [fix-jank-from-timeline.md](performance/fix-jank-from-timeline.md) — 修复 Timeline 诊断出的卡顿问题
---

### Rendering（渲染器）

- [audit-impeller-status.md](rendering/audit-impeller-status.md) — 审计项目 Impeller 配置状态，判断默认渲染器并给出升级建议
- [compare-and-report-impeller.md](rendering/compare-and-report-impeller.md) — 对比 Impeller vs Skia，准备官方提单材料
---

### Accessibility（无障碍）

- [add-semantics-labels.md](accessibility/add-semantics-labels.md) — 补充 Semantics 语义标签
- [generate-semantics-test.md](accessibility/generate-semantics-test.md) — 生成语义自动化测试
---

### Theming（主题）

- [audit-hardcoded-styles.md](theming/audit-hardcoded-styles.md) — 审计硬编码颜色、字体、间距
- [implement-theme-system.md](theming/implement-theme-system.md) — 落地 Material 3 主题体系与明暗色支持
---

### Design System（设计系统）

- [audit-and-preview-material-ui-migration.md](design-system/audit-and-preview-material-ui-migration.md) — 审计依赖与预览 material_ui / cupertino_ui 迁移
- [apply-material-ui-migration.md](design-system/apply-material-ui-migration.md) — 安全应用 material_ui / cupertino_ui 迁移并验证
---

### L10n（国际化）

- [extract-hardcoded-strings.md](l10n/extract-hardcoded-strings.md) — 审计项目中的硬编码字符串
- [setup-gen-l10n.md](l10n/setup-gen-l10n.md) — 配置官方 gen-l10n 工具链
---

### Networking（网络）

- [generate-dio-client.md](networking/generate-dio-client.md) — 生成 Dio API 客户端
- [unify-api-error-handling.md](networking/unify-api-error-handling.md) — 统一 API 错误处理
---

### Codegen（代码生成）

- [generate-freezed-model.md](codegen/generate-freezed-model.md) — 生成 freezed 数据模型
- [fix-build-runner-errors.md](codegen/fix-build-runner-errors.md) — 修复 build_runner 生成错误
---

### Database（数据库）

- [generate-drift-schema.md](database/generate-drift-schema.md) — 生成 Drift 表结构与 DAO
- [add-drift-migration.md](database/add-drift-migration.md) — 添加 Schema 迁移脚本
---

### DI（依赖注入）

- [setup-get-it-injectable.md](di/setup-get-it-injectable.md) — 搭建 get_it + injectable 架构
- [register-or-fix-injectable.md](di/register-or-fix-injectable.md) — 注册新服务或修复 injectable 错误
---

### Concurrency（并发与 isolate）

- [extract-work-to-isolate.md](concurrency/extract-work-to-isolate.md) — 从现有代码提取耗时任务到 isolate
- [fix-isolate-errors.md](concurrency/fix-isolate-errors.md) — 修复 isolate 相关报错
---

### Platform（平台通道）

- [define-pigeon-api.md](platform/define-pigeon-api.md) — 从业务需求生成 Pigeon API 定义与生成配置
- [implement-and-fix-pigeon.md](platform/implement-and-fix-pigeon.md) — 在 Android/iOS 实现 HostApi、接入 FlutterApi，或根据生成/编译报错修复
- [audit-pigeon-native-interop-fit.md](platform/audit-pigeon-native-interop-fit.md) — 审计现有 Pigeon/插件/调用，判断该保持平台通道、试用 Native Interop，还是改走原始 FFIgen/JNIgen
- [enable-pigeon-native-interop.md](platform/enable-pigeon-native-interop.md) — 在已决定试用的前提下，改 @ConfigurePigeon、生成、按官方方式注册与 Dart 侧接入
---

### Interop（直接原生互操作）

- [generate-native-bindings.md](interop/generate-native-bindings.md) — 从已有 C/ObjC 头或 Java/Kotlin API 生成 FFIgen 或 JNIgen 配置与绑定
- [wrap-and-fix-native-bindings.md](interop/wrap-and-fix-native-bindings.md) — 把生成绑定包成惯用 Dart API，或根据生成/编译/内存/线程报错修复
### Code Push（OTA 补丁与热更新）

- [audit-patchable-change.md](code-push/audit-patchable-change.md) — 根据 git diff 判断变更是否可用 Shorebird patch，或需发新 release
- [setup-release-and-patch.md](code-push/setup-release-and-patch.md) — 从 shorebird init、签名选择、release、patch 到 track 放量的完整操作
### AI Tooling（AI 工具链）

- [setup-official-flutter-ai-plugin.md](ai-tooling/setup-official-flutter-ai-plugin.md) — 在编辑器中安装官方 Flutter AI 插件、配置 MCP、下载 rules、与项目模板并存
- [install-or-ship-package-skills.md](ai-tooling/install-or-ship-package-skills.md) — 从依赖安装 package skills，或为自己的包编写并校验 skills
### Preview（Widget 预览器）

- [generate-widget-preview.md](preview/generate-widget-preview.md) — 生成 @Preview 注解，在预览器中实时查看组件
- [customize-preview.md](preview/customize-preview.md) — 定制 wrapper / theme / 自定义注解，排查预览器加载失败
### Web（Web 平台）

- [audit-wasm-and-js-interop.md](web/audit-wasm-and-js-interop.md) — 审计 Wasm 兼容性与遗留 JS interop，判断能否上 Wasm
- [setup-wasm-build-and-cache.md](web/setup-wasm-build-and-cache.md) — 配置 Wasm 构建、内容哈希缓存头与 Service Worker
- [audit-viewport-fit-and-safearea.md](web/audit-viewport-fit-and-safearea.md) — 检查 viewport-fit=cover 配置与 SafeArea 使用，判断是否受 Flutter 3.50 breaking change 影响
- [migrate-viewport-fit-cover-safearea.md](web/migrate-viewport-fit-cover-safearea.md) — 包装 SafeArea 避开刘海/Home 指示条，或移除 viewport-fit=cover 回到安全区内
### SDK（SDK 版本升级）

- [preview-dart-migrate.md](sdk/preview-dart-migrate.md) — 预览 dart migrate 变更，审查 prepare/bump/cleanup 步骤
- [apply-and-verify-dart-migrate.md](sdk/apply-and-verify-dart-migrate.md) — 安全应用迁移并用分析、测试、构建验证

---

### SPM（Swift Package Manager）

- [audit-spm-and-cocoapods-fallback.md](spm/audit-spm-and-cocoapods-fallback.md) — 审计项目是否启用 SwiftPM，哪些插件仍 fallback 到 CocoaPods
- [migrate-app-or-plugin-to-spm.md](spm/migrate-app-or-plugin-to-spm.md) — 应用迁移：移除 CocoaPods；插件作者：补 SwiftPM 支持

---

### UIScene（iOS UIScene 生命周期迁移）

- [audit-uiscene-readiness.md](uiscene/audit-uiscene-readiness.md) — 审计当前工程是否已采纳 UIScene、AppDelegate 是否定制、应该走自动迁移还是手工迁移
- [migrate-app-or-plugin-to-uiscene.md](uiscene/migrate-app-or-plugin-to-uiscene.md) — 按工程类型（Flutter 应用 / add-to-app / 插件）安全应用迁移并给出验证步骤

---

### Android（Android 平台构建与配置）

- [audit-built-in-kotlin-readiness.md](android/audit-built-in-kotlin-readiness.md) — 审计应用与插件是否已迁移 Built-in Kotlin，判断能否启用 AGP 9 new DSL
- [migrate-gradle-to-built-in-kotlin.md](android/migrate-gradle-to-built-in-kotlin.md) — 安全迁移应用或插件的 Gradle 配置到 Built-in Kotlin，并做构建验证

---

### GenUI（生成式 UI）

- [audit-genui-fit.md](genui/audit-genui-fit.md) — 审计现有产品或页面，判断哪些流程适合 A2UI 生成式 UI、哪些必须保持确定性 UI，并列出风险
- [integrate-a2ui-flutter.md](genui/integrate-a2ui-flutter.md) — 按官方 API 接入 MessageProcessor + basicCatalog + A2uiSurface，或扩展自定义 catalog

---

### Conversation（客户端对话选型）

- [audit-conversation-approach.md](conversation/audit-conversation-approach.md) — 审计产品需求，判断该自研会话层、用对话框架（Flutter AI Toolkit / Stream），还是加 A2UI/事件协议，并列出分层方案
- [draft-conversation-architecture.md](conversation/draft-conversation-architecture.md) — 按审计结果起草分层方案，明确会话壳、事件协议、GenUI 表面、确定性页面的职责与数据流向
- [map-scenario-boundaries.md](conversation/map-scenario-boundaries.md) — 给定具体场景，逐场景判定该用会话壳、事件协议、原生 GenUI（A2UI）、MCP Apps 还是确定性页面，明确旅行场景边界（AI 对话、行程编辑、酒店详情、景区详情、外部宿主分发）

---

### Platform Views（平台视图）

- [audit-platform-view-usage.md](platform-views/audit-platform-view-usage.md) — 审计项目中 Android Platform View 用法与当前合成路径，判断是否值得启用 HCPP
- [enable-and-verify-hcpp.md](platform-views/enable-and-verify-hcpp.md) — 按官方方式启用 HCPP、生成验证清单与 Manifest 配置，含回退策略
---

### Android（Intent 与引擎旗标）

- [audit-intent-extras-and-engine-flags.md](android/audit-intent-extras-and-engine-flags.md) — 审计 Manifest、启动代码与 CI，判断 Flutter 3.50 入口校验和 release 引擎旗标限制是否命中
- [migrate-and-verify-intent-hardening.md](android/migrate-and-verify-intent-hardening.md) — 按选定策略改清单与启动代码，并分开验证 release 忽略、深链与 CLI fatal
---

## 🎯 使用方法

1. **选择场景**：找到匹配你需求的提示词文件
2. **复制模板**：按模板替换 `[占位符]` 为实际内容
3. **附上上下文**：在 Cursor 中打开相关源文件
4. **验证输出**：运行 `flutter test` 或其他验证命令

---

## 🤝 贡献新提示词

提交 PR 时请包含：

1. **文件名**：清晰描述用途（如 `refactor-to-riverpod.md`）
2. **结构**：
   - 适用场景
   - 输入要求（上下文、参数）
   - 提示词模板（带占位符）
   - 验证步骤
   - 常见问题
3. **实测验证**：确保在真实项目中可用

---

**持续更新中 🚀**

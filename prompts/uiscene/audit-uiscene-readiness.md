# 提示词：审计 UIScene 迁移准备状态

**用途**：审计当前 Flutter iOS 工程是否已采纳 UIScene、AppDelegate 是否定制、哪些代码需要迁移、应该走自动迁移还是手工迁移

---

## 📋 适用场景

- 不确定项目是否需要 UIScene 迁移
- 不确定应该走自动迁移还是手工迁移
- 大型项目，想先审计影响范围再动手

---

## 📥 输入要求

在 Cursor 中准备：

1. **Flutter 版本**：执行 `flutter --version`，粘贴输出
2. **AppDelegate 完整代码**：打开 `ios/Runner/AppDelegate.swift`（或 `.m`/`.h`），确保 AI 能读取
3. **Info.plist**：打开 `ios/Runner/Info.plist`，确保 AI 能读取
4. **工程类型**：纯 Flutter 应用 / add-to-app / 插件项目

---

## 💬 提示词模板

```markdown
我想审计我的 Flutter iOS 工程是否需要 UIScene 迁移，以及应该走自动迁移还是手工迁移。请先审计，不要执行命令或修改文件。

**当前状态**：
- Flutter 版本：[粘贴 `flutter --version` 输出]
- 工程类型：[纯 Flutter 应用 / add-to-app / 插件项目]
- AppDelegate 文件路径：`ios/Runner/AppDelegate.swift`（或 `.m`/`.h`）
- Info.plist 文件路径：`ios/Runner/Info.plist`

**请执行**：

1. **读取文件**：
   - 读取 `ios/Runner/AppDelegate.swift`（或 `.m`/`.h`）的完整内容
   - 读取 `ios/Runner/Info.plist` 的完整内容

2. **判断是否已迁移**：
   - Info.plist 是否已有 `UIApplicationSceneManifest` 键？
   - 如果已有，`UISceneDelegateClassName` 配置是什么？
   - AppDelegate 是否已实现 `FlutterImplicitEngineDelegate`？
   - 如果已迁移，给出结论并停止（无需继续审计）

3. **判断 AppDelegate 是否定制**：
   - 是否只有 `GeneratedPluginRegistrant.register(with: self)` 或类似标准代码？→ 未定制
   - 是否还有以下内容（任一即为已定制）：
     - 自定义 Method Channel 创建
     - 自定义 Platform View 注册
     - 第三方 SDK 初始化（如 Firebase、友盟、极光推送等）
     - 覆盖了 `application:openURL:options:` 或其他生命周期方法
     - 访问 `window?.rootViewController`

4. **识别需要迁移的代码**：
   - 在 `application:didFinishLaunchingWithOptions:` 里有哪些逻辑？
   - 哪些需要迁移到 `didInitializeImplicitFlutterEngine`？
   - 哪些需要保留在 `application:didFinishLaunchingWithOptions:`（如 BGTaskScheduler）？
   - 是否有 UI 生命周期回调（`applicationDidBecomeActive`、`applicationDidEnterBackground` 等）？
   - 如果有，是否需要创建 SceneDelegate？

5. **判断迁移路径**：
   - 如果 Flutter ≥ 3.41 且 AppDelegate 未定制 → 建议自动迁移
   - 如果 Flutter ≥ 3.41 且 AppDelegate 已定制 → 建议手工迁移
   - 如果 Flutter < 3.41 → 建议先升级 Flutter 或手工迁移
   - 如果是 add-to-app → 建议宿主侧迁移
   - 如果是插件项目 → 建议插件迁移（实现 FlutterSceneLifeCycleDelegate）

6. **输出审计报告**：
   - **是否已迁移**：是/否
   - **是否需要迁移**：是（原因）/ 否
   - **推荐迁移路径**：自动迁移 / 手工迁移 / 宿主侧迁移 / 插件迁移
   - **需要迁移的代码清单**（逐行列出）：
     - 插件注册：从 `application:didFinishLaunchingWithOptions:` 迁移到 `didInitializeImplicitFlutterEngine`
     - Method Channel 创建：同上
     - 第三方 SDK 初始化：判断是否需要迁移（列出每个 SDK 及建议）
     - UI 生命周期回调：迁移到 SceneDelegate（列出每个回调）
   - **预计影响范围**：涉及哪些文件、多少行代码
   - **常见坑提示**：根据当前代码，可能遇到的问题（如访问 `window?.rootViewController`）

**约束**：
- 只审计，不执行命令，不修改文件
- 如果 AppDelegate 或 Info.plist 读取失败，明确告知
- 以官方文档为准：Flutter 3.41+ 自动迁移、Xcode 27 强制 UIScene
```

---

## ✅ 验证步骤

审计完成后确认：

```markdown
AI 应输出审计报告，包含：

1. **是否已迁移**：
   - 已迁移 → 给出当前配置，建议停止
   - 未迁移 → 继续审计

2. **推荐迁移路径**：
   - 自动迁移（Flutter ≥ 3.41 且 AppDelegate 未定制）
   - 手工迁移（Flutter < 3.41 或 AppDelegate 已定制）
   - 宿主侧迁移（add-to-app）
   - 插件迁移（插件项目）

3. **需要迁移的代码清单**：
   - 逐行列出每个需要迁移的调用
   - 说明从哪迁移到哪（如 `application:didFinishLaunchingWithOptions:` → `didInitializeImplicitFlutterEngine`）

4. **预计影响范围**：
   - 涉及文件：`AppDelegate.swift`、`Info.plist`、`SceneDelegate.swift`（如需创建）
   - 代码行数估算

5. **常见坑提示**：
   - 如果代码里有 `window?.rootViewController`，警告会崩溃
   - 如果代码里有 UI 生命周期回调，提示需创建 SceneDelegate
```

**检查清单**：

- [ ] AI 已读取 `AppDelegate` 和 `Info.plist` 的完整内容
- [ ] AI 已明确判断是否已迁移
- [ ] AI 已明确推荐迁移路径（自动/手工/宿主侧/插件）
- [ ] AI 已列出需要迁移的代码清单（逐行）
- [ ] AI 已提示可能遇到的常见坑

---

## 🛠️ 常见问题

### 1. AI 说「AppDelegate 未定制，建议自动迁移」，但我有第三方 SDK

**追问**：

```markdown
你说 AppDelegate 未定制，但我看到代码里有 [SDK 名称] 的初始化。请重新判断是否定制，并说明这个 SDK 初始化是否需要迁移到 `didInitializeImplicitFlutterEngine`。
```

### 2. AI 说「已迁移」，但我不确定迁移是否正确

**追问**：

```markdown
你说已迁移，但我想确认迁移是否正确。请检查：
1. Info.plist 的 `UISceneDelegateClassName` 配置是否正确（Swift 用 `$(PRODUCT_MODULE_NAME).SceneDelegate`，ObjC 用 `SceneDelegate`）
2. AppDelegate 是否实现了 `FlutterImplicitEngineDelegate`
3. `didInitializeImplicitFlutterEngine` 里是否有插件注册
4. 是否有遗漏的迁移项
```

### 3. AI 说「需要创建 SceneDelegate」，但没说怎么创建

**追问**：

```markdown
你说需要创建 SceneDelegate，请给出：
1. SceneDelegate 的完整代码（Swift 或 Objective-C，根据我的项目语言）
2. Info.plist 的 `UISceneDelegateClassName` 应该怎么配置
3. 需要迁移哪些 AppDelegate 方法到 SceneDelegate
```

### 4. AI 只给了审计结果，没给迁移步骤

**正常**。这个提示词只做审计，不执行迁移。如果需要迁移，用另一个提示词：[migrate-app-or-plugin-to-uiscene.md](migrate-app-or-plugin-to-uiscene.md)。

### 5. AI 说「需要先升级 Flutter」，但我不想升级

**追问**：

```markdown
我的 Flutter 版本是 [当前版本]，不想升级到 3.41+。请给出手工迁移的步骤（不走自动迁移）。
```

---

## 🔗 相关

- 工作流：[workflows/uiscene-lifecycle-migration.md](../../workflows/uiscene-lifecycle-migration.md)
- 执行迁移：[migrate-app-or-plugin-to-uiscene.md](migrate-app-or-plugin-to-uiscene.md)
- Flutter 官方文档：[UIScene adoption](https://docs.flutter.dev/release/breaking-changes/uiscenedelegate)
- Apple 官方文档：[TN3187: Migrating to the UIKit scene-based life cycle](https://developer.apple.com/documentation/technotes/tn3187-migrating-to-the-uikit-scene-based-life-cycle)

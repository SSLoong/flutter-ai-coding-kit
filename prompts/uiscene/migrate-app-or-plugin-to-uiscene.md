# 提示词：迁移应用或插件到 UIScene

**用途**：按工程类型（Flutter 应用 / add-to-app / 插件）安全应用 UIScene 迁移，给出完整代码 diff 和验证步骤

---

## 📋 适用场景

- 已审计完成（用 [audit-uiscene-readiness.md](audit-uiscene-readiness.md)），明确需要手工迁移
- 自动迁移失败，需要手工修复
- add-to-app 宿主需要迁移
- 插件项目需要支持 UIScene

---

## 📥 输入要求

在 Cursor 中准备：

1. **审计报告**：先执行 [audit-uiscene-readiness.md](audit-uiscene-readiness.md)，粘贴审计结果
2. **工程类型**：纯 Flutter 应用 / add-to-app / 插件项目
3. **语言**：Swift / Objective-C
4. **AppDelegate 完整代码**：确保 AI 能读取 `ios/Runner/AppDelegate.swift`（或 `.m`/`.h`）
5. **Info.plist**：确保 AI 能读取 `ios/Runner/Info.plist`

---

## 💬 提示词模板

```markdown
我需要把我的 Flutter iOS 工程迁移到 UIScene。请根据审计结果，给出完整的迁移代码 diff 和验证步骤。

**当前状态**：
- 工程类型：[纯 Flutter 应用 / add-to-app 宿主 / 插件项目]
- 语言：[Swift / Objective-C]
- Flutter 版本：[粘贴 `flutter --version` 输出]
- 审计结果：[粘贴 audit-uiscene-readiness.md 的审计报告，或简述需要迁移的内容]

**请执行**：

### 1. 读取当前文件

- 读取 `ios/Runner/AppDelegate.swift`（或 `.m`/`.h`）的完整内容
- 读取 `ios/Runner/Info.plist` 的完整内容
- 如果是 add-to-app 且已有 SceneDelegate，读取 `SceneDelegate.swift`（或 `.m`/`.h`）

### 2. 生成迁移 diff

**纯 Flutter 应用 / 插件项目**：

#### 2.1 AppDelegate 迁移

给出完整的 `AppDelegate` 迁移前后对比（diff 格式），包括：

- 新增 `FlutterImplicitEngineDelegate` 协议实现
- 把 `GeneratedPluginRegistrant.register(with: self)` 从 `application:didFinishLaunchingWithOptions:` 迁移到 `didInitializeImplicitFlutterEngine`
- 把 Method Channel 创建从 `application:didFinishLaunchingWithOptions:` 迁移到 `didInitializeImplicitFlutterEngine`
- 把 Platform View 注册从 `application:didFinishLaunchingWithOptions:` 迁移到 `didInitializeImplicitFlutterEngine`
- 第三方 SDK 初始化：判断是否需要迁移（逐个说明）
- 移除或迁移 `window?.rootViewController` 的访问

**迁移前后完整代码**（不要只给片段，给完整文件）：

```swift
// ========== 迁移前 ==========
[粘贴完整的迁移前代码]

// ========== 迁移后 ==========
[粘贴完整的迁移后代码，标注每个改动]
```

#### 2.2 Info.plist 迁移

给出 `Info.plist` 新增的 `UIApplicationSceneManifest` 配置（XML 格式，可直接粘贴）：

```xml
<key>UIApplicationSceneManifest</key>
<dict>
  <key>UIApplicationSupportsMultipleScenes</key>
  <false/>
  <key>UISceneConfigurations</key>
  <dict>
    <key>UIWindowSceneSessionRoleApplication</key>
    <array>
      <dict>
        <key>UISceneClassName</key>
        <string>UIWindowScene</string>
        <key>UISceneDelegateClassName</key>
        <string>[根据语言填：Swift 用 $(PRODUCT_MODULE_NAME).SceneDelegate，ObjC 用 SceneDelegate，或 FlutterSceneDelegate]</string>
        <key>UISceneConfigurationName</key>
        <string>flutter</string>
        <key>UISceneStoryboardFile</key>
        <string>Main</string>
      </dict>
    </array>
  </dict>
</dict>
```

#### 2.3 SceneDelegate 创建（如果需要）

判断是否需要创建 SceneDelegate：
- 如果有 UI 生命周期回调（`applicationDidBecomeActive`、`applicationDidEnterBackground` 等）→ 需要
- 如果有深链处理（`application:openURL:options:`）→ 需要
- 如果没有 → 不需要（直接用 `FlutterSceneDelegate`）

如果需要，给出完整的 `SceneDelegate.swift`（或 `.h` + `.m`）代码：

```swift
import Flutter
import UIKit

class SceneDelegate: FlutterSceneDelegate {
  // [生成完整的 SceneDelegate 代码，包括需要迁移的方法]
  // 每个方法都要调用 super
}
```

**add-to-app 宿主**：

#### 2.1 宿主 AppDelegate 迁移（如果宿主用了 FlutterAppDelegate）

给出宿主 `AppDelegate` 的迁移 diff，增加 `application:configurationForConnecting:options:` 方法：

```swift
override func application(
  _ application: UIApplication,
  configurationForConnecting connectingSceneSession: UISceneSession,
  options: UIScene.ConnectionOptions
) -> UISceneConfiguration {
  let configuration = UISceneConfiguration(
    name: nil,
    sessionRole: connectingSceneSession.role
  )
  configuration.delegateClass = FlutterSceneDelegate.self
  return configuration
}
```

#### 2.2 宿主 SceneDelegate 迁移

给出宿主 `SceneDelegate` 的迁移 diff：

- 从 `UIResponder, UIWindowSceneDelegate` 改为继承 `FlutterSceneDelegate`
- 或实现 `FlutterSceneLifeCycleProvider` 协议并手工转发回调

```swift
// ========== 迁移前 ==========
class SceneDelegate: UIResponder, UIWindowSceneDelegate { }

// ========== 迁移后 ==========
class SceneDelegate: FlutterSceneDelegate { }
```

**插件项目**：

#### 2.1 插件类迁移

给出插件类的迁移 diff：

- 新增 `FlutterSceneLifeCycleDelegate` 协议实现
- 在 `register(with:)` 里同时注册 `addApplicationDelegate` 和 `addSceneDelegate`
- 实现需要的 scene 生命周期回调（如 `scene:openURLContexts:`、`sceneDidBecomeActive` 等）
- 把原先在 `application:didFinishLaunchingWithOptions:` 依赖 `launchOptions` 的逻辑迁移到 `scene:willConnectToSession:options:`

```swift
// ========== 迁移前 ==========
public final class MyPlugin: NSObject, FlutterPlugin {
  public static func register(with registrar: FlutterPluginRegistrar) {
    let instance = MyPlugin()
    registrar.addApplicationDelegate(instance)
  }
  
  public func application(
    _ application: UIApplication,
    openURL url: URL,
    options: [UIApplication.OpenURLOptionsKey: Any]
  ) -> Bool {
    // 处理深链
    return true
  }
}

// ========== 迁移后 ==========
public final class MyPlugin: NSObject, FlutterPlugin, FlutterSceneLifeCycleDelegate {
  public static func register(with registrar: FlutterPluginRegistrar) {
    let instance = MyPlugin()
    registrar.addApplicationDelegate(instance)  // 兼容未迁移应用
    registrar.addSceneDelegate(instance)        // 支持已迁移应用
  }
  
  // AppDelegate 回调（保留，兼容未迁移应用）
  public func application(
    _ application: UIApplication,
    openURL url: URL,
    options: [UIApplication.OpenURLOptionsKey: Any]
  ) -> Bool {
    // 处理深链
    return true
  }
  
  // SceneDelegate 回调（新增）
  public func scene(
    _ scene: UIScene,
    openURLContexts URLContexts: Set<UIOpenURLContext>
  ) -> Bool {
    // 处理深链
    for context in URLContexts {
      print("插件收到 URL: \(context.url)")
    }
    return true
  }
}
```

### 3. 生成验证步骤

给出完整的验证命令清单：

```bash
# 1. 清理构建缓存
flutter clean

# 2. 重新编译
flutter build ios --debug

# 3. 真机或模拟器启动
flutter run --debug

# 4. 验证启动（预期：应用正常启动，不崩溃）

# 5. 验证深链（如果应用有）
# - 冷启动深链：应用未运行时，在 Safari 或其他应用打开应用的 URL scheme 或 Universal Link
# - 运行时深链：应用运行时，打开深链，应用切回前台
# - 预期：应用能收到 URL 并正确路由

# 6. 验证前后台切换
# - 切到后台（Home 键）
# - 切回前台
# - 预期：Flutter 应用状态正常（如 LifecycleState.resumed）

# 7. 验证插件回调（如果应用用了需要 scene 回调的插件）
# - 如 local_auth 生物识别、uni_links 深链、推送打开等
# - 预期：插件能收到回调
```

### 4. 给出常见坑提示

根据当前代码，列出可能遇到的问题：

- 如果代码里有 `window?.rootViewController`，提示会崩溃，给出修复方案
- 如果 Swift 项目的 `UISceneDelegateClassName` 写死了类名，提示改为 `$(PRODUCT_MODULE_NAME).SceneDelegate`
- 如果 Objective-C 项目的 `UISceneDelegateClassName` 用了 `$(PRODUCT_MODULE_NAME)` 前缀，提示去掉
- 如果 SceneDelegate 方法未调用 `super`，提示必须调用

**约束**：
- 给出完整代码，不要只给片段
- 迁移前后代码都要完整（不要「// ... 其他代码保持不变」）
- Swift 和 Objective-C 的类名格式不同，要分别说明
- 验证步骤要包含编译、启动、深链、前后台、插件回调
- 以官方文档为准：Flutter 3.41+、Xcode 27 强制 UIScene
```

---

## ✅ 验证步骤

迁移完成后确认：

```markdown
AI 应输出：

1. **完整的迁移前后代码对比**（AppDelegate、Info.plist、SceneDelegate）
2. **验证命令清单**（编译、启动、深链、前后台、插件回调）
3. **常见坑提示**（根据当前代码）

然后：

1. 复制 AI 生成的迁移后代码，替换原文件
2. 执行验证命令清单
3. 如果验证失败，把完整报错粘贴给 AI，要求修复
```

**检查清单**：

- [ ] AI 给出了完整的迁移前后代码（不是片段）
- [ ] `AppDelegate` 新增了 `FlutterImplicitEngineDelegate` 实现
- [ ] 插件注册、Method Channel、Platform View 创建已迁移到 `didInitializeImplicitFlutterEngine`
- [ ] `Info.plist` 新增了 `UIApplicationSceneManifest` 配置
- [ ] `UISceneDelegateClassName` 格式正确（Swift 用 `$(PRODUCT_MODULE_NAME).SceneDelegate`，ObjC 用 `SceneDelegate`）
- [ ] 如果需要 SceneDelegate，AI 给出了完整代码且每个方法都调用 `super`
- [ ] AI 给出了验证命令清单
- [ ] 验证通过：应用正常启动、深链正常、前后台正常、插件回调正常

---

## 🛠️ 常见问题

### 1. AI 只给了部分代码，没给完整文件

**追问**：

```markdown
你只给了部分代码。请给出完整的 AppDelegate 迁移后代码（从 `import` 到文件结尾），不要用「// ... 其他代码保持不变」。
```

### 2. AI 生成的 SceneDelegate 没有调用 super

**追问**：

```markdown
你生成的 SceneDelegate 的 `sceneDidBecomeActive` 方法未调用 `super.sceneDidBecomeActive(scene)`。这会导致 Flutter 和插件收不到回调。请修复。
```

### 3. 迁移后编译失败，报错 `window?.rootViewController is nil`

**追问**：

```markdown
迁移后编译通过，但启动崩溃，日志如下：

[粘贴完整崩溃日志]

请分析原因并给出修复方案。
```

### 4. 迁移后深链不工作

**追问**：

```markdown
迁移后应用能正常启动，但点击深链后应用打开，Dart 侧收不到 URL。日志如下：

[粘贴日志]

请排查：
1. SceneDelegate 是否实现了 `scene:openURLContexts:`
2. 是否调用了 `super`
3. Info.plist 的 `UISceneDelegateClassName` 是否正确
```

### 5. AI 说「不需要创建 SceneDelegate」，但我有深链逻辑

**追问**：

```markdown
你说不需要创建 SceneDelegate，但我的 AppDelegate 里有 `application:openURL:options:` 方法处理深链。请重新判断是否需要创建 SceneDelegate，并给出完整代码。
```

### 6. Swift 项目，AI 生成的 `UISceneDelegateClassName` 写死了 `Runner.SceneDelegate`

**追问**：

```markdown
你生成的 Info.plist 里 `UISceneDelegateClassName` 是 `Runner.SceneDelegate`，这是写死的。如果模块名变化会找不到类。请改为 `$(PRODUCT_MODULE_NAME).SceneDelegate`。
```

### 7. 插件项目，AI 只给了 SceneDelegate 回调，没保留 AppDelegate 回调

**追问**：

```markdown
你生成的插件代码只实现了 `scene:openURLContexts:`，但删除了原先的 `application:openURL:options:`。插件应该同时实现两者，兼容未迁移和已迁移的应用。请修复。
```

---

## 🔗 相关

- 工作流：[workflows/uiscene-lifecycle-migration.md](../../workflows/uiscene-lifecycle-migration.md)
- 审计准备状态：[audit-uiscene-readiness.md](audit-uiscene-readiness.md)
- Flutter 官方文档：[UIScene adoption](https://docs.flutter.dev/release/breaking-changes/uiscenedelegate)
- Apple 官方文档：[TN3187: Migrating to the UIKit scene-based life cycle](https://developer.apple.com/documentation/technotes/tn3187-migrating-to-the-uikit-scene-based-life-cycle)

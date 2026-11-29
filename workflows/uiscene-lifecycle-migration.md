# Flutter iOS UIScene 生命周期迁移

**将 Flutter iOS 应用、add-to-app 集成或插件迁移到 Apple 要求的 UIScene 生命周期**

> 作者：Loong (SSLoong) | 日期：2026-11-29

本文对齐 **Flutter 3.41+**（包含自动迁移机制）和 Apple 官方文档 [TN3187: Migrating to the UIKit scene-based life cycle](https://developer.apple.com/documentation/technotes/tn3187-migrating-to-the-uikit-scene-based-life-cycle)、Flutter 官方文档 [UIScene adoption](https://docs.flutter.dev/release/breaking-changes/uiscenedelegate)。

**版本要求**：
- Flutter 3.41+ 可自动迁移未定制的 AppDelegate
- Flutter < 3.41 或已定制 AppDelegate，需手工迁移
- Xcode 27（iOS 27 SDK）起，未迁移应用无法启动

**核心认知**：Apple 在 WWDC25 宣布，从 iOS 26 之后的下一个主要版本开始，用最新 SDK 构建的 UIKit 应用必须采用 UIScene 生命周期，否则无法启动。Flutter 官方明确：**从 Xcode 27（iOS 27 SDK）起，未采纳 UIScene 的 Flutter iOS 应用会在启动时失败**。

---

## 📋 背景

传统 UIKit 应用的 UI 生命周期由 `UIApplicationDelegate` 管理（`applicationDidBecomeActive`、`applicationDidEnterBackground` 等）。iOS 13 引入 UIScene 后，Apple 将 UI 生命周期职责从 `AppDelegate` 分离到 `SceneDelegate`：

- **AppDelegate**：处理进程事件、远程推送、后台执行等应用级生命周期
- **SceneDelegate**：处理 UI 实例（scene）的生命周期，包括前后台切换、深链、Universal Link、快捷方式等

Flutter 3.41 之前，Flutter iOS 应用默认未启用 UIScene。Flutter 3.41 起，UIScene 成为默认配置，并为未定制的 AppDelegate 提供自动迁移。如果你的项目满足以下任一条件，需要手工迁移：

1. 定制过 `AppDelegate`（如注册 Method Channel、Platform View、第三方 SDK）
2. Flutter 版本 < 3.41
3. add-to-app 宿主应用（包括 SwiftUI 宿主）
4. Flutter 插件作者，插件使用了 iOS 应用生命周期事件

AI 在此流程中适合：
- 审计 `AppDelegate` 和 `Info.plist`，判断是否已采纳 UIScene
- 识别哪些代码需要从 `application:didFinishLaunchingWithOptions:` 迁移到 `didInitializeImplicitFlutterEngine` 或 SceneDelegate
- 起草迁移 diff（Swift 或 Objective-C）
- 解读官方文档并对齐迁移步骤

AI **不适合**：
- 在未确认工程类型（纯 Flutter / add-to-app / 插件）时直接改启动代码
- 跳过真机/模拟器启动验证就宣称完成
- 编造不存在的 API 或迁移路径

---

## 🎯 目标

- ✅ 判断该不该迁移、是走自动迁移还是手工迁移
- ✅ 手工迁移：AppDelegate 实现 `FlutterImplicitEngineDelegate`，把插件注册、Method Channel、Platform View 创建挪到 `didInitializeImplicitFlutterEngine`
- ✅ 迁移 `Info.plist`，添加 `UIApplicationSceneManifest` 配置
- ✅ 需要时创建或更新 `SceneDelegate`（子类化 `FlutterSceneDelegate` 或实现 `FlutterSceneLifeCycleProvider`）
- ✅ add-to-app 宿主切到 `FlutterSceneDelegate`，确保深链、推送、插件回调能正常工作
- ✅ 插件作者：实现 `FlutterSceneLifeCycleDelegate`，用 `registrar.addSceneDelegate` 注册
- ✅ 验证启动、冷启动深链、插件回调正常

---

## 🔧 适用场景

| 场景 | 适合度 | 说明 |
|------|--------|------|
| Flutter ≥ 3.41，AppDelegate 未定制 | ⭐⭐⭐⭐⭐ | 自动迁移，只需触发 build/run |
| Flutter ≥ 3.41，AppDelegate 已定制 | ⭐⭐⭐⭐⭐ | 手工迁移 AppDelegate 和 Info.plist |
| Flutter < 3.41 | ⭐⭐⭐⭐⭐ | 先升级 Flutter，或手工迁移 |
| add-to-app 宿主（UIKit） | ⭐⭐⭐⭐⭐ | 创建或更新 SceneDelegate 子类化 FlutterSceneDelegate |
| add-to-app 宿主（SwiftUI） | ⭐⭐⭐⭐⭐ | AppDelegate 配置 FlutterSceneDelegate |
| 插件作者，插件用了 UI 生命周期 | ⭐⭐⭐⭐⭐ | 实现 FlutterSceneLifeCycleDelegate |
| 应用不支持 iOS，只 Android | ⭐ | 不需要迁移 |

**怎么选：**

- **自动迁移（Flutter ≥ 3.41 且 AppDelegate 未定制）**：直接 `flutter run` 或 `flutter build ios`，工具输出 `Finished migration to UIScene lifecycle` 即完成。
- **手工迁移（Flutter < 3.41 或 AppDelegate 已定制）**：按本文 Step 2-9。
- **add-to-app**：宿主侧创建或更新 SceneDelegate，见 Step 7。
- **插件作者**：实现 FlutterSceneLifeCycleDelegate，见 Step 8。

---

## 🚀 完整流程

下面用「Flutter 应用已定制 AppDelegate」和「add-to-app UIKit 宿主」贯穿流程。包名 `com.example.my_app` / `my_app` 换成你的。

### Step 0: 准备上下文

**人工操作**：在 Cursor 里打开 `ios/Runner/AppDelegate.swift`（或 `.m`/`.h`）、`ios/Runner/Info.plist`，以及 `pubspec.yaml` 确认 Flutter 版本。

**判断场景**：
- Flutter 版本是否 ≥ 3.41？执行 `flutter --version`
- `AppDelegate` 是否定制过？是否有自己的 Method Channel、Platform View、第三方 SDK 注册？
- `Info.plist` 是否已有 `UIApplicationSceneManifest` 键？
- 是纯 Flutter 应用、add-to-app、还是插件？

---

### Step 1: 判断是否必须迁移，以及走哪条路径

**人工决策**：

1. **检查 Flutter 版本**：
   ```bash
   flutter --version
   ```
   如果 < 3.41，建议先升级 Flutter，或继续手工迁移。
   
2. **检查 Info.plist**：
   打开 `ios/Runner/Info.plist`，查找是否已有 `UIApplicationSceneManifest` 键。
   - 如果已有且配置了 `UISceneDelegateClassName`，说明已迁移过，跳过本流程。
   - 如果没有，继续。

3. **检查 AppDelegate**：
   打开 `ios/Runner/AppDelegate.swift` 或 `.m`，查看是否：
   - 只有 `GeneratedPluginRegistrant.register(with: self)` 或类似标准代码？→ 未定制
   - 还有自己的 Method Channel、Platform View、`application:didFinishLaunchingWithOptions:` 里的第三方 SDK？→ 已定制

4. **工程类型**：
   - 纯 Flutter 应用（`flutter create` 创建）？
   - add-to-app（Flutter 嵌入已有 iOS 应用）？
   - 插件项目（`flutter create --template=plugin`）？

**决策表**：

| Flutter 版本 | AppDelegate 是否定制 | 迁移路径 |
|-------------|-------------------|---------|
| ≥ 3.41 | 否 | Step 1A：自动迁移 |
| ≥ 3.41 | 是 | Step 2-6：手工迁移 |
| < 3.41 | 任意 | Step 2-6：手工迁移 |
| add-to-app | 任意 | Step 7：宿主侧迁移 |
| 插件项目 | 任意 | Step 8：插件迁移 |

---

### Step 1A: 未定制 AppDelegate 且 Flutter ≥ 3.41 —— 自动迁移

**适用条件**：
- Flutter ≥ 3.41
- `AppDelegate` 未定制（只有 `GeneratedPluginRegistrant.register(with: self)`）

**人工操作**：

```bash
cd /path/to/my_app
flutter run
# 或
flutter build ios --release
```

工具会检测并自动迁移。成功时输出：

```
Finished migration to UIScene lifecycle
```

**验证**：
1. 检查 `ios/Runner/AppDelegate.swift`，应新增 `FlutterImplicitEngineDelegate` 实现
2. 检查 `ios/Runner/Info.plist`，应新增 `UIApplicationSceneManifest` 配置
3. 真机或模拟器启动，确认无崩溃

如果自动迁移失败或工具警告，继续手工迁移（Step 2）。

**AI 提示词**（可复制）：

```markdown
我的 Flutter 版本是 3.41+，AppDelegate 未定制，想走自动迁移。请生成验证命令并解读输出。

**当前状态**：
- Flutter 版本：[粘贴 `flutter --version` 输出]
- AppDelegate 内容：[粘贴 ios/Runner/AppDelegate.swift 或 .m 的完整代码]
- Info.plist 是否已有 UIApplicationSceneManifest：[是/否]

**请执行**：
1. 生成 `flutter run` 或 `flutter build ios` 命令
2. 执行后，粘贴完整输出
3. 判断是否自动迁移成功（查找 "Finished migration to UIScene lifecycle"）
4. 如果成功，列出应新增的文件/配置
5. 如果失败，说明原因并建议下一步（手工迁移）

**约束**：
- 不要跳过验证直接宣称完成
- 如果 AppDelegate 已定制，明确告知需走手工迁移
```

**检查点**：
- [ ] `flutter run` 或 `flutter build ios` 输出 `Finished migration to UIScene lifecycle`
- [ ] `AppDelegate` 新增 `FlutterImplicitEngineDelegate` 实现
- [ ] `Info.plist` 新增 `UIApplicationSceneManifest` 配置
- [ ] 应用能正常启动

如果自动迁移完成，跳到 Step 9 验证。否则继续 Step 2。

---

### Step 2: 手工迁移 AppDelegate —— 实现 FlutterImplicitEngineDelegate

**适用条件**：
- Flutter < 3.41 或 AppDelegate 已定制
- 纯 Flutter 应用或插件项目

Flutter 3.41+ 要求 `AppDelegate` 实现 `FlutterImplicitEngineDelegate` 协议，并把插件注册、Method Channel 创建从 `application:didFinishLaunchingWithOptions:` 挪到 `didInitializeImplicitFlutterEngine`。

#### 迁移前（典型已定制 AppDelegate）

**Swift**：

```swift
import UIKit
import Flutter

@objc class AppDelegate: FlutterAppDelegate {
  override func application(
    _ application: UIApplication,
    didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?
  ) -> Bool {
    // 插件注册
    GeneratedPluginRegistrant.register(with: self)
    
    // 创建 Method Channel（❌ 错误位置）
    let controller = window?.rootViewController as! FlutterViewController
    let batteryChannel = FlutterMethodChannel(
      name: "samples.flutter.dev/battery",
      binaryMessenger: controller.binaryMessenger
    )
    
    return super.application(application, didFinishLaunchingWithOptions: launchOptions)
  }
}
```

**Objective-C**：

```objc
#import "AppDelegate.h"
#import <Flutter/Flutter.h>
#import "GeneratedPluginRegistrant.h"

@implementation AppDelegate

- (BOOL)application:(UIApplication *)application
    didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
  // 插件注册
  [GeneratedPluginRegistrant registerWithRegistry:self];
  
  // 创建 Method Channel（❌ 错误位置）
  FlutterViewController *controller = (FlutterViewController *)self.window.rootViewController;
  FlutterMethodChannel *batteryChannel = [FlutterMethodChannel
      methodChannelWithName:@"samples.flutter.dev/battery"
            binaryMessenger:controller.binaryMessenger];
  
  return [super application:application didFinishLaunchingWithOptions:launchOptions];
}

@end
```

**问题**：
1. 迁移到 UIScene 后，`application:didFinishLaunchingWithOptions:` 时 `window` 还未创建，强转 `window?.rootViewController` 为 `FlutterViewController` 会崩溃。
2. 插件注册从 UIKit 的 `application:didFinishLaunchingWithOptions:` 移到 Flutter 的 `didInitializeImplicitFlutterEngine` 后执行。

#### 迁移后

**Swift**：

```swift
import UIKit
import Flutter

@objc class AppDelegate: FlutterAppDelegate, FlutterImplicitEngineDelegate {
  override func application(
    _ application: UIApplication,
    didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?
  ) -> Bool {
    // ❌ 不要在这里注册插件、创建 Method Channel、访问 FlutterViewController
    return super.application(application, didFinishLaunchingWithOptions: launchOptions)
  }
  
  // ✅ 新增回调
  func didInitializeImplicitFlutterEngine(_ engineBridge: FlutterImplicitEngineBridge) {
    // 插件注册
    GeneratedPluginRegistrant.register(with: engineBridge.pluginRegistry)
    
    // 创建 Method Channel
    let batteryChannel = FlutterMethodChannel(
      name: "samples.flutter.dev/battery",
      binaryMessenger: engineBridge.applicationRegistrar.messenger()
    )
    
    // 创建 Platform View
    let factory = FLNativeViewFactory(messenger: engineBridge.applicationRegistrar.messenger())
    engineBridge.applicationRegistrar.register(factory, withId: "myNativeView")
  }
}
```

**Objective-C**：

头文件 `AppDelegate.h`：

```objc
#import <Flutter/Flutter.h>

@interface AppDelegate : FlutterAppDelegate <FlutterImplicitEngineDelegate>

@end
```

实现文件 `AppDelegate.m`：

```objc
#import "AppDelegate.h"
#import "GeneratedPluginRegistrant.h"

@implementation AppDelegate

- (BOOL)application:(UIApplication *)application
    didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
  // ❌ 不要在这里注册插件、创建 Method Channel、访问 FlutterViewController
  return [super application:application didFinishLaunchingWithOptions:launchOptions];
}

// ✅ 新增回调
- (void)didInitializeImplicitFlutterEngine:(NSObject<FlutterImplicitEngineBridge>*)engineBridge {
  // 插件注册
  [GeneratedPluginRegistrant registerWithRegistry:engineBridge.pluginRegistry];
  
  // 创建 Method Channel
  FlutterMethodChannel* batteryChannel = [FlutterMethodChannel
      methodChannelWithName:@"samples.flutter.dev/battery"
            binaryMessenger:engineBridge.applicationRegistrar.messenger];
  
  // 创建 Platform View
  FLNativeViewFactory* factory =
      [[FLNativeViewFactory alloc] initWithMessenger:engineBridge.applicationRegistrar.messenger];
  [engineBridge.applicationRegistrar registerViewFactory:factory withId:@"myNativeView"];
}

@end
```

**AI 提示词**（可复制）：见 [prompts/uiscene/migrate-app-or-plugin-to-uiscene.md](../prompts/uiscene/migrate-app-or-plugin-to-uiscene.md)。

**关键点**：
- `FlutterImplicitEngineDelegate` 是 Flutter 3.38+ 引入的协议
- `didInitializeImplicitFlutterEngine` 在 UIScene 的 `scene:willConnectToSession:options:` 时调用，此时 Flutter 引擎已初始化
- `engineBridge.pluginRegistry` 用于插件注册
- `engineBridge.applicationRegistrar.messenger()` 用于 Method Channel / Platform View

**常见坑**：
- 不要在 `application:didFinishLaunchingWithOptions:` 里访问 `window?.rootViewController`，会崩溃
- 第三方 SDK 如需在 `application:didFinishLaunchingWithOptions:` 完成前初始化（如 `BGTaskScheduler`、`UNUserNotificationCenter`），保留在 `application:didFinishLaunchingWithOptions:`

---

### Step 3: 迁移 Info.plist —— 添加 UIApplicationSceneManifest

**人工操作**：

1. 打开 `ios/Runner/Info.plist`（Xcode 或文本编辑器）
2. 添加以下配置：

**XML 格式**（推荐直接编辑）：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "https://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <!-- 其他已有配置 -->
  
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
          <string>FlutterSceneDelegate</string>
          <key>UISceneConfigurationName</key>
          <string>flutter</string>
          <key>UISceneStoryboardFile</key>
          <string>Main</string>
        </dict>
      </array>
    </dict>
  </dict>
</dict>
</plist>
```

**Xcode 编辑器格式**：

在 Xcode 的 Info.plist 编辑器中：

1. 添加 `Application Scene Manifest` (UIApplicationSceneManifest)
2. 展开，添加 `Enable Multiple Scenes` (UIApplicationSupportsMultipleScenes) = NO
3. 添加 `Scene Configurations` (UISceneConfigurations)
4. 展开 `Scene Configurations`，添加 `Application Session Role` (UIWindowSceneSessionRoleApplication)
5. 展开 `Application Session Role`，添加 `Item 0`
6. 在 `Item 0` 下添加：
   - `Configuration Name` (UISceneConfigurationName) = flutter
   - `Delegate Class Name` (UISceneDelegateClassName) = FlutterSceneDelegate
   - `Scene Class Name` (UISceneClassName) = UIWindowScene
   - `Storyboard Name` (UISceneStoryboardFile) = Main

**关键字段**：

| 键 | 值 | 说明 |
|----|----|----|
| `UIApplicationSupportsMultipleScenes` | `false` | 是否支持多 scene（大多数应用不需要） |
| `UISceneConfigurationName` | `flutter` | 配置名称（可自定义） |
| `UISceneDelegateClassName` | `FlutterSceneDelegate` | Scene 代理类名 |
| `UISceneClassName` | `UIWindowScene` | Scene 类名 |
| `UISceneStoryboardFile` | `Main` | Storyboard 文件名 |

**多 scene 支持**（可选）：
- 如果应用需要支持多 scene（如 iPad 分屏），设置 `UIApplicationSupportsMultipleScenes` 为 `true`
- Flutter 对多 scene 的支持仍在进行中，大多数应用应保持 `false`

**AI 提示词**（可复制）：

```markdown
请帮我生成 Info.plist 的 UIApplicationSceneManifest 配置。

**当前状态**：
- 是否需要多 scene 支持：[否（默认）/ 是]
- 是否需要自定义 SceneDelegate：[否，用 FlutterSceneDelegate / 是，类名为 XXX]

**请生成**：
1. XML 格式的完整配置（可直接粘贴到 Info.plist）
2. 如果需要自定义 SceneDelegate，Swift 和 Objective-C 的类名应分别写什么

**约束**：
- Swift 项目：UISceneDelegateClassName 用 `$(PRODUCT_MODULE_NAME).SceneDelegate`
- Objective-C 项目：UISceneDelegateClassName 用 `SceneDelegate`
```

**检查点**：
- [ ] `Info.plist` 新增 `UIApplicationSceneManifest` 键
- [ ] `UISceneDelegateClassName` 设为 `FlutterSceneDelegate`（或自定义类名）
- [ ] `UIApplicationSupportsMultipleScenes` 设为 `false`（除非明确需要多 scene）

---

### Step 4: 迁移应用生命周期回调（如果有）

如果你的 `AppDelegate` 实现了以下已废弃的 UI 生命周期方法，需要迁移到 SceneDelegate：

| AppDelegate 方法 | SceneDelegate 对应方法 |
|-----------------|----------------------|
| `applicationDidBecomeActive` | `sceneDidBecomeActive` |
| `applicationWillResignActive` | `sceneWillResignActive` |
| `applicationDidEnterBackground` | `sceneDidEnterBackground` |
| `applicationWillEnterForeground` | `sceneWillEnterForeground` |
| `application:openURL:options:` | `scene:openURLContexts:` |
| `application:continueUserActivity:restorationHandler:` | `scene:continueUserActivity:` |
| `application:performActionForShortcutItem:completionHandler:` | `windowScene:performActionForShortcutItem:completionHandler:` |

**人工操作**：

1. 检查 `AppDelegate` 是否实现了上述方法
2. 如果有，创建或更新 `SceneDelegate`（见 Step 5）
3. 把逻辑迁移到对应的 SceneDelegate 方法

**常见场景**：

- **深链 / Universal Link**：从 `application:openURL:options:` 迁移到 `scene:openURLContexts:`
- **推送通知打开**：如果推送打开时有 URL 路由，也需迁移到 `scene:openURLContexts:`
- **前后台切换**：从 `applicationDidEnterBackground` 迁移到 `sceneDidEnterBackground`

**注意**：
- **进程级事件**（如远程推送注册、后台任务）仍在 `AppDelegate`
- **UI 级事件**（如深链、前后台、快捷方式）迁移到 `SceneDelegate`

---

### Step 5: 创建或更新 SceneDelegate（如果需要）

**适用场景**：
- 需要自定义 scene 生命周期逻辑
- 需要处理深链、Universal Link、快捷方式
- 迁移了原 AppDelegate 的 UI 生命周期方法

如果不需要自定义逻辑，可直接用 `FlutterSceneDelegate`（已在 Step 3 的 Info.plist 配置）。

#### 创建 SceneDelegate

**Swift**：

1. 在 Xcode 中，右键 `Runner` 文件夹 → New File → Swift File
2. 文件名：`SceneDelegate.swift`
3. 内容：

```swift
import Flutter
import UIKit

class SceneDelegate: FlutterSceneDelegate {
  override func sceneDidBecomeActive(_ scene: UIScene) {
    super.sceneDidBecomeActive(scene)
    
    // 自定义逻辑：应用进入前台
  }
  
  override func sceneDidEnterBackground(_ scene: UIScene) {
    super.sceneDidEnterBackground(scene)
    
    // 自定义逻辑：应用进入后台
  }
  
  override func scene(
    _ scene: UIScene,
    openURLContexts URLContexts: Set<UIOpenURLContext>
  ) {
    super.scene(scene, openURLContexts: URLContexts)
    
    // 自定义逻辑：处理深链
    for context in URLContexts {
      print("打开 URL: \(context.url)")
    }
  }
}
```

**Objective-C**：

1. 创建 `SceneDelegate.h` 和 `SceneDelegate.m`

`SceneDelegate.h`：

```objc
#import <Flutter/Flutter.h>
#import <UIKit/UIKit.h>

@interface SceneDelegate : FlutterSceneDelegate

@end
```

`SceneDelegate.m`：

```objc
#import "SceneDelegate.h"

@implementation SceneDelegate

- (void)sceneDidBecomeActive:(UIScene *)scene {
  [super sceneDidBecomeActive:scene];
  
  // 自定义逻辑：应用进入前台
}

- (void)sceneDidEnterBackground:(UIScene *)scene {
  [super sceneDidEnterBackground:scene];
  
  // 自定义逻辑：应用进入后台
}

- (void)scene:(UIScene *)scene openURLContexts:(NSSet<UIOpenURLContext *> *)URLContexts {
  [super scene:scene openURLContexts:URLContexts];
  
  // 自定义逻辑：处理深链
  for (UIOpenURLContext *context in URLContexts) {
    NSLog(@"打开 URL: %@", context.URL);
  }
}

@end
```

#### 更新 Info.plist 的 UISceneDelegateClassName

**Swift**：

```xml
<key>UISceneDelegateClassName</key>
<string>$(PRODUCT_MODULE_NAME).SceneDelegate</string>
```

**Objective-C**：

```xml
<key>UISceneDelegateClassName</key>
<string>SceneDelegate</string>
```

**关键点**：
- **必须调用 `super`**：覆盖 `FlutterSceneDelegate` 的方法时，必须调用 `super`，否则 Flutter 和插件收不到回调
- **Swift 类名格式**：`$(PRODUCT_MODULE_NAME).SceneDelegate`，不能写死为 `Runner.SceneDelegate`（模块名可能变化）
- **Objective-C 类名格式**：直接写 `SceneDelegate`

**AI 提示词**（可复制）：见 [prompts/uiscene/migrate-app-or-plugin-to-uiscene.md](../prompts/uiscene/migrate-app-or-plugin-to-uiscene.md)。

---

### Step 6: 处理平台差异 —— Swift 与 Objective-C

#### Swift 项目

- **UISceneDelegateClassName**：必须用 `$(PRODUCT_MODULE_NAME).SceneDelegate`
- **原因**：Swift 类有 namespace，需要模块名前缀

#### Objective-C 项目

- **UISceneDelegateClassName**：直接用 `SceneDelegate`
- **原因**：Objective-C 类无 namespace

#### 混编项目

如果项目混用 Swift 和 Objective-C，SceneDelegate 用哪种语言，`UISceneDelegateClassName` 就按哪种格式写。

---

### Step 7: add-to-app 宿主侧迁移

**适用场景**：
- Flutter 嵌入已有 iOS 应用（add-to-app）
- 宿主是 UIKit 或 SwiftUI

#### UIKit 宿主

**人工操作**：

1. 创建或更新 `SceneDelegate`，子类化 `FlutterSceneDelegate`：

**Swift**：

```swift
import UIKit
import Flutter

class SceneDelegate: FlutterSceneDelegate {
  // 自定义逻辑（如果需要）
}
```

**Objective-C**：

```objc
#import <Flutter/Flutter.h>
#import <UIKit/UIKit.h>

@interface SceneDelegate : FlutterSceneDelegate

@end
```

2. 更新 `Info.plist`，配置 `UIApplicationSceneManifest`（见 Step 3）

**关键点**：
- `FlutterSceneDelegate` 会把 `scene:openURLContexts:`、`scene:continueUserActivity:` 等转发给 Flutter 插件（如 `local_auth`、`uni_links`）
- 如果宿主已有自己的 SceneDelegate，改为继承 `FlutterSceneDelegate` 而非 `UIResponder`

#### SwiftUI 宿主

**人工操作**：

1. 如果宿主 App 用 `FlutterAppDelegate`，在 `application:configurationForConnecting:options:` 里配置 `FlutterSceneDelegate`：

```swift
import SwiftUI
import Flutter

@Observable
class AppDelegate: FlutterAppDelegate {
  let flutterEngine = FlutterEngine(name: "my flutter engine")
  
  override func application(
    _ application: UIApplication,
    didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?
  ) -> Bool {
    flutterEngine.run()
    return true
  }
  
  // ✅ 配置 FlutterSceneDelegate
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
}

@main
struct MyApp: App {
  @UIApplicationDelegateAdaptor(AppDelegate.self) var appDelegate
  
  var body: some Scene {
    WindowGroup {
      ContentView()
    }
  }
}
```

2. 如果不支持多 scene，在 `Info.plist` 里设置 `UIApplicationSupportsMultipleScenes` 为 `NO`（SwiftUI 默认启用）

**关键点**：
- SwiftUI 默认支持多 scene，大多数应用应关闭
- `configuration.delegateClass = FlutterSceneDelegate.self` 确保 scene 回调转发给 Flutter

---

### Step 8: 插件作者迁移

**适用场景**：
- 你是 Flutter 插件作者
- 插件使用了 iOS 应用生命周期事件（如深链、推送、前后台）

**人工操作**：

1. 更新 `pubspec.yaml`，确保 Flutter ≥ 3.38：

```yaml
environment:
  sdk: ^3.10.0
  flutter: ">=3.38.0"
```

2. 插件类实现 `FlutterSceneLifeCycleDelegate` 协议：

**Swift**：

```swift
import Flutter
import UIKit

public final class MyPlugin: NSObject, FlutterPlugin, FlutterSceneLifeCycleDelegate {
  
  public static func register(with registrar: FlutterPluginRegistrar) {
    let instance = MyPlugin()
    
    // 注册 AppDelegate 回调（兼容未迁移应用）
    registrar.addApplicationDelegate(instance)
    
    // 注册 SceneDelegate 回调（新增）
    registrar.addSceneDelegate(instance)
  }
  
  // AppDelegate 回调（保留，兼容未迁移应用）
  public func application(
    _ application: UIApplication,
    didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?
  ) -> Bool {
    // 初始化逻辑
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
  
  public func sceneDidBecomeActive(_ scene: UIScene) {
    // 应用进入前台
  }
  
  public func sceneDidEnterBackground(_ scene: UIScene) {
    // 应用进入后台
  }
}
```

**Objective-C**：

```objc
#import <Flutter/Flutter.h>
#import <UIKit/UIKit.h>

@interface MyPlugin : NSObject<FlutterPlugin, FlutterSceneLifeCycleDelegate>

@end
```

```objc
#import "MyPlugin.h"

@implementation MyPlugin

+ (void)registerWithRegistrar:(NSObject<FlutterPluginRegistrar> *)registrar {
  MyPlugin *instance = [[MyPlugin alloc] init];
  
  // 注册 AppDelegate 回调（兼容未迁移应用）
  [registrar addApplicationDelegate:instance];
  
  // 注册 SceneDelegate 回调（新增）
  [registrar addSceneDelegate:instance];
}

// AppDelegate 回调（保留，兼容未迁移应用）
- (BOOL)application:(UIApplication *)application
    didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
  // 初始化逻辑
  return YES;
}

// SceneDelegate 回调（新增）
- (BOOL)scene:(UIScene *)scene openURLContexts:(NSSet<UIOpenURLContext *> *)URLContexts {
  // 处理深链
  for (UIOpenURLContext *context in URLContexts) {
    NSLog(@"插件收到 URL: %@", context.URL);
  }
  return YES;
}

- (void)sceneDidBecomeActive:(UIScene *)scene {
  // 应用进入前台
}

- (void)sceneDidEnterBackground:(UIScene *)scene {
  // 应用进入后台
}

@end
```

3. 迁移原先在 `application:didFinishLaunchingWithOptions:` 的启动逻辑到 `scene:willConnectToSession:options:`（如果有 `launchOptions` 依赖）

**常见场景**：

| AppDelegate 方法 | SceneDelegate 对应方法 |
|-----------------|----------------------|
| `application:didFinishLaunchingWithOptions:` | `scene:willConnectToSession:options:` |
| `application:openURL:options:` | `scene:openURLContexts:` |
| `application:continueUserActivity:restorationHandler:` | `scene:continueUserActivity:` |
| `applicationDidBecomeActive` | `sceneDidBecomeActive` |
| `applicationDidEnterBackground` | `sceneDidEnterBackground` |

**关键点**：
- **同时注册 AppDelegate 和 SceneDelegate**：兼容未迁移和已迁移的应用
- **launchOptions 迁移**：`application:didFinishLaunchingWithOptions:` 的 `launchOptions` 在 UIScene 下为 `nil`，改用 `scene:willConnectToSession:options:` 的 `connectionOptions`

**AI 提示词**（可复制）：见 [prompts/uiscene/migrate-app-or-plugin-to-uiscene.md](../prompts/uiscene/migrate-app-or-plugin-to-uiscene.md)。

---

### Step 9: 验证（必须）

**人工操作**：

```bash
cd /path/to/my_app

# 1. 清理构建缓存
flutter clean

# 2. 重新编译
flutter build ios --debug

# 3. 真机或模拟器启动
flutter run --debug

# 4. 验证启动
# - 应用能正常启动，不崩溃
# - 检查控制台无错误日志

# 5. 验证深链（如果应用有）
# - 在 Safari 或其他应用打开应用的 URL scheme 或 Universal Link
# - 确认应用能收到 URL 并正确路由

# 6. 验证前后台切换
# - 切到后台（Home 键或任务切换）
# - 切回前台
# - 确认 Flutter 应用状态正常（如 `LifecycleState.resumed`）

# 7. 验证插件回调（如果应用用了需要 scene 回调的插件）
# - 如 local_auth 生物识别、uni_links 深链、推送打开等
# - 触发相关功能，确认插件能收到回调
```

**验证清单**：

- [ ] 应用能正常启动，不崩溃
- [ ] 控制台无 `This process does not adopt UIScene lifecycle` 或类似警告
- [ ] 冷启动深链能正确路由（如有）
- [ ] 应用运行时打开深链能正确路由（如有）
- [ ] 前后台切换正常，Flutter 应用状态正常
- [ ] 插件回调正常（如 `local_auth`、`uni_links`、推送打开等）
- [ ] Info.plist 有 `UIApplicationSceneManifest` 配置
- [ ] AppDelegate 实现了 `FlutterImplicitEngineDelegate`（如手工迁移）

**常见失败**：

| 现象 | 原因 | 处理 |
|------|------|------|
| 启动崩溃，日志 `window?.rootViewController is nil` | AppDelegate 在 `application:didFinishLaunchingWithOptions:` 访问 window | 把逻辑迁移到 `didInitializeImplicitFlutterEngine` |
| 深链不工作 | SceneDelegate 未实现 `scene:openURLContexts:` 或未调用 `super` | 检查 SceneDelegate 实现 |
| 插件回调不工作（如 `local_auth`） | SceneDelegate 未子类化 `FlutterSceneDelegate` 或未转发回调 | 确保 SceneDelegate 继承 `FlutterSceneDelegate` 并调用 `super` |
| 前后台切换后 Flutter 状态异常 | SceneDelegate 未转发生命周期回调 | 确保 SceneDelegate 实现并调用 `super` |
| 控制台警告 `UIScene lifecycle will soon be required` | Info.plist 未配置 `UIApplicationSceneManifest` | 检查 Step 3 |

**AI 提示词**（可复制）：

```markdown
我已完成 UIScene 迁移，请帮我生成验证步骤。

**当前状态**：
- 应用类型：[纯 Flutter / add-to-app / 插件]
- 是否有深链：[是/否]
- 是否用了需要 scene 回调的插件：[是（列出插件名）/ 否]

**请生成**：
1. 验证命令清单（编译、运行、测试深链等）
2. 每个命令的预期输出
3. 如果验证失败，给出排查思路

**约束**：
- 必须包含真机或模拟器启动验证
- 如果应用有深链，必须包含冷启动和运行时打开的验证
```

---

### Step 10: 常见坑与排查

#### 坑 1：在 `application:didFinishLaunchingWithOptions:` 访问 `window?.rootViewController`

**现象**：启动崩溃，日志 `Could not cast value of type 'UIWindow' to 'FlutterViewController'` 或 `window is nil`

**原因**：UIScene 下，`application:didFinishLaunchingWithOptions:` 时 window 还未创建

**解决**：把逻辑迁移到 `didInitializeImplicitFlutterEngine`，不要访问 `window?.rootViewController`

#### 坑 2：深链 / Universal Link 不工作

**现象**：点击链接后应用打开，但 Dart 侧收不到 URL

**原因**：
1. SceneDelegate 未实现 `scene:openURLContexts:`
2. 实现了但未调用 `super`
3. Info.plist 的 `UISceneDelegateClassName` 配置错误

**解决**：
1. 检查 SceneDelegate 是否继承 `FlutterSceneDelegate`
2. 检查 `scene:openURLContexts:` 是否调用 `super`
3. 检查 Info.plist 的 `UISceneDelegateClassName` 是否正确（Swift 用 `$(PRODUCT_MODULE_NAME).SceneDelegate`，ObjC 用 `SceneDelegate`）

#### 坑 3：插件回调不工作（如 `local_auth`）

**现象**：生物识别弹窗后，插件回调未触发

**原因**：SceneDelegate 未转发 `scene:continueUserActivity:` 或 `scene:openURLContexts:`

**解决**：确保 SceneDelegate 继承 `FlutterSceneDelegate` 并调用 `super`

#### 坑 4：Swift 项目 `UISceneDelegateClassName` 写死类名

**现象**：编译通过，启动崩溃，日志 `Failed to find or create delegate class named 'Runner.SceneDelegate'`

**原因**：Info.plist 写死了 `Runner.SceneDelegate`，但模块名可能不是 `Runner`

**解决**：用 `$(PRODUCT_MODULE_NAME).SceneDelegate`

#### 坑 5：Objective-C 项目用了 `$(PRODUCT_MODULE_NAME)` 前缀

**现象**：编译通过，启动崩溃，日志 `Class $(PRODUCT_MODULE_NAME).SceneDelegate not found`

**原因**：Objective-C 类无 namespace，不需要模块名前缀

**解决**：直接用 `SceneDelegate`

---

## ✅ 验证清单

完成后确认：

- [ ] Flutter 版本 ≥ 3.41（如走自动迁移）或已手工迁移
- [ ] `Info.plist` 新增 `UIApplicationSceneManifest` 配置
- [ ] `AppDelegate` 实现 `FlutterImplicitEngineDelegate`（手工迁移）
- [ ] 插件注册、Method Channel、Platform View 创建已迁移到 `didInitializeImplicitFlutterEngine`
- [ ] 如有自定义 scene 逻辑，SceneDelegate 继承 `FlutterSceneDelegate` 并调用 `super`
- [ ] Swift 项目：`UISceneDelegateClassName` 用 `$(PRODUCT_MODULE_NAME).SceneDelegate`
- [ ] Objective-C 项目：`UISceneDelegateClassName` 用 `SceneDelegate`
- [ ] 应用能正常启动，不崩溃
- [ ] 冷启动和运行时深链正常（如有）
- [ ] 前后台切换正常
- [ ] 插件回调正常（如有）

---

## 🤔 FAQ

### Q1: Flutter 3.41+ 自动迁移会改哪些文件？

**A**: 自动迁移会修改：
1. `ios/Runner/AppDelegate.swift` 或 `.m`：新增 `FlutterImplicitEngineDelegate` 实现
2. `ios/Runner/Info.plist`：新增 `UIApplicationSceneManifest` 配置

不会修改：
- 已有的自定义 SceneDelegate
- 其他 iOS 配置文件

### Q2: 我的 AppDelegate 只有一行 `GeneratedPluginRegistrant.register(with: self)`，算定制吗？

**A**: **不算**。这是标准代码，Flutter 3.41+ 自动迁移能处理。直接 `flutter run` 或 `flutter build ios` 即可。

### Q3: 我的 AppDelegate 除了插件注册，还有第三方 SDK（如友盟、Firebase），算定制吗？

**A**: **算**。需要手工迁移，判断这些 SDK 的初始化是否依赖 `application:didFinishLaunchingWithOptions:` 完成：
- 如果 SDK 明确要求在 `application:didFinishLaunchingWithOptions:` 完成前初始化（如 `BGTaskScheduler`），保留在 `application:didFinishLaunchingWithOptions:`
- 否则，迁移到 `didInitializeImplicitFlutterEngine`

### Q4: 迁移后，原先在 `applicationDidBecomeActive` 的逻辑放哪？

**A**: 迁移到 SceneDelegate 的 `sceneDidBecomeActive`。创建或更新 SceneDelegate（见 Step 5），继承 `FlutterSceneDelegate`，覆盖 `sceneDidBecomeActive` 并调用 `super`。

### Q5: 多 scene 支持（UIApplicationSupportsMultipleScenes = true）有什么影响？

**A**:
- **启用多 scene**：用户可以同时打开多个应用窗口（如 iPad 分屏）
- **Flutter 支持**：Flutter 对多 scene 的支持仍在进行中，可能有限制
- **建议**：大多数应用应保持 `UIApplicationSupportsMultipleScenes = false`

### Q6: add-to-app 宿主已有自己的 SceneDelegate，怎么迁移？

**A**: 改为继承 `FlutterSceneDelegate` 而非 `UIResponder`：

```swift
// 迁移前
class SceneDelegate: UIResponder, UIWindowSceneDelegate { }

// 迁移后
class SceneDelegate: FlutterSceneDelegate { }
```

如果不能改继承（如宿主有自己的 SceneDelegate 基类），实现 `FlutterSceneLifeCycleProvider` 协议并手工转发回调（见官方文档）。

### Q7: 插件既要兼容未迁移应用，又要支持已迁移应用，怎么做？

**A**: 同时注册 AppDelegate 和 SceneDelegate 回调：

```swift
public static func register(with registrar: FlutterPluginRegistrar) {
  let instance = MyPlugin()
  
  // 兼容未迁移应用
  registrar.addApplicationDelegate(instance)
  
  // 支持已迁移应用
  registrar.addSceneDelegate(instance)
}
```

Flutter 会根据应用是否采纳 UIScene 自动路由回调。

### Q8: 迁移后，`application:openURL:options:` 还会被调用吗？

**A**: **不会**。UIScene 下，深链回调改为 `scene:openURLContexts:`。如果插件同时实现了两者，Flutter 会根据应用是否采纳 UIScene 路由到正确的回调。

### Q9: 迁移后能回退吗？

**A**: 可以临时禁用 UIScene（不推荐）：
1. 在 Info.plist 的 `Application Scene Manifest` 键前加下划线：`_Application Scene Manifest`
2. 重新编译

但这只是临时方案，Xcode 27 之后必须迁移。

### Q10: 我的项目是 Flutter 插件（`flutter create --template=plugin`），也要迁移吗？

**A**: **要**，如果插件使用了 iOS 应用生命周期事件。见 Step 8。

---

## 💡 最佳实践

### 1. 优先走自动迁移

如果 Flutter ≥ 3.41 且 AppDelegate 未定制，直接 `flutter run` 或 `flutter build ios`，省时省力。

### 2. 迁移前先升级 Flutter

Flutter 3.41+ 自动迁移机制更可靠。如果当前 < 3.41，建议先升级。

### 3. 分步迁移，逐步验证

1. 先迁移 AppDelegate（Step 2）
2. 再迁移 Info.plist（Step 3）
3. 编译并验证启动
4. 再迁移 SceneDelegate（Step 5）
5. 再验证深链、前后台、插件回调

不要一次改完再验证，出错难定位。

### 4. 自定义 SceneDelegate 必须调用 super

```swift
// ❌ 错误：未调用 super
override func sceneDidBecomeActive(_ scene: UIScene) {
  // 自定义逻辑
}

// ✅ 正确：先调用 super
override func sceneDidBecomeActive(_ scene: UIScene) {
  super.sceneDidBecomeActive(scene)
  // 自定义逻辑
}
```

### 5. 插件同时注册 AppDelegate 和 SceneDelegate

兼容未迁移和已迁移应用：

```swift
public static func register(with registrar: FlutterPluginRegistrar) {
  let instance = MyPlugin()
  registrar.addApplicationDelegate(instance)
  registrar.addSceneDelegate(instance)
}
```

### 6. Swift 项目用 `$(PRODUCT_MODULE_NAME)` 变量

```xml
<!-- ✅ 正确：动态获取模块名 -->
<key>UISceneDelegateClassName</key>
<string>$(PRODUCT_MODULE_NAME).SceneDelegate</string>

<!-- ❌ 错误：写死模块名 -->
<key>UISceneDelegateClassName</key>
<string>Runner.SceneDelegate</string>
```

### 7. 验证深链时测试冷启动和运行时打开

- **冷启动深链**：应用未运行时，点击链接打开
- **运行时深链**：应用运行时，点击链接切回前台

两者走的代码路径不同，都要验证。

### 8. 阅读官方文档，以官方为准

本文基于官方文档编写，但 Flutter 和 Apple 的 API 可能更新。有疑问时，以官方文档为准：
- Flutter: https://docs.flutter.dev/release/breaking-changes/uiscenedelegate
- Apple: https://developer.apple.com/documentation/technotes/tn3187-migrating-to-the-uikit-scene-based-life-cycle

---

## 🔗 相关资源

- 审计工程是否需要迁移：[prompts/uiscene/audit-uiscene-readiness.md](../prompts/uiscene/audit-uiscene-readiness.md)
- 执行迁移并修复报错：[prompts/uiscene/migrate-app-or-plugin-to-uiscene.md](../prompts/uiscene/migrate-app-or-plugin-to-uiscene.md)
- Flutter 官方文档：[UIScene adoption](https://docs.flutter.dev/release/breaking-changes/uiscenedelegate)
- Flutter add-to-app 文档：[Add a Flutter screen to an iOS app](https://docs.flutter.dev/add-to-app/ios/add-flutter-screen)
- Apple 官方文档：[TN3187: Migrating to the UIKit scene-based life cycle](https://developer.apple.com/documentation/technotes/tn3187-migrating-to-the-uikit-scene-based-life-cycle)
- Apple UIScene 迁移指南：[Transitioning to the UIKit scene-based life cycle](https://developer.apple.com/documentation/uikit/transitioning-to-the-uikit-scene-based-life-cycle)

---

**早迁移，早安心。Xcode 27 就在不远处。**

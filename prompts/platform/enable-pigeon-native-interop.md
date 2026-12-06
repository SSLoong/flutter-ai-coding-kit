# 提示词：启用 Pigeon Native Interop

**用途**：在已决定试用 Native Interop 的前提下，改 `@ConfigurePigeon`、生成、按官方方式注册与 Dart 侧接入

---

## 📋 适用场景

- 判断已完成（见 [audit-pigeon-native-interop-fit.md](audit-pigeon-native-interop-fit.md)），决定试用 Native Interop
- 从平台通道迁移到 Native Interop，或新建 Native Interop 通道
- 需要同步调用、高频数据流、或后台 isolate 直调宿主

---

## 📥 输入要求

在 Cursor 中准备：

1. **决策确认**：
   - 已明确目标只在 Android / iOS / macOS（不含 Windows / Linux）
   - 已明确不需要 `@TaskQueue`
   - 已明确愿意承担 preview 特性的潜在风险

2. **现有定义文件**（如有）：
   - Pigeon 定义文件路径（如 `pigeons/battery_api.dart`）
   - 是否已有平台通道实现

3. **工程文件**：
   - `pubspec.yaml`（Dart 包名）
   - `android/app/build.gradle` 或 `build.gradle.kts`（Android namespace）
   - `ios/` 或 `macos/` 目录结构（Xcode target 名，如 `Runner`）
   - `flutter --version` 输出（确认 ≥ 3.50）

4. **生成路径**：
   - Dart 输出：`lib/src/[api_name].g.dart`
   - Kotlin 输出：`android/app/src/main/kotlin/[namespace_path]/[ApiName].g.kt`
   - Swift 输出：`ios/Runner/[ApiName].g.swift`（或 `macos/Runner/`）

---

## 💬 提示词模板

```markdown
为下面的需求启用 Pigeon Native Interop。已确认试用预览特性，目标只在 Android/iOS/macOS，不需要 @TaskQueue。请按以下步骤输出配置、生成命令、注册代码与验证步骤，不要写完整宿主实现。

**需求**：
[简述功能，如「从后台 isolate 同步读取传感器快照，宿主在数据变化时回调 Dart」]

**现有定义文件**：
- 路径：[如 `pigeons/sensor_api.dart`；无则填「无，需新建」]
- 是否已有平台通道实现：[是/否]

**工程**：
- Dart 包名：`[pubspec_name]`
- Android namespace：`[android_namespace]`
- iOS/macOS target 名：[如 `Runner`（独立应用）或插件名]
- Flutter 版本：[执行 `flutter --version` 的结果，确认 ≥ 3.50]
- 是插件还是独立应用：[插件/应用]

**生成路径**（以下路径保持一致）：
- Dart 输出：`lib/src/[api_name].g.dart`
- Kotlin 输出：`android/app/src/main/kotlin/[namespace_path]/[ApiName].g.kt`
- Swift 输出：`ios/Runner/[ApiName].g.swift`（或 `macos/Runner/`）

---

**Step 1: 修改 `pubspec.yaml`，增加 Native Interop 依赖**

```yaml
dependencies:
  ffi: ^2.1.0  # iOS/macOS 的 FFI
  jni: ^0.11.0  # Android 的 JNI

dev_dependencies:
  pigeon: ^30.0.4
  ffigen: ^23.0.0  # Pigeon 会调用 FFIgen
  jnigen: ^1.1.0   # Pigeon 会调用 JNIgen
```

**Step 2: 修改定义文件的 `@ConfigurePigeon`，启用 Native Interop**

```dart
import 'package:pigeon/pigeon.dart';

@ConfigurePigeon(
  PigeonOptions(
    // ✅ appDirectory: 插件用 'example/'，独立应用用 './' 或留空
    appDirectory: '[./或example/]',
    
    dartOut: 'lib/src/[api_name].g.dart',
    dartOptions: DartOptions(),
    
    kotlinOut: 'android/app/src/main/kotlin/[namespace_path]/[ApiName].g.kt',
    kotlinOptions: KotlinOptions(
      package: '[android_namespace]',
      useJni: true,  // ✅ 启用 Native Interop (JNI)
    ),
    
    swiftOut: 'ios/Runner/[ApiName].g.swift',  // 或 macos/Runner/
    swiftOptions: SwiftOptions(
      useFfi: true,  // ✅ 启用 Native Interop (FFI)
      ffiModuleName: '[Runner或插件名]',
    ),
    
    dartPackageName: '[pubspec_name]',
  ),
)

// ⚠️ 注意：Native Interop 不支持 @async、@asyncCallback、@TaskQueue
// 移除定义文件中的这些注解

// 数据类、枚举、@HostApi、@FlutterApi 定义...
```

**关键配置**：
- `appDirectory`：插件用 `example/`，独立应用用 `./` 或留空
- `useJni: true`：启用 Android JNI
- `useFfi: true`：启用 iOS/macOS FFI
- `ffiModuleName`：独立应用用 `Runner`（Xcode target 名），插件用插件名
- **移除所有 `@async`、`@asyncCallback`、`@TaskQueue`**，否则生成会报错

**Step 3: 生成代码**

```bash
flutter pub get
dart run pigeon --input pigeons/[api_name].dart
```

Pigeon 会自动调用 `ffigen` 和 `jnigen` 生成底层绑定。生成后应出现：
- `lib/src/[api_name].g.dart`
- `android/app/src/main/kotlin/[namespace_path]/[ApiName].g.kt`
- `ios/Runner/[ApiName].g.swift`（或 `macos/Runner/`）

打开这三份文件，核对：
- Dart `[HostApi]` 有工厂方法 `.createWithNativeInteropApi()`
- Dart `[FlutterApi]` 有 `static void registerWith([FlutterApi] api)`
- Kotlin 有 `companion object { fun register(api, flutterEngine) }` 和 `fun getInstance(flutterEngine)`
- Swift 有 `[HostApiSetup].register(api:registrar:)` 和 `[FlutterApi].getInstance(registrar:)`

**Step 4: Android 注册（Kotlin）**

在 `MainActivity.kt`（或插件的 `FlutterPlugin.onAttachedToEngine`）中：

```kotlin
import io.flutter.embedding.engine.FlutterEngine

// ✅ Native Interop 注册
[HostApi].register([HostApiImpl](...), flutterEngine)

// ✅ Native Interop FlutterApi 获取实例
val flutterApi = [FlutterApi].getInstance(flutterEngine)

// ✅ 卸载（Activity.onDestroy 或 FlutterPlugin.onDetachedFromEngine）
[HostApi].unregister(flutterEngine)
```

**不再是**：
```kotlin
// ❌ 平台通道注册（不要用）
[HostApi].setUp(binaryMessenger, api)
val flutterApi = [FlutterApi](binaryMessenger)
```

**Step 5: iOS/macOS 注册（Swift）**

在 `AppDelegate.swift` 的 `didInitializeImplicitFlutterEngine`（或插件的 `FlutterPlugin.register`）中：

```swift
import Flutter

let registrar = engineBridge.applicationRegistrar  // 或 registrar（插件）

// ✅ Native Interop 注册
[HostApiSetup].register(api: [HostApiImpl](), registrar: registrar)

// ✅ Native Interop FlutterApi 获取实例
let flutterApi = [FlutterApi].getInstance(registrar: registrar)
```

**不再是**：
```swift
// ❌ 平台通道注册（不要用）
[HostApiSetup].setUp(binaryMessenger: messenger, api: api)
let flutterApi = [FlutterApi](binaryMessenger: messenger)
```

**Step 6: Dart 侧接入**

```dart
import 'package:[pubspec_name]/src/[api_name].g.dart';

// ✅ Native Interop FlutterApi 注册
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  [FlutterApi].registerWith([FlutterApiImpl]());
  runApp(const MyApp());
}

// ✅ Native Interop HostApi 创建
final api = [HostApi].createWithNativeInteropApi();

// ✅ 同步调用（不返回 Future）
final result = api.someMethod();  // 立刻返回

// ✅ 从后台 isolate 调用
await Isolate.run(() {
  final api = [HostApi].createWithNativeInteropApi();
  return api.someMethod();
});
```

**不再是**：
```dart
// ❌ 平台通道接入（不要用）
[FlutterApi].setUp([FlutterApiImpl]());
final api = [HostApi]();
final result = await api.someMethod();  // Future
```

**Step 7: 本地验证命令**

```bash
# 1. 重新生成
dart run pigeon --input pigeons/[api_name].dart

# 2. Dart 分析
dart analyze lib/src/[api_name].g.dart lib/[your_wrapper].dart

# 3. 编译宿主（Native Interop 必须编译原生侧）
flutter build apk --debug  # Android
flutter build ios --no-codesign --debug  # iOS

# 4. 真机验证（Native Interop 必须真机测试）
flutter run --profile
# 验证：
# - 调用 someMethod() 能同步返回（不是 Future）
# - 从后台 isolate 调用不报 MissingPluginException
# - 宿主回调 onSomethingChanged 能收到
# - 退出应用后原生侧无内存泄漏
```

**检查清单**：
- [ ] `dart run pigeon` 退出码为 0，三个生成文件都更新
- [ ] `useJni: true` 和 `useFfi: true` 已写进 `@ConfigurePigeon`
- [ ] 定义文件中没有 `@async`、`@asyncCallback`、`@TaskQueue`
- [ ] Android 注册用 `register(api, flutterEngine)`，获取 FlutterApi 用 `getInstance(flutterEngine)`
- [ ] iOS 注册用 `register(api:registrar:)`，获取 FlutterApi 用 `getInstance(registrar:)`
- [ ] Dart 注册用 `registerWith(api)`，创建 HostApi 用 `createWithNativeInteropApi()`
- [ ] `flutter build apk` 与 `flutter build ios` 通过
- [ ] 真机上验证同步调用、后台 isolate 调用、FlutterApi 回调、内存正确

**常见失败**：
- 生成期报错「@TaskQueue is not supported」：去掉定义文件中的 `@TaskQueue`
- Kotlin 编译错误「Unresolved reference: register」：检查 `useJni: true` 是否写对
- Swift 编译错误「Cannot find '[HostApiSetup]'」：检查 `useFfi: true` 和 `ffiModuleName` 是否写对
- 真机运行报 `PlatformException(code: unregistered-instance)`：宿主侧没有调用 `register` / `registerWith`
- 后台 isolate 调用崩溃：Flutter < 3.50 的已知限制，升级到 3.50+

---

**提交生成物**：
```bash
git add pigeons/ lib/src/ android/ ios/
git commit -m "启用 Pigeon Native Interop 预览"
```

Native Interop 的生成物与平台通道不兼容，不要混用版本。

**相关资源**：
- 完整工作流：[workflows/pigeon-native-interop.md](../../workflows/pigeon-native-interop.md)
- 判断适用性：[audit-pigeon-native-interop-fit.md](audit-pigeon-native-interop-fit.md)
- 官方指南（preview）：[https://github.com/flutter/packages/blob/main/packages/pigeon/native_interop_guide.md](https://github.com/flutter/packages/blob/main/packages/pigeon/native_interop_guide.md)
```

---

## ✅ 验证步骤

AI 输出配置与命令后：

1. **检查 `@ConfigurePigeon`**：
   - [ ] `useJni: true` 和 `useFfi: true` 已写进去
   - [ ] `appDirectory` 正确（插件 `example/`，应用 `./`）
   - [ ] `ffiModuleName` 正确（独立应用 `Runner`，插件用插件名）
   - [ ] 没有 `@async`、`@asyncCallback`、`@TaskQueue`

2. **检查注册代码**：
   - [ ] Android 用 `register(api, flutterEngine)` 和 `getInstance(flutterEngine)`
   - [ ] iOS 用 `register(api:registrar:)` 和 `getInstance(registrar:)`
   - [ ] Dart 用 `registerWith(api)` 和 `createWithNativeInteropApi()`

3. **检查验证命令**：
   - [ ] 包含 `flutter build apk` 和 `flutter build ios`（编译宿主）
   - [ ] 包含真机验证步骤（同步调用、后台 isolate、内存）

---

## 🛠️ 常见问题

### Q1: AI 生成的配置里还有 `@async`，怎么办？

**A**: Native Interop 不支持 `@async`。**解决**：
1. 去掉定义文件中的 `@async` 注解
2. 宿主侧要异步处理时，在原生侧启动后台任务，Dart 调用立刻返回或抛错
3. 通过 `@FlutterApi` 回调 Dart

---

### Q2: AI 写的注册代码还是 `setUp(binaryMessenger, api)`，怎么办？

**A**: Native Interop 的注册 API 不同。**纠正**：
- Android：`[HostApi].register(api, flutterEngine)` 和 `[FlutterApi].getInstance(flutterEngine)`
- iOS：`[HostApiSetup].register(api:registrar:)` 和 `[FlutterApi].getInstance(registrar:)`
- Dart：`[FlutterApi].registerWith(api)` 和 `[HostApi].createWithNativeInteropApi()`

---

### Q3: AI 建议的 `ffiModuleName` 不确定，怎么办？

**A**: 
- **独立应用**：用 Xcode target 名，通常是 `Runner`
- **插件**：用插件名，与 `pubspec.yaml` 的 `name` 一致（如 `my_plugin`）

在 Xcode 里打开 `ios/Runner.xcworkspace`，左侧工程树选中 Runner target，看 `Product Name`。

---

### Q4: 编译通过了，但真机跑报 `unregistered-instance`？

**A**: 宿主侧没有调用 `register` / `registerWith`。**检查**：
- Android：`MainActivity.configureFlutterEngine` 或 `FlutterPlugin.onAttachedToEngine` 里有 `register(api, flutterEngine)`
- iOS：`AppDelegate.didInitializeImplicitFlutterEngine` 或 `FlutterPlugin.register` 里有 `register(api:registrar:)`
- Dart：`main` 里有 `[FlutterApi].registerWith(api)`

---

## 🔗 相关

- 工作流：[workflows/pigeon-native-interop.md](../../workflows/pigeon-native-interop.md)
- 判断适用性：[audit-pigeon-native-interop-fit.md](audit-pigeon-native-interop-fit.md)
- 平台通道：[define-pigeon-api.md](define-pigeon-api.md)、[implement-and-fix-pigeon.md](implement-and-fix-pigeon.md)
- 官方指南：[https://github.com/flutter/packages/blob/main/packages/pigeon/native_interop_guide.md](https://github.com/flutter/packages/blob/main/packages/pigeon/native_interop_guide.md)

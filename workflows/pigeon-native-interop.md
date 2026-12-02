# Pigeon Native Interop 预览工作流（直接 FFI / JNI）

**用 Pigeon 生成直接原生调用绑定：同步调用、后台 isolate、高频数据流，但只限 Android/iOS/macOS 且仍为预览特性**

> 作者：Loong (SSLoong) | 日期：2026-12-02

本文对齐 pub.dev 上的 **pigeon 30.0.4** 和 2026-11-12 Flutter 官方博客 [*Announcing stable direct native interoperability*](https://flutter.dev/blog/stable-native-interop)、[Flutter 3.50 发布说明](https://flutter.dev/blog/whats-new-in-flutter-3-50)与 [native_interop_guide.md](https://github.com/flutter/packages/blob/main/packages/pigeon/native_interop_guide.md)。**Pigeon Native Interop 仍是 preview，官方明确「isn't stable for production use」，在收集插件迁移反馈之前不作为默认推荐。**

---

## ⚠️ 重要声明

**Pigeon Native Interop 当前是预览特性，不适合生产默认路径。** 官方在 2026-11-12 博客与文档中强调：

- FFIgen（Objective-C）与 JNIgen（Java/Kotlin）在 Flutter 3.50 已 **stable**，可用于自底向上绑定已有原生 API（见 [FFIgen / JNIgen 工作流](ffigen-jnigen-native-interop.md)）
- **Pigeon Native Interop 仍是 preview**，不作为默认推荐，官方希望先收集插件迁移反馈
- 目前只支持 Android、iOS、macOS；Windows / Linux 仍用平台通道
- 多 Engine 路由在 Flutter 3.50 之前有已知限制（flutter/flutter#195877）
- `@TaskQueue` 不支持 Native Interop；生成时标注会导致代码生成失败

**怎么选：**
- **需要跨全平台（含 Windows/Linux）、稳定生产路径、或要用 @TaskQueue** → 用 [Pigeon 平台通道](pigeon-platform-channels.md)（本仓库已有工作流）
- **要自底向上绑定已有 C/Objective-C/Java/Kotlin API，或高频直接操作原生指针** → 用 [FFIgen / JNIgen](ffigen-jnigen-native-interop.md)（本仓库已有工作流）
- **自顶向下契约 + 需要同步调用、高频数据流、或后台 isolate 直调宿主，且目标只在 Android/iOS/macOS，且愿意试用预览路径** → 本文（Pigeon Native Interop 预览）

**本文适合：** 插件作者试验迁移，或需要后台 isolate 同步读取传感器/音频帧的场景。不要在未充分验证前把 Native Interop 作为应用的唯一通信路径。

---

## 📋 背景

Pigeon 平台通道用 `StandardMessageCodec` 序列化数据，每次调用都要跨平台通道的消息队列，全异步。这在大多数场景（配置查询、用户操作回调）已足够。

Pigeon Native Interop 在同一份 Pigeon 定义上，打开 `useFfi` / `useJni` 后：
- Dart 侧得到类型安全契约，调用是直接 FFI（iOS/macOS）或 JNI（Android），不再走平台通道的序列化往返
- 可同步调用（返回非 `Future`）、可从后台 isolate 调用
- 数据转换和原生对象生命周期由 Pigeon 处理；你不需要写 FFIgen/JNIgen 的原始配置和内存管理

**与已有方案的差异：**

| 方案 | 定义方式 | 平台覆盖 | 调用模型 | 内存管理 | 状态 |
|------|----------|----------|----------|----------|------|
| **Pigeon 平台通道** | 自顶向下契约 | 全平台（含 Windows/Linux） | 全异步，序列化 | 自动 | ✅ 生产稳定 |
| **FFIgen / JNIgen** | 自底向上镜像已有 API | 单平台（iOS 或 Android） | 可同步，直接内存 | 手动（指针/JNI 引用） | ✅ 已稳定 |
| **Pigeon Native Interop（本文）** | 自顶向下契约 | Android / iOS / macOS | 可同步，直接 FFI/JNI | 自动（Pigeon 包装） | ⚠️ **Preview** |

**典型适用场景：**
- 从后台 isolate 同步读取传感器快照（不需要在 UI isolate 等待异步回调）
- 音频或相机帧的高频结构化控制（帧率 > 10 次/秒，数据是结构化参数而非裸指针）
- 插件迁移试验，对比 Native Interop 与平台通道的性能差异

**不适用场景：**
- 需要全平台覆盖（Windows/Linux 不支持）
- 要用 `@TaskQueue` 控制线程（Native Interop 不支持）
- 要直接操作 C/C++ 裸指针或已有原生 API（应直接用 FFIgen/JNIgen，本文是契约层，不是底层绑定）
- 生产应用的唯一通信路径（preview 特性，官方尚未推荐作为默认）

---

## 🎯 目标

- ✅ 判断该保持平台通道、试用 Native Interop，还是改走原始 FFIgen/JNIgen
- ✅ 在 `@ConfigurePigeon` 中设置 `appDirectory`、`useFfi` / `useJni` 与生成路径
- ✅ 生成 Dart 与宿主代码，并在 Android、iOS、macOS 完成注册
- ✅ Dart 侧用 `.createWithNativeInteropApi()` 而非平台通道的 `setUp`
- ✅ 理解线程模型：调用跑在调用方 isolate 的 OS 线程上，耗时同步调用不得堵 UI isolate
- ✅ 处理与平台通道并存或迁移的注意点（同一文件生成两种、Windows/Linux 回退）
- ✅ 测试验证（不需要启模拟器也能跑的部分）与安全/预览风险评估

---

## 🔧 适用场景

| 场景 | 适合度 | 说明 |
|------|--------|------|
| 从后台 isolate 同步调用宿主 API | ⭐⭐⭐⭐⭐ | 平台通道需要 `BackgroundIsolateBinaryMessenger` |
| 高频数据流（音频帧、传感器） | ⭐⭐⭐⭐ | 结构化参数可用本文；裸指针应直接用 FFIgen/JNIgen |
| 同步返回宿主查询结果 | ⭐⭐⭐⭐ | Dart 调用不返回 `Future`，立刻拿到结果 |
| 插件迁移试验 | ⭐⭐⭐⭐ | 对比 Native Interop 与平台通道的性能 |
| 新应用的唯一通信路径 | ⭐⭐ | Preview 特性，建议与平台通道并存 |
| 需要全平台（Windows/Linux） | ❌ | Windows/Linux 不支持，应保持平台通道 |
| 需要 @TaskQueue | ❌ | Native Interop 不支持，生成会报错 |
| 多 Engine 且 Flutter < 3.50 | ⭐ | 有已知路由限制，升级到 3.50+ 再试 |

**怎么选（详见 [audit-pigeon-native-interop-fit.md](../prompts/platform/audit-pigeon-native-interop-fit.md)）：**

```
现有 Pigeon 平台通道 / 要新建跨平台 API
└─ 是否需要 Windows / Linux？
   ├─ 是 → ✅ 保持平台通道（Native Interop 不支持）
   └─ 否 → 是否需要 @TaskQueue？
      ├─ 是 → ✅ 保持平台通道（Native Interop 不支持）
      └─ 否 → 是否需要同步调用、高频数据流、或后台 isolate 直调？
         ├─ 否 → ✅ 保持平台通道（已稳定，无需冒预览风险）
         └─ 是 → 是否生产？
            ├─ 是 → ⚠️ 与平台通道并存，Native Interop 仅做性能对比
            └─ 否 → ✅ 可试 Native Interop 预览
```

---

## 🚀 完整流程

下面用「从后台 isolate 同步读取传感器快照」贯穿：Dart 向宿主同步查询传感器数值（`SensorHostApi`），宿主在数据变化时回调 Dart（`SensorFlutterApi`）。包名 `com.example.my_app` / `my_app` 换成你的。

### Step 0: 判断是否试用 Native Interop

**人工操作**：在 Cursor 里打开 `pubspec.yaml`、现有 Pigeon 定义（如有），以及 Android 的 `build.gradle`、iOS 的 `Podfile`。确认 Flutter ≥ 3.50（`flutter --version`）。

**AI 提示词**（可复制）：见 [prompts/platform/audit-pigeon-native-interop-fit.md](../prompts/platform/audit-pigeon-native-interop-fit.md)。

**检查点**：
- [ ] 目标平台只在 Android / iOS / macOS（不含 Windows / Linux）
- [ ] 不需要 `@TaskQueue`
- [ ] 有明确的同步调用、高频数据流、或后台 isolate 直调需求
- [ ] 愿意承担 preview 特性的潜在风险（如 API 变更、边缘情况 bug）

如果不满足，保持平台通道或改用 FFIgen/JNIgen。

---

### Step 1: 准备依赖与生成配置

Native Interop 需要额外依赖。`pubspec.yaml` 增加：

```yaml
dependencies:
  ffi: ^2.1.0  # iOS/macOS 的 FFI
  jni: ^0.11.0  # Android 的 JNI

dev_dependencies:
  flutter_test:
    sdk: flutter
  pigeon: ^30.0.4
  ffigen: ^23.0.0  # Pigeon 会调用 FFIgen 生成 iOS/macOS 绑定
  jnigen: ^1.1.0   # Pigeon 会调用 JNIgen 生成 Android 绑定
```

**说明**：Pigeon 生成流程会自动调用 `ffigen` 和 `jnigen`，你不需要手写它们的配置脚本。

**定义文件示例**（`pigeons/sensor_api.dart`）：

```dart
import 'package:pigeon/pigeon.dart';

@ConfigurePigeon(
  PigeonOptions(
    // appDirectory: 插件用 'example/'，独立应用用 './' 或留空
    appDirectory: './',
    
    dartOut: 'lib/src/sensor_api.g.dart',
    dartOptions: DartOptions(),
    
    kotlinOut: 'android/app/src/main/kotlin/com/example/my_app/SensorApi.g.kt',
    kotlinOptions: KotlinOptions(
      package: 'com.example.my_app',
      useJni: true,  // ✅ 启用 Native Interop (JNI)
    ),
    
    swiftOut: 'ios/Runner/SensorApi.g.swift',
    swiftOptions: SwiftOptions(
      useFfi: true,  // ✅ 启用 Native Interop (FFI)
      ffiModuleName: 'Runner',  // 独立应用用 'Runner'，插件用插件名
    ),
    
    dartPackageName: 'my_app',
  ),
)

class SensorSnapshot {
  SensorSnapshot({
    required this.x,
    required this.y,
    required this.z,
    required this.timestampMs,
  });

  double x;
  double y;
  double z;
  int timestampMs;  // Unix 毫秒时间戳
}

@HostApi()
abstract class SensorHostApi {
  /// 同步返回，调用方 isolate 的线程直接执行。
  /// 如果宿主实现耗时，不要在 UI isolate 调用。
  SensorSnapshot readSnapshot();

  /// 启动监听。Native Interop 不支持 @async 生成 Kotlin suspend / Swift async throws。
  /// 耗时初始化应在宿主侧后台完成，Dart 调用立刻返回或抛错。
  void startListening();
}

@FlutterApi()
abstract class SensorFlutterApi {
  void onSensorChanged(SensorSnapshot snapshot);
}
```

**关键约束：**

- **不能标 `@async` 或 `@asyncCallback`**：Native Interop 下所有 HostApi 方法都是同步的。宿主要异步处理时，在原生侧启动后台任务，Dart 调用立刻返回。
- **不能标 `@TaskQueue`**：生成期会报错。Native Interop 调用跑在调用方 isolate 的 OS 线程上。
- **`appDirectory`**：插件用 `example/`，独立应用用 `./` 或留空。Pigeon 要找到 `ios/`、`android/` 目录的相对位置。
- **`ffiModuleName`**：独立应用用 `Runner`（Xcode target 名），插件用插件名（如 `my_plugin`）。

---

### Step 2: 生成代码

**人工操作**：

```bash
flutter pub get
dart run pigeon --input pigeons/sensor_api.dart
```

Pigeon 会：
1. 生成 `lib/src/sensor_api.g.dart`（Dart 绑定）
2. 生成 `android/app/src/main/kotlin/.../SensorApi.g.kt`（Kotlin JNI 包装）
3. 生成 `ios/Runner/SensorApi.g.swift`（Swift FFI 包装）
4. **自动调用 `ffigen` 和 `jnigen`** 生成底层 FFI/JNI 绑定（输出到临时目录，你不需要管）

生成物签名与平台通道的不同：

| 位置 | Native Interop 签名 | 平台通道签名（对比） |
|------|---------------------|---------------------|
| Dart `SensorHostApi` | 构造参数：无（工厂方法 `.createWithNativeInteropApi()`）；方法返回 `SensorSnapshot`（同步） | 构造参数：`binaryMessenger`、`messageChannelSuffix`；方法返回 `Future<SensorSnapshot>` |
| Dart `SensorFlutterApi` | `static void registerWith(SensorFlutterApi api)` | `static void setUp(SensorFlutterApi? api, {BinaryMessenger? binaryMessenger, ...})` |
| Kotlin | `interface SensorHostApi`：`fun readSnapshot(): SensorSnapshot`（同步）；`companion object` 里 `register(api, flutterEngine)` | `interface SensorHostApi`：`suspend fun readSnapshot(): SensorSnapshot`；`setUp(binaryMessenger, api)` |
| Swift | `protocol SensorHostApi`：`func readSnapshot() throws -> SensorSnapshot`（同步）；注册类 `SensorHostApiSetup.register(api:registrar:)` | `protocol SensorHostApi`：`func readSnapshot() async throws -> SensorSnapshot`；`BatteryHostApiSetup.setUp(...)` |

**提交生成物：** `pigeons/sensor_api.dart` 和三份生成文件都进 Git。Native Interop 的生成物签名与平台通道不兼容，不要混用。

---

### Step 3: Android 实现 HostApi 并注册

**实现示例**（`android/app/src/main/kotlin/com/example/my_app/MainActivity.kt`）：

```kotlin
package com.example.my_app

import android.hardware.Sensor
import android.hardware.SensorEvent
import android.hardware.SensorEventListener
import android.hardware.SensorManager
import android.os.Handler
import android.os.Looper
import io.flutter.embedding.android.FlutterActivity
import io.flutter.embedding.engine.FlutterEngine

class SensorHostApiImpl(
    private val sensorManager: SensorManager,
) : SensorHostApi {
    private var latestSnapshot: SensorSnapshot? = null

    override fun readSnapshot(): SensorSnapshot {
        // 同步返回缓存的快照。Native Interop 调用跑在调用方线程上。
        // 如果这个方法从 UI isolate 调用，应立刻返回，不要等 I/O。
        return latestSnapshot ?: throw FlutterError(
            "unavailable",
            "No sensor data available",
            null
        )
    }

    override fun startListening() {
        val sensor = sensorManager.getDefaultSensor(Sensor.TYPE_ACCELEROMETER)
            ?: throw FlutterError("unsupported", "Accelerometer not available", null)

        sensorManager.registerListener(
            object : SensorEventListener {
                override fun onSensorChanged(event: SensorEvent) {
                    latestSnapshot = SensorSnapshot(
                        x = event.values[0].toDouble(),
                        y = event.values[1].toDouble(),
                        z = event.values[2].toDouble(),
                        timestampMs = System.currentTimeMillis(),
                    )
                }
                override fun onAccuracyChanged(sensor: Sensor?, accuracy: Int) {}
            },
            sensor,
            SensorManager.SENSOR_DELAY_NORMAL
        )
    }
}

private var sensorFlutterApi: SensorFlutterApi? = null

class MainActivity : FlutterActivity() {
    override fun configureFlutterEngine(flutterEngine: FlutterEngine) {
        super.configureFlutterEngine(flutterEngine)
        
        val sensorManager = getSystemService(SENSOR_SERVICE) as SensorManager
        
        // ✅ Native Interop 注册：register(api, flutterEngine)
        // 不再是 setUp(binaryMessenger, api)
        SensorHostApi.register(SensorHostApiImpl(sensorManager), flutterEngine)
        
        // ✅ FlutterApi 注册：getInstance(flutterEngine)
        // 不再是 SensorFlutterApi(binaryMessenger)
        sensorFlutterApi = SensorFlutterApi.getInstance(flutterEngine)
    }

    override fun onDestroy() {
        // ✅ 卸载：unregister(flutterEngine)
        SensorHostApi.unregister(flutterEngine)
        super.onDestroy()
    }
}

// 从后台线程回调 Dart 时，先回到主线程
fun notifySensorChanged(snapshot: SensorSnapshot) {
    Handler(Looper.getMainLooper()).post {
        sensorFlutterApi?.onSensorChanged(snapshot)
    }
}
```

**要点：**

- Native Interop 注册是 `SensorHostApi.register(api, flutterEngine)`，不是 `setUp(binaryMessenger, api)`。
- FlutterApi 拿实例是 `SensorFlutterApi.getInstance(flutterEngine)`，不是 `new SensorFlutterApi(messenger)`。
- 卸载是 `SensorHostApi.unregister(flutterEngine)`，不是 `setUp(messenger, null)`。
- 同步方法 `readSnapshot()` 跑在调用方线程上。从后台回调 Dart 时，先回到主线程。

**插件形态**（`FlutterPlugin`）：

```kotlin
class MyPlugin : FlutterPlugin {
    override fun onAttachedToEngine(binding: FlutterPluginBinding) {
        SensorHostApi.register(
            SensorHostApiImpl(...),
            binding.flutterEngine,
        )
    }

    override fun onDetachedFromEngine(binding: FlutterPluginBinding) {
        SensorHostApi.unregister(binding.flutterEngine)
    }
}
```

---

### Step 4: iOS 实现 HostApi 并注册

**实现示例**（`ios/Runner/AppDelegate.swift`）：

```swift
import Flutter
import UIKit
import CoreMotion

final class SensorHostApiImpl: SensorHostApi {
    private let motionManager = CMMotionManager()
    private var latestSnapshot: SensorSnapshot?

    func readSnapshot() throws -> SensorSnapshot {
        // 同步返回缓存快照。Native Interop 调用跑在调用方线程上。
        guard let snapshot = latestSnapshot else {
            throw PigeonError(
                code: "unavailable",
                message: "No sensor data available",
                details: nil
            )
        }
        return snapshot
    }

    func startListening() throws {
        guard motionManager.isAccelerometerAvailable else {
            throw PigeonError(
                code: "unsupported",
                message: "Accelerometer not available",
                details: nil
            )
        }

        motionManager.accelerometerUpdateInterval = 0.1
        motionManager.startAccelerometerUpdates(to: .main) { [weak self] data, error in
            guard let data = data else { return }
            self?.latestSnapshot = SensorSnapshot(
                x: data.acceleration.x,
                y: data.acceleration.y,
                z: data.acceleration.z,
                timestampMs: Int64(Date().timeIntervalSince1970 * 1000)
            )
        }
    }
}

@main
@objc class AppDelegate: FlutterAppDelegate, FlutterImplicitEngineDelegate {
    private let sensorApi = SensorHostApiImpl()
    private var sensorFlutterApi: SensorFlutterApi?

    override func application(
        _ application: UIApplication,
        didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?
    ) -> Bool {
        return super.application(application, didFinishLaunchingWithOptions: launchOptions)
    }

    func didInitializeImplicitFlutterEngine(_ engineBridge: FlutterImplicitEngineBridge) {
        GeneratedPluginRegistrant.register(with: engineBridge.pluginRegistry)
        
        let registrar = engineBridge.applicationRegistrar
        
        // ✅ Native Interop 注册：register(api:registrar:)
        // 不再是 setUp(binaryMessenger:api:)
        SensorHostApiSetup.register(api: sensorApi, registrar: registrar)
        
        // ✅ FlutterApi 获取实例：getInstance(registrar:)
        // 不再是 SensorFlutterApi(binaryMessenger:)
        sensorFlutterApi = SensorFlutterApi.getInstance(registrar: registrar)
    }

    func notifySensorChanged(snapshot: SensorSnapshot) async throws {
        guard let sensorFlutterApi else { return }
        // Native Interop 生成的 FlutterApi 是 @MainActor
        try await sensorFlutterApi.onSensorChanged(snapshot: snapshot)
    }
}
```

**要点：**

- Native Interop 注册是 `SensorHostApiSetup.register(api:registrar:)`，不是 `setUp(binaryMessenger:api:)`。
- FlutterApi 拿实例是 `SensorFlutterApi.getInstance(registrar:)`，不是 `SensorFlutterApi(binaryMessenger:)`。
- 同步方法 `readSnapshot()` 是 `throws -> SensorSnapshot`，不是 `async throws`。
- 生成的 Swift FlutterApi 带 `@MainActor`，从后台回调要先回主线程。

**插件形态**：

```swift
public class MyPlugin: NSObject, FlutterPlugin {
    public static func register(with registrar: FlutterPluginRegistrar) {
        SensorHostApiSetup.register(
            api: SensorHostApiImpl(),
            registrar: registrar
        )
    }
}
```

---

### Step 5: Dart 侧调用与 FlutterApi 实现

**调用示例**（`lib/sensor_client.dart`）：

```dart
import 'package:my_app/src/sensor_api.g.dart';

class SensorClient {
  SensorClient(this._api);

  final SensorHostApi _api;

  /// 同步调用，不返回 Future。调用跑在当前 isolate 的 OS 线程上。
  /// 如果在 UI isolate 调用且宿主实现耗时，会堵 UI。
  SensorSnapshot readSnapshot() => _api.readSnapshot();

  void startListening() => _api.startListening();
}

class SensorEvents implements SensorFlutterApi {
  SensorEvents(this.onChanged);

  final void Function(SensorSnapshot snapshot) onChanged;

  @override
  void onSensorChanged(SensorSnapshot snapshot) {
    onChanged(snapshot);
  }
}
```

**注册 FlutterApi 与创建 HostApi**（`lib/main.dart`）：

```dart
import 'package:flutter/material.dart';
import 'package:my_app/sensor_client.dart';
import 'package:my_app/src/sensor_api.g.dart';

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  
  // ✅ Native Interop FlutterApi 注册：registerWith
  // 不再是 setUp
  SensorFlutterApi.registerWith(
    SensorEvents((snapshot) {
      debugPrint('sensor x=${snapshot.x} y=${snapshot.y} z=${snapshot.z}');
    }),
  );
  
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: SensorPage());
  }
}

class SensorPage extends StatefulWidget {
  const SensorPage({super.key});

  @override
  State<SensorPage> createState() => _SensorPageState();
}

class _SensorPageState extends State<SensorPage> {
  // ✅ Native Interop HostApi 创建：createWithNativeInteropApi()
  // 不再是 SensorHostApi(binaryMessenger: ...)
  final SensorClient _client = SensorClient(
    SensorHostApi.createWithNativeInteropApi(),
  );
  
  String _label = 'unknown';

  void _reload() {
    try {
      // ❌ 错误示范：在 UI isolate 同步调用（如果宿主实现耗时会堵 UI）
      // final snapshot = _client.readSnapshot();
      
      // ✅ 正确做法：在后台 isolate 同步调用
      Isolate.run(() {
        final api = SensorHostApi.createWithNativeInteropApi();
        return api.readSnapshot();
      }).then((snapshot) {
        setState(() => _label = 'x=${snapshot.x.toStringAsFixed(2)}');
      });
    } on PlatformException catch (error) {
      setState(() => _label = error.code);
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Center(child: Text(_label)),
      floatingActionButton: FloatingActionButton(
        onPressed: _reload,
        child: const Icon(Icons.sensors),
      ),
    );
  }
}
```

**关键约束：**

- **FlutterApi 注册是 `SensorFlutterApi.registerWith(api)`**，不是 `SensorFlutterApi.setUp(api)`。
- **HostApi 创建是 `SensorHostApi.createWithNativeInteropApi()`**，不是 `SensorHostApi(binaryMessenger: ...)`。
- **同步调用不返回 `Future`**。如果宿主实现耗时，不要在 UI isolate 调用，应移到后台 isolate。
- **后台 isolate 调用时，每个 isolate 创建自己的 HostApi 实例**：`Isolate.run(() { final api = SensorHostApi.createWithNativeInteropApi(); ... })`。

---

### Step 6: 与平台通道并存或迁移

同一份 Pigeon 文件可以同时生成平台通道和 Native Interop。Windows / Linux 仍用平台通道，Android / iOS / macOS 用 Native Interop。

**配置示例**（同时生成两种）：

```dart
@ConfigurePigeon(
  PigeonOptions(
    appDirectory: './',
    
    // ✅ 保留平台通道的输出（Windows/Linux）
    cppOptions: CppOptions(namespace: 'my_app'),
    cppHeaderOut: 'windows/runner/sensor_api.g.h',
    cppSourceOut: 'windows/runner/sensor_api.g.cc',
    
    dartOut: 'lib/src/sensor_api.g.dart',
    
    // ✅ Android/iOS/macOS 的 Native Interop 输出
    kotlinOut: 'android/app/src/main/kotlin/com/example/my_app/SensorApi.g.kt',
    kotlinOptions: KotlinOptions(package: 'com.example.my_app', useJni: true),
    
    swiftOut: 'ios/Runner/SensorApi.g.swift',
    swiftOptions: SwiftOptions(useFfi: true, ffiModuleName: 'Runner'),
    
    dartPackageName: 'my_app',
  ),
)
```

**Dart 侧按平台选择**：

```dart
SensorHostApi _createApi() {
  if (Platform.isWindows || Platform.isLinux) {
    // 平台通道
    return SensorHostApi();
  } else {
    // Native Interop (Android / iOS / macOS)
    return SensorHostApi.createWithNativeInteropApi();
  }
}
```

**迁移注意点：**

1. **API 签名不兼容**：Native Interop 的注册 / 创建 / 调用签名与平台通道不同，不能平滑替换。先在分支上生成 Native Interop 代码，对比差异。
2. **去掉 `@async` 和 `@TaskQueue`**：Native Interop 不支持，生成会报错。需要异步处理时，宿主侧后台完成，Dart 调用立刻返回或抛错。
3. **多 Engine 路由**：Flutter 3.50 之前有已知限制。升级到 3.50+ 再迁移。
4. **测试覆盖**：迁移后必须在真机上验证调用、返回值、内存、线程正确。

---

### Step 7: 测试验证（本地可做的部分）

**人工操作**：

```bash
# 1. 重新生成
dart run pigeon --input pigeons/sensor_api.dart

# 2. Dart 分析
dart analyze lib/src/sensor_api.g.dart lib/sensor_client.dart lib/main.dart

# 3. 编译宿主（Native Interop 需要编译原生侧才能验证签名）
flutter build apk --debug  # Android
flutter build ios --no-codesign --debug  # iOS

# 4. 真机或模拟器验证（Native Interop 必须真机测试，不能只跑 flutter test）
flutter run --profile
# 验证：
# - 调用 readSnapshot() 能同步返回
# - 从后台 isolate 调用不报 MissingPluginException
# - 宿主回调 onSensorChanged 能收到
# - 退出应用后原生侧无内存泄漏
```

**检查清单：**

- [ ] `dart run pigeon` 退出码为 0，三个生成文件都更新
- [ ] 生成文件中 HostApi 的注册是 `register` / `registerWith`，创建是 `createWithNativeInteropApi()`
- [ ] `flutter build apk` 与 `flutter build ios` 通过
- [ ] 真机上从 UI isolate 同步调用 `readSnapshot()`，能立刻返回（不是 `Future`）
- [ ] 从后台 isolate 调用不报 `MissingPluginException` 或 `channel-error`
- [ ] 宿主触发 `onSensorChanged`，Dart 回调收到
- [ ] 退出应用后，Android 侧 JNI 引用已释放，iOS 侧无循环引用（用 Instruments / LeakCanary 检查）

**常见失败：**

- **生成期报错「@TaskQueue is not supported」**：去掉定义文件中的 `@TaskQueue`。
- **Kotlin 编译错误「Unresolved reference: register」**：检查 `kotlinOptions: KotlinOptions(useJni: true)` 是否写对。
- **Swift 编译错误「Cannot find 'SensorHostApiSetup' in scope」**：检查 `swiftOptions: SwiftOptions(useFfi: true, ffiModuleName: 'Runner')` 是否写对，且 `ios/Runner/SensorApi.g.swift` 已加进 Runner target。
- **真机运行报 `PlatformException(code: unregistered-instance)`**：宿主侧没有调用 `register` / `registerWith`，或多 Engine 时注册到了错误的 Engine。
- **后台 isolate 调用崩溃**：Flutter < 3.50 的已知限制，升级到 3.50+。

---

### Step 8: 安全与预览风险评估

**必须明确告知用户：**

1. **Pigeon Native Interop 是 preview 特性**，官方尚未推荐作为默认。API 签名、注册方式、多 Engine 路由在未来版本可能变化。
2. **只支持 Android / iOS / macOS**。Windows / Linux 仍用平台通道。如果需要全平台一致，保持平台通道。
3. **不支持 `@TaskQueue`**。Native Interop 调用跑在调用方 isolate 的 OS 线程上，要自己管线程切换。
4. **多 Engine 路由在 Flutter 3.50 之前有已知限制**。升级到 3.50+ 再试。
5. **边缘情况 bug 可能存在**。官方仍在收集插件迁移反馈，不要在未充分验证前把 Native Interop 作为应用的唯一通信路径。

**建议：**

- **插件作者**：在分支上试验迁移，对比性能，收集反馈后再决定是否切换。
- **应用开发者**：与平台通道并存，Native Interop 只用在高频数据流或后台 isolate 直调的场景，保留平台通道作为回退路径。
- **生产应用**：等官方宣布 Native Interop stable 后再全面迁移。

---

## ✅ 验证清单

完成后确认：

- [ ] 定义文件在 `lib/` 外，`pigeon`、`ffigen`、`jnigen` 只出现在 `dev_dependencies`
- [ ] `@ConfigurePigeon` 中设置了 `appDirectory`、`useFfi: true`、`useJni: true` 与 `ffiModuleName`
- [ ] 定义文件中没有 `@async`、`@asyncCallback`、`@TaskQueue`
- [ ] Android 在 `configureFlutterEngine` 里调用 `SensorHostApi.register(api, flutterEngine)`
- [ ] iOS 在 `didInitializeImplicitFlutterEngine` 里调用 `SensorHostApiSetup.register(api:registrar:)`
- [ ] Dart 在 `main` 里调用 `SensorFlutterApi.registerWith(api)`
- [ ] Dart 创建 HostApi 用 `SensorHostApi.createWithNativeInteropApi()`
- [ ] 生成的 `.g.dart`、`.g.kt`、`.g.swift` 与定义文件一起提交
- [ ] `flutter build apk` 与 `flutter build ios` 通过
- [ ] 真机上验证同步调用、后台 isolate 调用、FlutterApi 回调、内存正确

---

## 🤔 FAQ

### Q1: Native Interop 和平台通道有什么区别？

**A**: 核心差异是通信模型。

| 维度 | 平台通道 | Native Interop |
|------|----------|---------------|
| 通信方式 | 序列化消息，跨平台通道 | 直接 FFI / JNI 调用 |
| 返回值 | Dart 侧全是 `Future`（全异步） | Dart 侧可同步返回（非 `Future`） |
| 后台 isolate | 需要 `BackgroundIsolateBinaryMessenger` | 直接调用，无需特殊处理 |
| 注册 API | `setUp(binaryMessenger, api)` | `register(api, flutterEngine)` |
| 平台支持 | 全平台（含 Windows/Linux） | 只 Android / iOS / macOS |
| `@TaskQueue` | ✅ 支持 | ❌ 不支持 |
| 状态 | ✅ 生产稳定 | ⚠️ **Preview** |

**怎么选**：需要全平台、`@TaskQueue`、或稳定生产路径 → 平台通道；需要同步调用、高频数据流、或后台 isolate 直调 → 试 Native Interop 预览。

---

### Q2: 为什么不能标 `@async`？

**A**: Native Interop 下所有调用都是直接 FFI / JNI，没有平台通道的消息队列。Dart 调用立刻执行宿主方法并同步返回。

如果宿主需要异步处理（如等待网络、传感器回调），应在原生侧启动后台任务，Dart 调用立刻返回（表示「已启动」），然后通过 `@FlutterApi` 回调 Dart。

**示例**：

```dart
// ❌ 错误：Native Interop 不支持 @async
@HostApi()
abstract class MyApi {
  @async
  String fetchData();  // 生成会报错
}

// ✅ 正确：Dart 调用立刻返回，宿主异步处理后通过 FlutterApi 回调
@HostApi()
abstract class MyApi {
  void startFetching();  // 立刻返回
}

@FlutterApi()
abstract class MyFlutterApi {
  void onDataFetched(String data);  // 宿主异步完成后回调
}
```

---

### Q3: `@TaskQueue` 不支持，怎么控制线程？

**A**: Native Interop 调用跑在调用方 isolate 的 OS 线程上。要切线程，在宿主侧手动切。

**Android 示例**（后台线程）：

```kotlin
override fun readSnapshot(): SensorSnapshot {
    // 这个方法跑在调用方 isolate 的线程上。
    // 如果从 UI isolate 调用，就是 UI 线程。
    // 如果从后台 isolate 调用，就是后台线程。
    
    // 耗时操作不要在这里同步跑，应提前在后台完成，这里只返回缓存。
    return cachedSnapshot ?: throw FlutterError("unavailable", "No data", null)
}

fun startBackgroundWork() {
    Thread {
        // 后台线程执行耗时操作
        val result = expensiveComputation()
        
        // 回调 Dart 时，回到主线程
        Handler(Looper.getMainLooper()).post {
            flutterApi?.onResult(result)
        }
    }.start()
}
```

**iOS 示例**（后台队列）：

```swift
func readSnapshot() throws -> SensorSnapshot {
    // 这个方法跑在调用方 isolate 的线程上。
    // 耗时操作应提前在后台队列完成，这里只返回缓存。
    guard let snapshot = cachedSnapshot else {
        throw PigeonError(code: "unavailable", message: "No data", details: nil)
    }
    return snapshot
}

func startBackgroundWork() {
    DispatchQueue.global().async { [weak self] in
        let result = expensiveComputation()
        
        // 回调 Dart 时，回到主线程
        Task { @MainActor in
            try await self?.flutterApi?.onResult(result)
        }
    }
}
```

---

### Q4: 从后台 isolate 调用报 `unregistered-instance` 或崩溃？

**A**: 两个原因：

1. **Flutter < 3.50 的已知限制**：后台 isolate 没有 `PlatformDispatcher.engineId`，Native Interop 路由可能失败。**解决**：升级到 Flutter 3.50+。
2. **后台 isolate 没有创建自己的 HostApi 实例**：Native Interop 的 HostApi 实例是每 isolate 独立的。**解决**：在后台 isolate 里创建：

```dart
await Isolate.run(() {
  // ✅ 在后台 isolate 创建自己的实例
  final api = SensorHostApi.createWithNativeInteropApi();
  return api.readSnapshot();
});
```

---

### Q5: 多 Engine（add-to-app）时串到了另一个 Engine？

**A**: Flutter 3.50 之前，Native Interop 的多 Engine 路由有已知问题（flutter/flutter#195877）。**解决**：

1. **升级到 Flutter 3.50+**（强烈推荐）。
2. 或者在多 Engine 场景下暂时保持平台通道。

Flutter 3.50+ 之后，Native Interop 按注册时的 `FlutterEngine` 绑定，每个 Engine 独立。

---

### Q6: 迁移到 Native Interop 后原有测试全挂了？

**A**: Native Interop 的 API 签名与平台通道不兼容。测试需要改：

**平台通道的测试**（假用 fake）：

```dart
class FakeSensorHostApi extends SensorHostApi {
  @override
  Future<SensorSnapshot> readSnapshot() async => SensorSnapshot(...);
}

test('test', () async {
  final api = FakeSensorHostApi();
  final snapshot = await api.readSnapshot();  // Future
});
```

**Native Interop 的测试**（fake 要覆盖同步方法）：

```dart
// ❌ 错误：Native Interop 的 HostApi 不能直接 extends（它是用工厂方法创建的）
// 应该 mock 或用真实 Native Interop API（需要真机）

// ✅ 正确：用 mocktail mock
class MockSensorHostApi extends Mock implements SensorHostApi {}

test('test', () {
  final api = MockSensorHostApi();
  when(() => api.readSnapshot()).thenReturn(SensorSnapshot(...));  // 同步返回
  
  final snapshot = api.readSnapshot();  // 不是 Future
});
```

或者把业务逻辑包一层接口，测试 mock 接口。

---

### Q7: Windows / Linux 也想用 Native Interop 可以吗？

**A**: ❌ **不支持**。Native Interop 只支持 Android（JNI）、iOS / macOS（FFI）。Windows / Linux 仍用平台通道。

同一份 Pigeon 文件可以同时生成平台通道（Windows/Linux）和 Native Interop（Android/iOS/macOS）。Dart 侧按 `Platform.isWindows || Platform.isLinux` 选择创建方式。

---

### Q8: 生成期报错「@TaskQueue is not supported with Native Interop」？

**A**: Native Interop 不支持 `@TaskQueue`。**解决**：

1. 去掉定义文件中的 `@TaskQueue` 注解。
2. 在宿主侧手动切线程（见 Q3）。
3. 或者保持平台通道（平台通道支持 `@TaskQueue`）。

---

### Q9: 如何对比 Native Interop 和平台通道的性能？

**A**: 建议在同一应用里并存两种，分别测量：

1. **延迟**：用 `Stopwatch` 测量 Dart 调用到返回的时间。Native Interop 应明显更快（无序列化）。
2. **吞吐量**：高频调用（如每秒 100 次）下，对比两种的 CPU / 内存占用。
3. **后台 isolate**：Native Interop 可从后台 isolate 直调，平台通道需要 `BackgroundIsolateBinaryMessenger`。

**示例**（对比延迟）：

```dart
void benchmark() {
  // 平台通道
  final channelApi = SensorHostApi();  // 平台通道版
  final sw1 = Stopwatch()..start();
  for (var i = 0; i < 1000; i++) {
    await channelApi.readSnapshot();
  }
  print('Platform channel: ${sw1.elapsedMilliseconds}ms');

  // Native Interop
  final nativeApi = SensorHostApi.createWithNativeInteropApi();
  final sw2 = Stopwatch()..start();
  for (var i = 0; i < 1000; i++) {
    nativeApi.readSnapshot();  // 同步，不是 Future
  }
  print('Native Interop: ${sw2.elapsedMilliseconds}ms');
}
```

---

### Q10: 什么时候才应该用 Native Interop 代替平台通道？

**A**: **当前不建议作为默认**。等官方宣布 stable 后再全面迁移。

**可以试用的场景：**
- 插件作者在分支上试验，对比性能
- 高频数据流（音频帧、传感器）且目标只在 Android/iOS/macOS
- 后台 isolate 需要同步查询宿主
- 愿意承担 preview 特性的潜在风险

**暂时保持平台通道的场景：**
- 需要全平台（含 Windows/Linux）
- 需要 `@TaskQueue`
- 生产应用的唯一通信路径（preview 特性，API 可能变化）

---

## 💡 最佳实践

### 1. 先判断是否真的需要 Native Interop

**决策树**：

```
是否需要全平台（Windows/Linux）？
├─ 是 → ✅ 保持平台通道
└─ 否 → 是否需要 @TaskQueue？
   ├─ 是 → ✅ 保持平台通道
   └─ 否 → 是否需要同步调用、高频数据流、或后台 isolate 直调？
      ├─ 否 → ✅ 保持平台通道（已稳定，无需冒预览风险）
      └─ 是 → 是否生产应用？
         ├─ 是 → ⚠️ 与平台通道并存，Native Interop 仅做性能对比
         └─ 否 → ✅ 可试 Native Interop 预览
```

### 2. 耗时操作不要在同步方法里跑

```dart
// ❌ 避免：在 UI isolate 同步调用耗时方法
void onButtonPressed() {
  final snapshot = api.readSnapshot();  // 如果宿主实现耗时，会堵 UI
}

// ✅ 推荐：在后台 isolate 同步调用
void onButtonPressed() async {
  final snapshot = await Isolate.run(() {
    final api = SensorHostApi.createWithNativeInteropApi();
    return api.readSnapshot();
  });
}
```

### 3. 与平台通道并存，作为回退路径

```dart
SensorHostApi _createApi() {
  if (Platform.isWindows || Platform.isLinux) {
    return SensorHostApi();  // 平台通道
  } else if (shouldUseNativeInterop) {
    return SensorHostApi.createWithNativeInteropApi();  // Native Interop
  } else {
    return SensorHostApi();  // 回退到平台通道
  }
}
```

### 4. 升级到 Flutter 3.50+

Native Interop 在 Flutter 3.50 之前有多 Engine 路由限制。升级到 3.50+ 后再试。

```bash
flutter upgrade
flutter --version  # 确认 >= 3.50
```

### 5. 生成文件提交到 Git

Native Interop 的生成物与平台通道不兼容，不要混用版本。

```bash
git add pigeons/ lib/src/*_api.g.dart android/ ios/
git commit -m "启用 Pigeon Native Interop 预览"
```

### 6. 真机验证内存与线程

Native Interop 直接操作 FFI / JNI，内存管理和线程切换由 Pigeon 和宿主共同负责。用 Instruments（iOS）/ LeakCanary（Android）检查内存泄漏。

---

## 🔗 相关资源

- 判断是否适用：[prompts/platform/audit-pigeon-native-interop-fit.md](../prompts/platform/audit-pigeon-native-interop-fit.md)
- 启用配置：[prompts/platform/enable-pigeon-native-interop.md](../prompts/platform/enable-pigeon-native-interop.md)
- Pigeon 平台通道工作流：[workflows/pigeon-platform-channels.md](pigeon-platform-channels.md)
- FFIgen / JNIgen 工作流：[workflows/ffigen-jnigen-native-interop.md](ffigen-jnigen-native-interop.md)
- 后台 isolate：[workflows/isolate-background-compute.md](isolate-background-compute.md)
- Pigeon 包（30.0.4）：[https://pub.dev/packages/pigeon](https://pub.dev/packages/pigeon)
- Pigeon Native Interop 官方指南（preview）：[https://github.com/flutter/packages/blob/main/packages/pigeon/native_interop_guide.md](https://github.com/flutter/packages/blob/main/packages/pigeon/native_interop_guide.md)
- Flutter 官方文档：[https://docs.flutter.dev/interop/pigeon](https://docs.flutter.dev/interop/pigeon)
- 官方博客（2026-11-12）：[https://flutter.dev/blog/stable-native-interop](https://flutter.dev/blog/stable-native-interop)
- Flutter 3.50 发布说明：[https://flutter.dev/blog/whats-new-in-flutter-3-50](https://flutter.dev/blog/whats-new-in-flutter-3-50)
- flutter/flutter#195877（多 Engine 路由）：[https://github.com/flutter/flutter/issues/195877](https://github.com/flutter/flutter/issues/195877)

**文档核对日期：2026-12-02**

---

**预览特性，谨慎试用 ⚠️**

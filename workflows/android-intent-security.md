# Flutter 3.50：Android Intent 入口校验与 Release 引擎旗标限制

**升级后 release 包不再接受外部 Intent 随意指定路由、Dart 入口、缓存引擎或引擎旗标；匹配清单声明的标准深链仍然可用。**

> 作者：Loong (SSLoong) | 日期：2026-12-05

本文对齐 **Flutter 3.50** 稳定版。动手前先跑 `flutter --version`，确认版本 ≥ 3.50。低于 3.50 时，下面两项加固还没进稳定版。

**核对日期**：2026-12-05。事实以这两篇 breaking-change 原文为准（仓库源文件，XML 标签完整）：

- [Stricter Android Intent verification for app entrypoints](https://docs.flutter.dev/release/breaking-changes/stricter-android-entrypoint-intent-verification)
- [Restrict Android engine flags in release mode](https://docs.flutter.dev/release/breaking-changes/restrict-android-engine-flags-release-mode)

发布说明把两件事写在同一段 [Intent security hardening](https://flutter.dev/blog/whats-new-in-flutter-3-50#intent-security-hardening)。博客是摘要，行为以 breaking-change 正文为准。博客写 “Debug builds log warnings for ignored extras”，正文是：**debug 与 profile 都跳过入口校验，extras 仍然生效**，只在「按 release 规则这次校验会失败」时打警告。博客用 “reject” 把「嵌入层丢掉 Intent 旗标」和「CLI 对预编译 release 直接 fatal」说成一件事，操作时必须拆开。

两项加固 landed 版本都是 **3.50.0-0.1.pre**，稳定版 **3.50**。

---

## 📋 背景

3.50 之前，Flutter Android 嵌入层相信启动它的 `Intent`。同一台设备上的其他应用可以伪造 extras，做四件事：

1. 用 `EXTRA_INITIAL_ROUTE` / `"route"` 把用户带到内部敏感路由。
2. 用 `EXTRA_DART_ENTRYPOINT` / `"dart_entrypoint"` 和 `EXTRA_DART_ENTRYPOINT_ARGS` / `"dart_entrypoint_args"` 执行任意 Dart 入口或塞入参数。
3. 用 `EXTRA_CACHED_ENGINE_ID` / `"cached_engine_id"` 和 `EXTRA_CACHED_ENGINE_GROUP_ID` / `"cached_engine_group_id"` 复用已经认证过的内存引擎。
4. 用引擎配置旗标做参数注入。官方点名的例子是伪造 `--aot-shared-library-name`；同类旗标还包括 `--dart-flags`、`--route`、`--trace-startup` 等 tracing 旗标。

这是同一条信任边界：**release 的生产边界不可变**。外部 `Intent` 不能再在启动时改入口身份，也不能再在启动时改引擎旗标。配置只能来自已编译（引擎旗标文档写的是已签名）的 `AndroidManifest.xml`，或引擎初始化之前的编程配置。

两条规则不要合成一句「release 不能用 extras」：

| 传入物 | Release 里谁说了算 | Debug / Profile |
|--------|-------------------|-----------------|
| 入口 extras：`"route"`、`"dart_entrypoint"`、`"dart_entrypoint_args"`、`"cached_engine_id"`、`"cached_engine_group_id"` | 先校验发送方。通过才采用；失败则忽略，并按下面的回退表处理 | 跳过校验，extras 仍生效。若按 release 规则会失败，打警告（含目标组件、extras、迁移说明），方便 `adb shell am start` 和自动化测试 |
| 引擎配置旗标（`--dart-flags`、`--route`、tracing 等），经 Intent extras 或 `Intent.putExtra()` | **一律忽略**，嵌入层打警告后丢弃。不看出身是不是本应用。只读清单，或引擎启动前的编程配置 | 接受并解析，启动时动态生效 |
| `flutter run --release --use-application-binary` 再带引擎配置旗标 | **CLI fatal error**。预编译包的清单不能在编译后改，二进制又会忽略运行时旗标，CLI 拒绝静默继续 | 不 fatal。`--use-application-binary` 时经 adb 把旗标交给二进制，不必重编 |

入口校验失败时的回退（只发生在 release，且发送方没通过校验）：

| Extra | 常量 | 失败后 |
|-------|------|--------|
| `"route"` | `EXTRA_INITIAL_ROUTE` | 命令行参数，否则清单 `io.flutter.InitialRoute`，再否则 `"/"` |
| `"dart_entrypoint"` | `EXTRA_DART_ENTRYPOINT` | 清单 `io.flutter.Entrypoint`，否则 `"main"` |
| `"dart_entrypoint_args"` | `EXTRA_DART_ENTRYPOINT_ARGS` | 忽略，返回 `null`。没有 metadata 回退 |
| `"cached_engine_id"` | `EXTRA_CACHED_ENGINE_ID` | 忽略，返回 `null` |
| `"cached_engine_group_id"` | `EXTRA_CACHED_ENGINE_GROUP_ID` | 忽略，返回 `null` |

入口校验涉及的类是 `FlutterActivity` 和 `FlutterFragmentActivity`。引擎旗标的编程接口是另一组：`getFlutterEngineFlags()`、`FlutterFragment.withNewEngine().flutterEngineFlags(...)`、`FlutterEngine` 构造函数。不要把类名表混用。

`Intent` 视为本应用发出（入口 extras 可以在 release 生效）的条件：

- Activity `android:exported="false"`：自动信任。
- Android 14+（API 34+）：`getLaunchedFromUid()` 与应用 UID 相同。
- Android 13 及更早（API 33 及更低）：`getCallingPackage()` 与应用包名相同。这要求用 `startActivityForResult()` 或 `startActivityIfNeeded()` 启动。

深链没有被关掉。`Intent.ACTION_VIEW` 仍然支持，但 URI 必须匹配 `AndroidManifest.xml` 里声明的 `<intent-filter>`，除非这条 `Intent` 已经被校验为应用自己发出。

同一篇引擎旗标文档里有一句内部张力：行为表写 release **打警告并丢弃** Intent 里的引擎旗标；迁移小节又写 “silently ignored”。以行为表为准：进程继续启动，旗标不生效，并打警告。这不是 CLI fatal。迁移小节的 “silently” 只表示应用不会因为这条 extra 崩溃或改配置。

---

## 🎯 目标

- ✅ 先确认本机 Flutter ≥ 3.50，再决定要不要改
- ✅ 审计 Manifest、原生启动代码、adb / CI 脚本，分清「入口 extras」和「引擎旗标」
- ✅ 把项目归进一条迁移路径：无需迁移、改深链、改清单 metadata、改 `exported`、改 `startActivityForResult`、子类覆盖、测试改 profile、或让 CLI 在编译期写入清单
- ✅ 用可复制提示词改 `AndroidManifest.xml` 和启动代码，且不发明文档里没有的键名
- ✅ 验证四条互不替代的结果：debug/profile 警告、release 忽略与回退、声明过的深链仍通、`--use-application-binary --release` 加旗标 fatal

---

## 🔧 适用场景

| 场景 | 适合度 | 说明 |
|------|--------|------|
| 普通 App，通知 / 快捷方式 / 外部跳转要打开指定页 | ⭐⭐⭐⭐⭐ | 改 `ACTION_VIEW` 深链，并声明匹配的 `<intent-filter>`。不要再传 `EXTRA_INITIAL_ROUTE` |
| 只有系统启动器打开主 Activity，没有上述 extras | ⭐⭐⭐⭐⭐ | 入口侧通常无需迁移。主 launcher 必须保持 exported |
| 不希望被其他应用直接打开的 Flutter Activity | ⭐⭐⭐⭐⭐ | `android:exported="false"`，入口 extras 自动信任 |
| add-to-app、多引擎缓存、入口要随运行时变化 | ⭐⭐⭐⭐⭐ | 子类覆盖入口方法；引擎旗标走 `getFlutterEngineFlags()` 或 `FlutterEngine` 构造函数，不要走 Intent extras |
| 用 `adb shell am start` 给 release 包传 `route` 或引擎旗标 | ⭐⭐⭐⭐⭐ | release 下入口 extra 未校验通过会被忽略；引擎旗标一律被忽略并警告。动态试验改 profile |
| CI 对预编译 release 使用 `--use-application-binary` 并传旗标 | ⭐⭐⭐⭐⭐ | CLI fatal。这是失败路径，不是「跑起来但旗标没生效」 |
| 普通 `flutter run --release` / `flutter build apk --release` / `flutter build appbundle` | ⭐ | 引擎旗标限制的「不受影响」清单。Gradle 编译时由 CLI 把旗标注入清单 |
| debug / profile 里跑测试和基准 | ⭐ | 动态 extras 与旗标仍可用，不必为了 3.50 改掉 |
| 只想处理 AGP 9、HCPP、Impeller、SPM | ⭐ | 不是本文。那些是别的 3.50 主题 |

**怎么选：**

- **普通 App，只走官方深链**：外部要进指定页时发 `ACTION_VIEW`，URI 与清单 `<intent-filter>` 一致。静态初始路由写 `io.flutter.InitialRoute`。不要用 `"route"` extra 当深链。
- **add-to-app / 多入口**：不需要被外部打开的 Activity 设 `exported="false"`。动态 Dart 入口覆盖 `getDartEntrypointFunctionName()` / `getDartEntrypointArgs()`。缓存引擎的 id 放在你自己的代码里选，不要从外部 Intent 读 `cached_engine_id`。
- **用 adb extras 测 release**：入口身份和引擎旗标都不要指望 extras。要动态改旗标或路由旗标，编译并运行 **profile**。profile 的性能特征接近 release，同时保留 Intent extras 和 CLI 的动态旗标，且不用重编译。
- **CI `--use-application-binary`**：预编译 release **再带引擎配置旗标** 会 fatal。要么去掉旗标，要么去掉 `--use-application-binary` 让 CLI 在编译期写入清单，要么每种配置编一个 release 包，要么把这条流水线改成 profile。
- **无需迁移**：根本不传那五个入口 extras；或目标 `FlutterActivity` / `FlutterFragmentActivity` 未 exported。引擎旗标侧另算：普通 Gradle release、debug/profile 测试、以及 `--use-application-binary` 但不传引擎旗标，都不用改。

---

## 🚀 完整流程

### Step 1: 审计 extras、exported 和旗标入口

**人工操作**：

```bash
flutter --version
# 确认 Flutter 3.50.x 或更高。低于 3.50 不要按本文改生产行为。
```

在仓库里搜文档点名的键和调用（组件名换成你的工程）：

```bash
rg -n "EXTRA_INITIAL_ROUTE|EXTRA_DART_ENTRYPOINT|EXTRA_DART_ENTRYPOINT_ARGS|EXTRA_CACHED_ENGINE_ID|EXTRA_CACHED_ENGINE_GROUP_ID|\"route\"|\"dart_entrypoint\"|\"dart_entrypoint_args\"|\"cached_engine_id\"|\"cached_engine_group_id\"|io\\.flutter\\.InitialRoute|io\\.flutter\\.Entrypoint|io\\.flutter\\.embedding\\.android\\.DartFlags|io\\.flutter\\.embedding\\.android\\.EnableDartProfiling|getFlutterShellArgs|getFlutterEngineFlags|getDartEntrypointFunctionName|getDartEntrypointArgs|startActivityForResult|startActivityIfNeeded|--use-application-binary|--dart-flags|--trace-startup|android:exported" \
  android android/app/src .github ci scripts
```

同时打开 `android/app/src/main/AndroidManifest.xml`（以及 `debug` / `profile` / `release` 源码集里的覆盖清单）。记录：

1. 哪些 `FlutterActivity` / `FlutterFragmentActivity` 是 `exported="true"`。带 `ACTION_MAIN` + `CATEGORY_LAUNCHER` 的主 Activity 必须保持 exported。
2. 通知、快捷方式、App Links、原生 `startActivity` 有没有写入上面五个 extra。
3. 脚本或 CI 有没有 `adb shell am start`，或 `flutter run --release --use-application-binary` 再加引擎旗标。
4. 引擎旗标的 `<meta-data>` 是否写在 `<application>` 下。入口 / 路由的 `<meta-data>` 官方示例写在 `<activity>` 里。层级不同。

**AI 提示词**（只审计）：[prompts/android/audit-intent-extras-and-engine-flags.md](../prompts/android/audit-intent-extras-and-engine-flags.md)。

**检查点**：结论必须是分类，而不是「建议加强安全」。每一处命中都要标成「入口 extra / 引擎旗标 / 深链 filter / 仅 debug 脚本」。

---

### Step 2: 归类

对每一处命中只选一条。一个工程可以同时有多条，但不要用一条策略覆盖另一种 extra。

| 归类 | 判定 | 动作 |
|------|------|------|
| 无需迁移 | 不传五个入口 extras，或目标 Activity 未 exported；且 release 不靠 Intent / 预编译 CLI 传引擎旗标 | 停在审计。主 launcher 仍须 exported |
| 改深链 | 通知、快捷方式、外部跳转靠 `EXTRA_INITIAL_ROUTE` 进指定页 | `ACTION_VIEW` + 匹配的 `<intent-filter>` |
| 改清单 metadata | 入口和初始路由是静态的 | `<activity>` 内 `io.flutter.Entrypoint`、`io.flutter.InitialRoute` |
| 改 exported | 这个 Activity 不需要被外部直接打开 | `android:exported="false"` |
| 改 startActivityForResult | 应用内要打开 **exported** Activity，且覆盖 Android 13 及更早 | `startActivityForResult()` 或 `startActivityIfNeeded()`。不必实现 `onActivityResult()` |
| 子类覆盖 | 入口或参数必须动态，又不能信 Intent | 覆盖 `getDartEntrypointFunctionName()` / `getDartEntrypointArgs()` |
| 测试改 profile | 测试或基准要在启动时改旗标 | `--profile`，不要对 release 传 extras |
| 旗标静态化 | 必须跑 release，且旗标固定 | `<application>` 下声明，或 CLI 编译期注入。不要 `--use-application-binary` |
| add-to-app | 宿主自己创建引擎或 Fragment | `getFlutterEngineFlags()`、`flutterEngineFlags(...)`，或 `FlutterEngine` 构造函数后放入 `FlutterEngineCache` |

官方写明 **不需要** 为入口校验迁移的两种情况：不传那五个 extras；目标 `FlutterActivity` / `FlutterFragmentActivity` 不是 exported。

官方写明 **引擎旗标侧不受影响**：`flutter run --release`、`flutter build apk --release`、`flutter build appbundle`；debug 或 profile 的测试与基准；使用 `--use-application-binary` 但不传引擎配置旗标。

官方写明 **引擎旗标侧受影响**：adb 或原生 Intent 给 release 传旗标或路由参数；CI 用 `--use-application-binary` 给预编译 release 传旗标；Bazel 等非 Gradle / hermetic 构建在启动时配旗标。

**检查点**：每条命中只有一个归类。`"route"` extra 和引擎旗标 `--route` 分开写。

---

### Step 3: 按归类改清单和启动代码

**人工操作**：选定归类后再让 AI 改。提示词：[prompts/android/migrate-and-verify-intent-hardening.md](../prompts/android/migrate-and-verify-intent-hardening.md)。

下面的 XML / 代码与官方示例一致。占位符（`MyFlutterActivity`、`myCustomEntrypoint`、`/customRoute`、`--some-dart-flag`、`myapp://product_details`）是文档原文，合入前换成你的值。

#### 3.1 不需要被外部打开的 Activity

```xml
<activity
    android:name=".MyFlutterActivity"
    android:exported="false">
</activity>
```

主 launcher（`ACTION_MAIN` + `CATEGORY_LAUNCHER`）必须保持 exported，否则系统启动器打不开应用。

#### 3.2 外部进指定页：标准深链，不用 EXTRA_INITIAL_ROUTE

```java
Intent intent = new Intent(context, MainActivity.class);
intent.setAction(Intent.ACTION_VIEW);
intent.setData(Uri.parse("myapp://product_details"));
```

必须在清单里声明 **匹配这个 URI** 的 `<intent-filter>`，嵌入层才能校验。breaking-change 没有给出 `myapp://product_details` 对应的 filter XML，不要自己编一套 data 标签充官方示例。

官方链接「Set up Flutter Android deep links」指向的页面标题是 **Set up app links for Android**，URL 是 <https://docs.flutter.dev/cookbook/navigation/set-up-app-links>。该页要求把 filter 放进 `.MainActivity` 的 `<activity>`，并把 `example.com` 换成自己的域名：

```xml
<intent-filter android:autoVerify="true">
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />
    <data android:scheme="http" android:host="example.com" />
    <data android:scheme="https" />
</intent-filter>
```

这是 **http/https App Link** 示例，不是 `myapp://` 自定义 scheme 的现成片段。scheme、host、path 必须和真正发出的 URI 一致，否则 release 下这条深链不会被当成已声明链接。

同一页还有两则与 3.50 入口校验无关、但会影响「深链还能不能进 Dart」的 metadata，写在 `<activity>` 里：

- Flutter **低于 3.27** 时，默认深链需要手动打开：`flutter_deeplinking_enabled` = `true`。
- 使用 `app_links` 等第三方插件时，Flutter 默认深链处理会破坏插件，应设 `flutter_deeplinking_enabled` = `false`。

#### 3.3 静态入口和初始路由

官方示例放在 **`<activity>` 内**，不是 `<application>` 下：

```xml
<activity
    android:name=".MyFlutterActivity"
    android:exported="true">
    <meta-data
        android:name="io.flutter.Entrypoint"
        android:value="myCustomEntrypoint" />
    <meta-data
        android:name="io.flutter.InitialRoute"
        android:value="/customRoute" />
</activity>
```

校验失败时，初始路由还会先看命令行参数，然后才是 `io.flutter.InitialRoute`，最后才是 `"/"`。entrypoint args 和两个 cached engine id **没有** 这种 metadata 回退。

#### 3.4 Android 13 及更早：应用内打开 exported Activity

```diff
- startActivity(intent);
+ startActivityForResult(intent, REQUEST_CODE);
```

这样 `getCallingPackage()` 才会是本应用包名。不需要在 `onActivityResult()` 里处理结果。Android 14+ 走 `getLaunchedFromUid()`，这条替换是给 API 33 及更低的。

#### 3.5 动态入口：子类，不读 Intent extras

```java
public class MyFlutterActivity extends FlutterActivity {
    @NonNull
    @Override
    public String getDartEntrypointFunctionName() {
        return ConfigManager.getEntrypoint();
    }

    @Nullable
    @Override
    public List<String> getDartEntrypointArgs() {
        return ConfigManager.getArgs();
    }
}
```

官方写的是子类化 `FlutterActivity` 或 `FlutterFragmentActivity`。`ConfigManager` 是示例里的占位，文档没有给出这个类。

#### 3.6 引擎旗标：release 不读 Intent extras

测试和基准要动态改旗标：目标改成 profile（`--profile`）。

必须跑 release 且旗标固定时，在 **`<application>` 下** 声明。不要把这两项写进 `<activity>`，也不要和 `io.flutter.Entrypoint` 放错层级：

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <application
        android:label="my_app"
        android:name="${applicationName}"
        android:icon="@mipmap/ic_launcher">
        <!-- Declare engine configuration flags statically -->
        <meta-data
            android:name="io.flutter.embedding.android.DartFlags"
            android:value="--some-dart-flag" />
        <meta-data
            android:name="io.flutter.embedding.android.EnableDartProfiling"
            android:value="false" />
        <activity
            ...
        </activity>
    </application>
</manifest>
```

`--some-dart-flag` 是官方占位符。生产清单换成真正要固定的旗标；不需要的示例行不要留着。

用 CLI 对 release 测旗标时：`flutter build` 或 `flutter run` **不要** 加 `--use-application-binary`，让 CLI 在编译期把旗标写入清单。或者每种配置编一个 release 包。

`FlutterActivityAndFragmentDelegate.Host.getFlutterShellArgs` 已弃用，改 `getFlutterEngineFlags()`。

**检查点**：diff 里没有文档未出现的 meta-data 键。入口 metadata 在 activity 内，引擎旗标 metadata 在 application 下。

---

### Step 4: 分开验证四件事

官方没有贴出警告原文、fatal 原文，也没有贴出完整 adb 命令。下面用文档点名的入口（`adb shell am start`、extra 键 `"route"`、`ACTION_VIEW`、`flutter run --release --use-application-binary`）做对照。`-n`、`--es`、`-a`、`-d` 是 adb 常规参数，不是 Flutter 文档里的整行原文。组件名和 URI 换成你的工程。不要根据想象的 log 文案判通过。

#### 4.1 debug / profile：extras 仍生效，校验本会失败时有警告

```bash
adb shell am start -n <applicationId>/<Activity类> --es route "/customRoute"
```

分别对 **debug** 和 **profile** 包执行。预期：路由 extra 仍被采用；若该 Activity 是 exported，且这次启动过不了 release 的发送方校验，日志里有警告，内容包含目标组件、intent extras、迁移说明。profile 不是 release，不要把「profile 能用」记成「release 能用」。

#### 4.2 release：未通过校验的入口 extra 被忽略并回退

对 **release** 包发同一条 `--es route`。预期：不进入 `/customRoute`（除非它本来就是命令行参数、`io.flutter.InitialRoute` 或默认 `"/"`）。没有 `io.flutter.InitialRoute`、也没有命令行路由时，落到 `"/"`。

把 extra 换成 `dart_entrypoint_args`、`cached_engine_id` 或 `cached_engine_group_id` 时，release 校验失败的预期是这些值被忽略并返回 `null`，没有 metadata 可回退。

#### 4.3 声明过的深链在 release 仍然打开

URI 必须和清单 `<intent-filter>` 一致：

```bash
adb shell am start -a android.intent.action.VIEW -d "<与 intent-filter 匹配的 URI>" <applicationId>
```

预期：release 包打开 filter 对应的页面。再发一条 **未声明** 的 URI，或只带 `"route"` extra、不带匹配的 `ACTION_VIEW`：release 不应当把它当成深链放行。

#### 4.4 预编译 release 加引擎旗标：CLI fatal；运行中 extras 只是警告

引擎旗标文档点名的旗标包括 `--dart-flags`、`--route`、tracing 旗标（示例字符串 `--trace-startup`）。fatal 的条件是：**release，且使用 `--use-application-binary`，且另外传入了引擎配置旗标**。页面没有给出完整 CLI 拼法，旗标在 `flutter run` 上的参数名以本机 `flutter run -h` 为准。

```bash
flutter run --release --use-application-binary=<预编译 release 包路径> <引擎配置旗标>
```

预期：CLI **fatal error**，不以「应用已启动、旗标被悄悄丢掉」结束。

对照，这些不应 fatal：

```bash
flutter run --release
flutter build apk --release
flutter build appbundle
```

debug 或 profile 加上 `--use-application-binary` 再传旗标：行为表是经 adb 在运行时应用，不必重编。release 且 **不** 使用 `--use-application-binary`：CLI 在编译期把旗标注入 `AndroidManifest.xml`。

直接 `adb shell am start` 或原生 `putExtra()` 给 **release** 传引擎旗标：嵌入层打警告并丢弃，应用继续启动。不要把这条警告记成 CLI fatal，也不要把它记成旗标已生效。

**检查点**：四条都有记录（构建模式、命令、实际页面或退出码）。缺一条就不能声称升级完成。

---

### Step 5: add-to-app 与多引擎缓存

入口校验失败时，cached engine id / group id 返回 `null`。外部 Intent 不能再挂上一块已经认证过的引擎。`exported="false"` 的 Activity 自动信任，应用内部仍可以把 id 交给它；exported Activity 则必须先通过发送方校验。

动态入口不要读 extras，用 Step 3.5 的覆盖方法。引擎旗标用下面三处之一（官方 Kotlin 示例）：

子类化 `FlutterActivity` 或 `FlutterFragment`，覆盖 `getFlutterEngineFlags()`，不要再覆盖已弃用的 `getFlutterShellArgs()`：

```kotlin
class MyFlutterActivity : FlutterActivity() {
    override fun getFlutterEngineFlags(): List<String> {
        val flags = super.getFlutterEngineFlags().toMutableList()
        flags.add("--trace-startup")
        return flags
    }
}
```

宿主是 `FlutterFragment` 时，用 `FlutterFragment.NewEngineFragmentBuilder`：

```kotlin
val fragment = FlutterFragment.withNewEngine()
    .flutterEngineFlags(listOf("--trace-startup"))
    .build<FlutterFragment>()
```

自己管理引擎生命周期时，把参数交给 `FlutterEngine` 构造函数，再放入缓存：

```kotlin
val args = arrayOf("--trace-startup", "--enable-impeller=true")
val flutterEngine = FlutterEngine(context, args)
FlutterEngineCache.getInstance().put("my_engine_id", flutterEngine)
```

引擎旗标文档这里写的是 `FlutterActivity` 或 `FlutterFragment`，没有把 `getFlutterEngineFlags()` 同时点名到 `FlutterFragmentActivity`。入口校验才点名 `FlutterFragmentActivity`。add-to-app 若基类不同，只使用文档写明的那个重载，不要假设两个类表共用同一方法。

Bazel 等 hermetic 构建把编译和启动拆开时，同样不能在 release 启动时用 Intent 旗标补配置。要动态旗标就用 profile；要 release 就把旗标写进编译前的清单。

**检查点**：release 宿主不再 `putExtra` 引擎旗标或 cached engine id。引擎参数出现在构造函数、`getFlutterEngineFlags()` 或 `<application>` metadata 里。

---

## ✅ 验证清单

- [ ] `flutter --version` ≥ 3.50
- [ ] 搜过五个入口 extra、两类 metadata、`getFlutterShellArgs`、`--use-application-binary`
- [ ] 每一处命中已归类，`"route"` extra 和 `--route` 旗标没有混成一件事
- [ ] 主 launcher 仍 exported；只有不需要外部打开的 Activity 才 `exported="false"`
- [ ] 外部进指定页走 `ACTION_VIEW`，且 URI 匹配 `<intent-filter>`
- [ ] `io.flutter.Entrypoint` / `io.flutter.InitialRoute` 在 `<activity>` 内
- [ ] `io.flutter.embedding.android.DartFlags` / `EnableDartProfiling` 在 `<application>` 下
- [ ] Android 13 及更早、应用内打开 exported Activity 时使用 `startActivityForResult()` 或 `startActivityIfNeeded()`
- [ ] debug 与 profile：未校验 extras 仍生效，并有警告
- [ ] release：未校验的 `"route"` 被忽略并回退；cached engine / entrypoint args 校验失败时为 null
- [ ] release：匹配 filter 的深链仍能打开；未声明的 extras 不能当深链
- [ ] `flutter run --release --use-application-binary` 加引擎旗标时 CLI fatal
- [ ] 普通 `flutter run --release` 与 `flutter build apk --release` / `appbundle` 仍能完成
- [ ] add-to-app 不再靠 Intent extras 传旗标或缓存引擎 id

---

## 🤔 FAQ

### Q1: 升级后通知或快捷方式打不开指定页？

**A**: 多半以前用 `EXTRA_INITIAL_ROUTE` / `"route"` 打开一个 exported Activity。release 里发送方校验失败后，这条 extra 被忽略，路由回到命令行参数、`io.flutter.InitialRoute`，或 `"/"`。通知和快捷方式改成 `ACTION_VIEW`，并在清单声明匹配的 `<intent-filter>`。只改 Dart 路由、不改 Intent，release 仍然进不去。

### Q2: `adb shell am start --es route` 在 release 无效？

**A**: 这是入口校验的预期，不是 adb 坏了。`"route"` 在 release 必须先通过发送方校验；`adb shell am start` 过不了这道校验时，extra 被忽略并回退。debug 和 profile **仍接受** 这条 extra，同时在「release 会失败」时打警告。不要用 debug 的成功推断 release。

引擎旗标是另一条规则：release 对 Intent 里的 `--route`、`--dart-flags`、tracing 旗标一律忽略并打警告，即使用的是你自己的启动代码。

### Q3: 深链是不是也不能用了？

**A**: 能用。官方明确保留深链。`ACTION_VIEW` 的 URI 必须匹配清单里的 `<intent-filter>`，除非这条 Intent 已被校验为应用自己发出。未在清单声明的 URI，不能靠 extras 补上。Flutter 低于 3.27 时还要在 `<activity>` 里把 `flutter_deeplinking_enabled` 设为 `true`；用第三方深链插件时设为 `false`。这两则来自 App Links 文档，不是 3.50 入口校验新加的键。

### Q4: 主 Activity 能不能 `exported="false"`？

**A**: 不能。带 `ACTION_MAIN` 和 `CATEGORY_LAUNCHER` 的主 launcher 必须保持 exported，系统启动器才能拉起应用。`exported="false"` 只给不需要被外部直接打开的 Activity；那样入口 extras 会自动信任。

### Q5: Android 13 和 14 的校验差在哪？

**A**: API 34+ 用 `getLaunchedFromUid()` 对比应用 UID。API 33 及更低用 `getCallingPackage()` 对比包名，因此应用内启动 exported Activity 时要改 `startActivityForResult()` 或 `startActivityIfNeeded()`。不必处理 `onActivityResult()`。只改了 14 的路径、没改 13 的 `startActivity()`，旧系统上校验仍会失败。

### Q6: `getFlutterShellArgs` 还能用吗？

**A**: `FlutterActivityAndFragmentDelegate.Host.getFlutterShellArgs` 已弃用，改为 `getFlutterEngineFlags()`。Fragment 用 `FlutterFragment.withNewEngine().flutterEngineFlags(...).build()`。自己持有引擎时，把参数传给 `FlutterEngine` 构造函数，再 `FlutterEngineCache.getInstance().put(...)`。弃用的是这一个 Host 方法，不是整个 Activity API。

### Q7: CI 里预编译 release 突然 fatal？

**A**: `flutter run --release --use-application-binary` **并且**传入引擎配置旗标时，CLI 故意 fatal，避免旗标被静默丢掉却让流水线变绿。这和「release 运行中 Intent extras 被忽略并打警告、进程继续」不是同一条路径。

不受影响的是：不带旗标的 `--use-application-binary`；普通 `flutter run --release`；`flutter build apk --release`；`flutter build appbundle`。动态旗标改 `--profile`。必须测 release 时，去掉 `--use-application-binary`，让 CLI 把旗标写进清单，或为每种旗标组合各编一个 release 包。

---

## 💡 最佳实践

1. **先审计再改。** 五个入口 extra 和引擎旗标分开列。没有命中就不要改主 launcher 的 exported。
2. **release 的配置写死在编译产物或引擎启动前的代码里。** Intent extras 不是 release 的配置通道。
3. **外部进指定页只用深链。** filter 与 URI 同一对 scheme / host / path。自定义 scheme 不要照抄 App Links 文档里的 `example.com`。
4. **metadata 不要放错层级。** `io.flutter.Entrypoint` 与 `io.flutter.InitialRoute` 按官方示例放在 `<activity>`。`DartFlags` 与 `EnableDartProfiling` 放在 `<application>`。
5. **动态试验用 profile。** profile 保留 extras 和 CLI 动态旗标，性能特征接近 release。不要为了方便把 release 的校验关掉——文档没有这个开关。
6. **把 CLI fatal 写成失败，不要吞掉。** 预编译 release 加旗标若仍退出码 0，说明旗标没传到这条检查，或包不是 release。
7. **debug 警告当迁移清单，不当 release 已通过。** 警告出现，表示同样的 Intent 在 release 会被拒绝采用。
8. **缓存引擎 id 只在可信调用链里出现。** 校验失败返回 null，外部拿不到已认证引擎。id 的选择放在子类或宿主代码，不放进通知 Intent。

---

## 🔗 相关资源

- 审计提示词：[prompts/android/audit-intent-extras-and-engine-flags.md](../prompts/android/audit-intent-extras-and-engine-flags.md)
- 迁移与验证提示词：[prompts/android/migrate-and-verify-intent-hardening.md](../prompts/android/migrate-and-verify-intent-hardening.md)
- 入口校验：[https://docs.flutter.dev/release/breaking-changes/stricter-android-entrypoint-intent-verification](https://docs.flutter.dev/release/breaking-changes/stricter-android-entrypoint-intent-verification)
- 引擎旗标限制：[https://docs.flutter.dev/release/breaking-changes/restrict-android-engine-flags-release-mode](https://docs.flutter.dev/release/breaking-changes/restrict-android-engine-flags-release-mode)
- Breaking changes 索引（3.50 节）：[https://docs.flutter.dev/release/breaking-changes](https://docs.flutter.dev/release/breaking-changes)
- Flutter 3.50 博客，Intent security hardening：[https://flutter.dev/blog/whats-new-in-flutter-3-50#intent-security-hardening](https://flutter.dev/blog/whats-new-in-flutter-3-50#intent-security-hardening)
- Set up app links for Android（breaking-change 里的链接文字是 “Set up Flutter Android deep links”）：[https://docs.flutter.dev/cookbook/navigation/set-up-app-links](https://docs.flutter.dev/cookbook/navigation/set-up-app-links)
- Android Intent filters：[https://developer.android.com/guide/components/intents-filters](https://developer.android.com/guide/components/intents-filters)
- Issue [190450](https://github.com/flutter/flutter/issues/190450)、[190452](https://github.com/flutter/flutter/issues/190452)；PR [190249](https://github.com/flutter/flutter/pull/190249)
- Issue [180686](https://github.com/flutter/flutter/issues/180686)、[190461](https://github.com/flutter/flutter/issues/190461)；PR [190870](https://github.com/flutter/flutter/pull/190870)、[191328](https://github.com/flutter/flutter/pull/191328)、[191924](https://github.com/flutter/flutter/pull/191924)

深链进到 Dart 之后怎么映射页面，是路由层的事。本仓库的 [go_router 导航改造](gorouter-navigation.md) 不覆盖这次 Android 信任边界。

---

**release 只信清单和引擎启动前的代码。深链可以留，extras 不能当配置通道。**

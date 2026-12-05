# 提示词：按选定策略迁移 Intent 加固并给出验证

**用途**：在审计归类已经选定之后，修改 AndroidManifest 与原生启动代码，或把动态旗标测试改到 profile，并给出可以对照的验证命令。不扩大范围，不发明 API。

---

## 📋 适用场景

- 审计已完成，每一处命中都有归类
- 需要把通知 / 快捷方式从 `EXTRA_INITIAL_ROUTE` 改成深链
- 需要把静态入口写入清单，或在子类里提供动态入口
- CI 在 `flutter run --release --use-application-binary` 上因为引擎旗标 fatal

---

## 📥 输入要求

在 Cursor 中准备：

1. 审计结论（使用 [audit-intent-extras-and-engine-flags.md](audit-intent-extras-and-engine-flags.md) 的输出）
2. 本次允许的归类，只选实际命中的几条：改深链 / 改清单 metadata / 改 exported / 改 startActivityForResult / 子类覆盖 / 测试改 profile / 旗标静态化 / add-to-app
3. 对应的清单片段和启动代码
4. `flutter --version`，必须 ≥ 3.50
5. 深链要使用的真实 URI（scheme、host、path）。没有的话不要让模型编

---

## 💬 提示词模板

```markdown
审计归类已经确定。请只改我点名的归类，并给出验证命令。不要顺手重构无关 Android 代码。

**Flutter 版本**：
[粘贴 flutter --version，须 ≥ 3.50]

**本次归类**：
[从审计结论粘贴，例如：通知改深链；MainActivity 保持 exported；基准从 release extras 改 profile]

**现有清单与启动代码**：
[粘贴将要修改的片段]

**深链 URI（若本次包括改深链）**：
[scheme / host / path。没有就写「本次不改深链」]

**必须遵守的官方示例（键名和层级不要改）**：

1. 不需要外部打开的 Activity：
   android:exported="false"
   主 launcher（ACTION_MAIN + CATEGORY_LAUNCHER）必须保持 exported。

2. 外部进指定页用 ACTION_VIEW，不用 EXTRA_INITIAL_ROUTE：
   intent.setAction(Intent.ACTION_VIEW);
   intent.setData(Uri.parse("myapp://product_details"));
   文档没有提供 myapp:// 的 intent-filter XML。
   filter 必须匹配我给出的真实 URI，放在对应 activity 内。
   不要把 Set up app links for Android 里的 example.com http/https 示例原样套到自定义 scheme 上。
   该页 URL：https://docs.flutter.dev/cookbook/navigation/set-up-app-links

3. 静态入口写在 activity 内，而不是 application 下：
   io.flutter.Entrypoint
   io.flutter.InitialRoute

4. Android 13 及更早，应用内启动 exported Activity：
   startActivity(intent) 改为 startActivityForResult(intent, REQUEST_CODE)
   或 startActivityIfNeeded()。不要添加 onActivityResult() 处理。

5. 动态入口，子类化 FlutterActivity 或 FlutterFragmentActivity：
   覆盖 getDartEntrypointFunctionName() 与 getDartEntrypointArgs()
   不要从 Intent extras 读入口。

6. 引擎旗标的静态声明写在 application 下：
   io.flutter.embedding.android.DartFlags
   io.flutter.embedding.android.EnableDartProfiling
   不要写到 activity 里。--some-dart-flag 是文档占位符，换成我指定的旗标；我没指定就不要填占位符。

7. add-to-app：
   FlutterActivity 或 FlutterFragment 覆盖 getFlutterEngineFlags()，
   不要覆盖已弃用的 getFlutterShellArgs()。
   FlutterFragment 使用 FlutterFragment.withNewEngine().flutterEngineFlags(...).build()。
   自管引擎时把参数传给 FlutterEngine 构造函数，再 FlutterEngineCache.getInstance().put(...)。
   入口校验点名的是 FlutterActivity / FlutterFragmentActivity；
   getFlutterEngineFlags() 的文档点名的是 FlutterActivity / FlutterFragment。
   基类对不上时停下来说明，不要假设方法存在。

8. 动态旗标的测试和基准改为 profile，不要在 release Intent 里保留旗标。

**请输出**：

- 每个文件的修改后片段（只含变更周边）
- 未改动的主 launcher exported 说明
- 验证命令与预期，分成四段，不要合并预期：
  1. debug 与 profile：adb shell am start 传递 --es route。extras 仍生效；若 release 会校验失败，应有警告（组件、extras、迁移说明）。文档没有警告原文，不要编造 log 句子。
  2. release：同一条 route extra 被忽略。回退顺序是命令行参数、io.flutter.InitialRoute、"/"。entrypoint args 与 cached engine id 在校验失败时为 null。
  3. release：ACTION_VIEW 且 URI 匹配 intent-filter 时仍然打开。未声明的 URI 或单独的 route extra 不算深链成功。
  4. flutter run --release --use-application-binary=<apk> 再加引擎配置旗标时期望 CLI fatal error。
     adb 把引擎旗标传给已安装 release 包时期望忽略并警告、进程继续。
     flutter run --release、flutter build apk --release、flutter build appbundle 不在 fatal 范围内。
- 旗标名只使用文档已经写出的 --dart-flags、--route、--trace-startup，或我粘贴的脚本里已经在用的旗标。
  flutter run 的参数拼法以本机 flutter run -h 为准，不要发明文档没有的开关。

如果某一步缺少 URI、Activity 类名或旗标值，停在该步提问，不要用 example.com 或 --some-dart-flag 填进我的生产清单。
```

---

## ✅ 验证步骤

把模型给出的命令换上真实的 applicationId、Activity 和 URI 后再跑。

```bash
flutter --version

# 1. debug / profile：route extra 仍应生效；校验本会失败时看日志警告
adb shell am start -n <applicationId>/<Activity类> --es route "/customRoute"

# 2. release：同一 extra 不应把应用带到 /customRoute
#    （除非该路径本来就是命令行参数、io.flutter.InitialRoute 或默认 "/"）

# 3. release 深链：URI 必须与 intent-filter 一致
adb shell am start -a android.intent.action.VIEW -d "<匹配的 URI>" <applicationId>

# 4. 预编译 release + 引擎配置旗标 → CLI fatal
flutter run --release --use-application-binary=<预编译 release 包路径> <引擎配置旗标>

# 对照：这些不应因本次加固而失败
flutter run --release
flutter build apk --release
flutter build appbundle
```

`-n`、`--es`、`-a`、`-d` 是 adb 的常规参数。Flutter 文档点名的是 `adb shell am start` 和 extra 键 `"route"`，没有提供整行命令，也没有提供 fatal 或警告的原文。判定标准是行为，不是某句固定英文。

**检查清单**：

- [ ] diff 里的 meta-data 键只有 `io.flutter.Entrypoint`、`io.flutter.InitialRoute`、`io.flutter.embedding.android.DartFlags`、`io.flutter.embedding.android.EnableDartProfiling`，以及深链文档中的 `flutter_deeplinking_enabled`（仅当版本 < 3.27 或使用第三方深链插件）
- [ ] 入口 metadata 在 `<activity>` 内，引擎旗标 metadata 在 `<application>` 下
- [ ] 主 launcher 仍是 exported
- [ ] 深链 filter 的 scheme / host / path 与实际 URI 一致
- [ ] debug 与 profile 的警告没有被当成 release 已通过
- [ ] CLI fatal 的那次运行退出码非 0；adb 传引擎旗标的 release 运行是警告而不是 fatal
- [ ] 没有新增 `onActivityResult()` 业务逻辑

---

## 🛠️ 常见问题

1. **模型写了自定义 scheme 的 intent-filter，但 data 仍是 example.com**
   - 删掉。App Links 文档的 http/https 示例不能代表 `myapp://`。把 data 改成审计时确认的 URI，或停下来补 URI。

2. **DartFlags 被放进了 activity**
   - 移到 `<application>` 下。`io.flutter.InitialRoute` 保持在 activity 内。两套键不要互换父节点。

3. **验证计划只写了 debug**
   - 补上 release 忽略、深链仍通、以及 `--use-application-binary --release` 加旗标的 fatal。四条缺一不可。

4. **模型让 CI 捕获 fatal 后改成退出码 0**
   - 拒绝。fatal 是为了避免旗标被静默忽略。动态旗标改 profile，或去掉 `--use-application-binary` 让 CLI 把旗标写入清单。

5. **模型在 FlutterFragmentActivity 上调用了文档没写的方法**
   - 入口覆盖方法的文档基类是 `FlutterActivity` 或 `FlutterFragmentActivity`。`getFlutterEngineFlags()` 的文档基类是 `FlutterActivity` 或 `FlutterFragment`。对不上就停止，把该调用标成未充分核对，不要编一个重载。

6. **Android 14 的改动被应用到了 minSdk 仍包含 13 的应用内启动**
   - API 33 及更低仍要 `startActivityForResult()` 或 `startActivityIfNeeded()`，否则 `getCallingPackage()` 对不上包名。

---

## 🔗 相关

- 工作流：[workflows/android-intent-security.md](../../workflows/android-intent-security.md)
- 只审计、不改代码：[audit-intent-extras-and-engine-flags.md](audit-intent-extras-and-engine-flags.md)
- 入口校验：<https://docs.flutter.dev/release/breaking-changes/stricter-android-entrypoint-intent-verification>
- Release 引擎旗标：<https://docs.flutter.dev/release/breaking-changes/restrict-android-engine-flags-release-mode>
- Set up app links for Android：<https://docs.flutter.dev/cookbook/navigation/set-up-app-links>

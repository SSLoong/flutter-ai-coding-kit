# 提示词：审计 Android Intent 入口 extras 与 Release 引擎旗标

**用途**：只审计 Manifest、原生启动代码和脚本 / CI，判断 Flutter 3.50 的入口校验与 release 引擎旗标限制是否命中，并给出迁移路径。不直接大改。

---

## 📋 适用场景

- 准备把 Android 包升到 Flutter 3.50，需要知道 release 行为会不会变
- 通知、快捷方式、add-to-app 或 adb 脚本在用 Intent extras 传路由或引擎旗标
- CI 使用 `flutter run --release --use-application-binary` 并可能附带旗标

---

## 📥 输入要求

在 Cursor 中打开或粘贴：

1. `flutter --version` 的完整输出
2. `android/app/src/main/AndroidManifest.xml`，以及 `debug` / `profile` / `release` 源码集里的覆盖清单
3. 原生启动代码：`FlutterActivity`、`FlutterFragmentActivity`、`FlutterFragment`、通知 / 快捷方式 / `startActivity` 所在文件
4. 脚本与 CI 里出现 `adb shell am start`、`--use-application-binary`、`--dart-flags`、`--route`、`--trace-startup` 的片段
5. 若有 add-to-app：创建 `FlutterEngine`、写入 `FlutterEngineCache` 的代码

工作流：[workflows/android-intent-security.md](../../workflows/android-intent-security.md)。

---

## 💬 提示词模板

```markdown
请审计这个 Flutter Android 工程是否受 Flutter 3.50 两项加固影响。只审计，不要改文件，不要提交。

**版本**：
[粘贴 flutter --version]

**清单**（main，以及 debug/profile/release 覆盖，如果有）：

[粘贴 AndroidManifest.xml]

**启动代码与脚本**：

[粘贴 Activity / Fragment / 通知 / 快捷方式 / adb / CI 中与 Intent、引擎旗标相关的片段，或说明已用搜索且无命中]

**官方边界（不要放宽，也不要加文档没有的 API）**：

入口校验（FlutterActivity / FlutterFragmentActivity，release）：
外部 Intent 在通过发送方校验之前，不能设置
EXTRA_INITIAL_ROUTE / "route"、
EXTRA_DART_ENTRYPOINT / "dart_entrypoint"、
EXTRA_DART_ENTRYPOINT_ARGS / "dart_entrypoint_args"、
EXTRA_CACHED_ENGINE_ID / "cached_engine_id"、
EXTRA_CACHED_ENGINE_GROUP_ID / "cached_engine_group_id"。
校验失败则忽略：
- 初始路由回退到命令行参数或 io.flutter.InitialRoute，否则 "/"
- 入口回退到 io.flutter.Entrypoint，否则 "main"
- entrypoint args、cached engine id、cached engine group id 返回 null
视为本应用发出：activity android:exported="false"；
Android 14+（API 34+）getLaunchedFromUid() 与应用 UID 相同；
Android 13 及更早 getCallingPackage() 与包名相同，且需 startActivityForResult() 或 startActivityIfNeeded()。
ACTION_VIEW 深链仍可用，URI 必须匹配清单 intent-filter，除非 Intent 已被校验为应用自己发出。
debug / profile 跳过校验，extras 仍生效；若校验本会失败，打警告。

引擎旗标（与上面不是同一条规则）：
release 忽略 Intent extras 里的引擎配置旗标（--dart-flags、--route、tracing 等），打警告后丢弃，只读已编译清单或引擎初始化前的编程配置。
flutter run --release --use-application-binary 再传引擎配置旗标时，CLI fatal error。
debug / profile 仍接受并解析 Intent extras。
getFlutterShellArgs 已弃用，改为 getFlutterEngineFlags()。

**请输出**：

1. 版本是否 ≥ 3.50。低于 3.50 时停止，不要按 3.50 行为给修改建议。
2. 命中表。每行：文件、符号或 extra 键、属于「入口 extra / 引擎旗标 / 深链 intent-filter / 清单 metadata / CI」。
   "route" extra 和引擎旗标 "--route" 分行。
3. 每个 exported 的 FlutterActivity / FlutterFragmentActivity：主 launcher 是否必须保持 exported。
4. 归类（可多选，每处命中只归一条）：
   无需迁移 / 改深链 / 改清单 metadata / 改 exported / 改 startActivityForResult /
   子类覆盖 getDartEntrypointFunctionName 与 getDartEntrypointArgs /
   测试改 profile / 旗标写入 application metadata 或编译期清单 /
   add-to-app 改 getFlutterEngineFlags、flutterEngineFlags 或 FlutterEngine 构造函数。
5. metadata 层级：io.flutter.Entrypoint 与 io.flutter.InitialRoute 应在 activity 内；
   io.flutter.embedding.android.DartFlags 与 EnableDartProfiling 应在 application 下。标出放错的项。
6. 明确写出两条不会发生的事，防止做错：
   - debug/profile 仍能用 extras，不能据此认为 release 也能用未校验 extras
   - 深链没有被取消
   - CLI fatal 与「运行中 extras 被忽略并警告」不是同一条路径
7. 若某处键名或调用不在上述官方列表里，标成「未充分核对的线索」，不要把它写成 3.50 的迁移步骤。

不要生成完整替换后的工程，不要新增文档未出现的 meta-data 键。
```

---

## ✅ 验证步骤

审计结束后人工核对，而不是让模型直接改代码：

- [ ] 版本门闩在输出的第一段
- [ ] 五个入口 extra 与引擎旗标分成两张表或两个小节
- [ ] 主 launcher 没有被建议设成 `exported="false"`
- [ ] 「无需迁移」只在官方的两种入口条件，或引擎旗标的不受影响清单上使用
- [ ] 深链结论是「匹配 intent-filter 则仍可用」，不是「深链失效」
- [ ] `--use-application-binary --release` 加旗标被写成 CLI fatal，而不是运行时警告
- [ ] 没有任何文档之外的类名、方法名、meta-data 键被当成必须修改项

搜索命令（与工作流相同，便于把输出贴回提示词）：

```bash
rg -n "EXTRA_INITIAL_ROUTE|EXTRA_DART_ENTRYPOINT|EXTRA_CACHED_ENGINE|io\\.flutter\\.(InitialRoute|Entrypoint)|io\\.flutter\\.embedding\\.android\\.(DartFlags|EnableDartProfiling)|getFlutterShellArgs|getFlutterEngineFlags|--use-application-binary|android:exported" \
  android .github ci scripts
```

---

## 🛠️ 常见问题

1. **模型把 debug 能打开指定页当成 release 也行**
   - 追问：请按 release 规则重写命中表。debug/profile 跳过校验，不能作为 release 通过的证据。

2. **模型建议关掉深链或删除所有 intent-filter**
   - 追问：ACTION_VIEW 在 URI 匹配清单声明时仍然支持。只列出不匹配或仍在用 EXTRA_INITIAL_ROUTE 的调用。

3. **模型把 CLI fatal 和 log 警告合成「启动失败」**
   - 追问：拆成两行。预编译 release 加引擎旗标是 CLI fatal；adb / 原生 Intent 把引擎旗标传给已安装的 release 包是忽略并警告，进程继续。

4. **模型发明了 shell args 的 extra 键名或新的 meta-data**
   - 删掉该行。引擎旗标文档没有给出 Intent extra 的键名，只给出了行为：release 忽略这些旗标。清单键只使用 `io.flutter.embedding.android.DartFlags` 与 `io.flutter.embedding.android.EnableDartProfiling`。

5. **模型改写了主 Activity 的 exported**
   - 拒绝。ACTION_MAIN + CATEGORY_LAUNCHER 必须保持 exported。

---

## 🔗 相关

- 工作流：[workflows/android-intent-security.md](../../workflows/android-intent-security.md)
- 按归类修改并验证：[migrate-and-verify-intent-hardening.md](migrate-and-verify-intent-hardening.md)
- 入口校验：<https://docs.flutter.dev/release/breaking-changes/stricter-android-entrypoint-intent-verification>
- 引擎旗标：<https://docs.flutter.dev/release/breaking-changes/restrict-android-engine-flags-release-mode>

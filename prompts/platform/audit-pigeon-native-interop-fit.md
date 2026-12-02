# 提示词：审计 Pigeon Native Interop 适用性

**用途**：判断现有 Pigeon 平台通道或新需求是否应保持平台通道、试用 Native Interop 预览，还是改走原始 FFIgen/JNIgen

---

## 📋 适用场景

- 现有插件或应用已用 Pigeon 平台通道，考虑是否迁移到 Native Interop
- 新需求要在 Dart 与宿主间通信，判断该用哪种方案
- 评估 Native Interop 的预览风险是否可接受

---

## 📥 输入要求

在 Cursor 中准备：

1. **调用清单**：
   - 哪些方法是 Dart → 宿主（HostApi）？哪些是宿主 → Dart（FlutterApi）？
   - 每个方法的参数、返回值、调用频率（每秒几次？用户操作还是高频数据流？）
   - 是否需要同步返回？是否从后台 isolate 调用？

2. **平台范围**：
   - 目标平台：Android / iOS / macOS / Windows / Linux？
   - 是否要全平台一致？

3. **线程与队列**：
   - 现有实现是否用了 `@TaskQueue`？
   - 宿主侧是否要在特定线程（如平台主线程、后台串行队列）执行？

4. **生产与预览**：
   - 是否生产应用？
   - 是否愿意承担 preview 特性的潜在风险（API 变更、边缘情况 bug）？

5. **多 Engine**：
   - 是否 add-to-app 或多 Engine 场景？
   - Flutter 版本是否 ≥ 3.50？

6. **工程文件**：
   - 现有 Pigeon 定义文件（如有）
   - `pubspec.yaml`
   - `flutter --version` 输出

---

## 💬 提示词模板

```markdown
审计下面的需求或现有实现，判断应该保持 Pigeon 平台通道、试用 Pigeon Native Interop 预览，还是改走原始 FFIgen/JNIgen。只输出决策表和建议，不要写代码。

**需求或现有实现**：
[简述功能，如「Dart 读取传感器快照，宿主在数据变化时回调 Dart」]

**调用清单**：
- Dart → 宿主（HostApi）：
  - `[methodName]([params]) -> [return]`：调用频率 [每秒几次 / 用户操作 / 偶发查询]，是否需要同步返回 [是/否]，是否从后台 isolate 调用 [是/否]
- 宿主 → Dart（FlutterApi）：
  - `[methodName]([params])`：回调频率 [每秒几次 / 偶发]

**平台范围**：
- 目标平台：[Android / iOS / macOS / Windows / Linux]
- 是否要全平台一致：[是/否]

**线程与队列**：
- 现有实现是否用了 `@TaskQueue`：[是/否]
- 宿主侧是否要在特定线程执行：[平台主线程 / 后台串行队列 / 无要求]

**生产与预览**：
- 是否生产应用：[是/否]
- 是否愿意试用 preview 特性：[是/否]

**多 Engine**：
- 是否 add-to-app 或多 Engine 场景：[是/否]
- Flutter 版本：[执行 `flutter --version` 的结果]

**工程**：
- Dart 包名：`[pubspec_name]`
- Android namespace：`[android_namespace]`
- 现有 Pigeon 定义文件：[路径，如 `pigeons/battery_api.dart`；无则填「无」]

---

**请输出决策表**：

| 维度 | 当前情况 | 平台通道 | Native Interop | FFIgen/JNIgen | 建议 |
|------|----------|----------|---------------|--------------|------|
| 平台范围 | [当前目标平台] | 全平台 | 仅 Android/iOS/macOS | 单平台 | [✅/❌] |
| 同步调用 | [是/否] | 不支持 | ✅ 支持 | ✅ 支持 | [✅/❌] |
| 高频数据流 | [是/否，每秒几次] | 序列化开销 | 直接调用 | 直接调用 | [✅/❌] |
| 后台 isolate | [是/否] | 需要 `BackgroundIsolateBinaryMessenger` | ✅ 直接支持 | ✅ 直接支持 | [✅/❌] |
| @TaskQueue | [是/否] | ✅ 支持 | ❌ 不支持 | N/A | [✅/❌] |
| 多 Engine | [是/否，Flutter 版本] | ✅ 稳定 | ⚠️ 需 Flutter 3.50+ | N/A | [✅/❌] |
| 生产稳定性 | [是/否生产] | ✅ 稳定 | ⚠️ **Preview** | ✅ 稳定 | [✅/❌] |
| 是否绑定已有 API | [是/否] | 自顶向下契约 | 自顶向下契约 | ✅ 自底向上绑定 | [✅/❌] |

**决策：**
- [ ] ✅ **保持 Pigeon 平台通道**：[原因，如「需要全平台一致」、「要用 @TaskQueue」、「生产应用且无明确性能瓶颈」]
- [ ] ⚠️ **试用 Pigeon Native Interop 预览**：[原因，如「需要后台 isolate 同步调用」、「高频数据流每秒 >10 次」]，**但需注意**：[列出风险，如「preview 特性，API 可能变更」、「不支持 @TaskQueue」、「多 Engine 需 Flutter 3.50+」]
- [ ] ✅ **改走原始 FFIgen/JNIgen**：[原因，如「要绑定已有 C/Objective-C/Java/Kotlin API」、「需要直接操作原生指针」]

**建议的下一步**：
1. [如「保持平台通道，无需改动」]
2. [如「在分支上试验 Native Interop，对比性能」]
3. [如「与平台通道并存，Native Interop 只用在高频数据流场景」]
4. [如「用 FFIgen/JNIgen 自底向上绑定已有 API，不用 Pigeon」]

**风险提示**：
- Pigeon Native Interop 仍是 preview，官方明确「isn't stable for production use」
- 只支持 Android / iOS / macOS，Windows / Linux 仍用平台通道
- 不支持 `@TaskQueue`，要自己管线程切换
- 多 Engine 在 Flutter 3.50 之前有已知限制（flutter/flutter#195877）
- 建议先在分支上试验，对比性能，再决定是否迁移生产

---

**相关资源**：
- Pigeon Native Interop 工作流：[workflows/pigeon-native-interop.md](../../workflows/pigeon-native-interop.md)
- Pigeon 平台通道工作流：[workflows/pigeon-platform-channels.md](../../workflows/pigeon-platform-channels.md)
- FFIgen / JNIgen 工作流：[workflows/ffigen-jnigen-native-interop.md](../../workflows/ffigen-jnigen-native-interop.md)
```

---

## ✅ 验证步骤

AI 输出决策表后：

1. **检查决策表**：
   - [ ] 每个维度都有明确的「当前情况」和「建议」
   - [ ] 决策与风险一致（如：preview 特性 → 不建议生产默认）
   - [ ] 列出了所有限制（平台、@TaskQueue、多 Engine、Flutter 版本）

2. **检查建议的下一步**：
   - [ ] 具体可执行（如「在分支上试验」而非「评估一下」）
   - [ ] 包含回退路径（如「与平台通道并存」）

3. **检查风险提示**：
   - [ ] 明确说明 Native Interop 是 preview
   - [ ] 列出不支持的场景（Windows/Linux、@TaskQueue）

---

## 🛠️ 常见问题

### Q1: AI 建议用 Native Interop，但我是生产应用，怎么办？

**A**: 建议与平台通道并存，Native Interop 只用在高频数据流或后台 isolate 直调的场景，保留平台通道作为回退路径。等官方宣布 stable 后再全面迁移。

---

### Q2: AI 建议保持平台通道，但我想试 Native Interop 怎么办？

**A**: 可以在分支上试验，对比性能。但要明确告知团队 Native Interop 是 preview，不作为生产默认。

---

### Q3: AI 建议用 FFIgen/JNIgen，和 Pigeon 有什么区别？

**A**: 
- **FFIgen/JNIgen**：自底向上，从已有 C/Objective-C/Java/Kotlin API 生成镜像绑定。适合绑定已有原生 API 或直接操作原生指针。
- **Pigeon**（含 Native Interop）：自顶向下，一份 Dart schema 生成跨平台契约。适合新建跨平台 API。

如果要绑定已有原生 API，用 FFIgen/JNIgen。如果要新建跨平台 API，用 Pigeon。

---

## 🔗 相关

- 工作流：[workflows/pigeon-native-interop.md](../../workflows/pigeon-native-interop.md)
- 启用配置：[enable-pigeon-native-interop.md](enable-pigeon-native-interop.md)
- Pigeon 平台通道：[workflows/pigeon-platform-channels.md](../../workflows/pigeon-platform-channels.md)
- FFIgen/JNIgen：[workflows/ffigen-jnigen-native-interop.md](../../workflows/ffigen-jnigen-native-interop.md)
- 官方博客（2026-11-12）：[https://flutter.dev/blog/stable-native-interop](https://flutter.dev/blog/stable-native-interop)

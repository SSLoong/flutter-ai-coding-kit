# 启用、验证与回退 Android HCPP

**用途**：按官方方式启用 HCPP（Hybrid Composition++），生成验证清单与 Manifest 变更说明。

---

## 📋 适用场景

- 已审计项目使用 Platform View（见 [audit-platform-view-usage.md](audit-platform-view-usage.md)）
- 决定在 API 34+ 设备启用 HCPP 以改善滚动、输入体验
- 需要生成测试验证清单、Manifest 配置与 PR 说明

---

## 📥 输入要求

在使用此提示词前，请准备：

1. **审计结果**（来自 `audit-platform-view-usage.md`）：
   - Platform View 使用位置
   - 当前合成模式
   - 已知问题（如滚动撕裂、输入延迟）

2. **目标设备信息**：
   - 测试设备型号与 API level（如 Pixel 7 / API 34）
   - 是否支持 Vulkan（大部分现代设备支持，可通过 `adb shell dumpsys | grep -i vulkan` 确认）

3. **项目状态**：
   - 当前 `AndroidManifest.xml` 是否已有其他 Platform View 配置
   - 是否使用 Flavor（若有，需为每个 flavor 单独配置）

---

## 💬 提示词模板

### 子任务 1: 生成验证清单

```markdown
基于以下审计结果，生成 HCPP 验证清单：

## 审计结果

[粘贴 audit-platform-view-usage.md 的输出]

例如：
- WebView 在 `lib/screens/web_view_screen.dart` 使用 Hybrid composition
- 有用户反馈滚动时 WebView 撕裂
- API 34+ 设备占比约 65%

## 测试设备

- Pixel 7 / Android 14 (API 34)
- Galaxy S21 / Android 13 (API 33) — 验证自动回退
- [其他设备...]

## 要求

生成详细的测试验证清单，包括：

1. **设备矩阵**：每种设备的预期行为（HCPP 启用 / 自动回退）
2. **测试步骤**（针对每个 Platform View 使用场景）：
   - 滚动流畅度：具体操作（如"快速滑动 10 秒"）与通过标准（如"无撕裂、FPS ≥55"）
   - 文本输入：具体操作与通过标准
   - 无障碍：TalkBack 验证步骤
   - 其他场景（如 SurfaceView、复杂 overlay）
3. **logcat 验证**：如何确认 HCPP 是否实际启用（关键字：`Using HCPP platform view rendering strategy`）
4. **自动回退验证**：在不满足条件的设备上确认功能正常

输出格式：Markdown 表格 + 详细步骤，可直接交给 QA 团队执行。
```

**示例输出**（AI 应返回）：

```markdown
## HCPP 验证清单

### 设备矩阵

| 设备 | API Level | Vulkan | 预期行为 | 验证要点 |
|------|-----------|--------|----------|----------|
| Pixel 7 | 34 | ✅ | HCPP 启用 | 滚动、输入、无障碍 |
| Galaxy S21 | 33 | N/A | 自动回退 Hybrid composition | 功能正常、无回归 |
| 低端机 | 34 | ❌ (OpenGLES) | 自动回退 Texture layer | 功能正常、无回归 |

### 测试步骤

#### 1. 滚动流畅度（Pixel 7 / API 34）

**场景**：WebView 页面快速滚动

1. 打开 `lib/screens/web_view_screen.dart` 对应的页面
2. 加载包含大量文本与图片的网页（如新闻页面）
3. 快速上下滑动 10 秒，观察撕裂与掉帧

**通过标准**：
- [ ] 无可见撕裂（WebView 与 Flutter 内容同步滚动）
- [ ] DevTools Performance 显示 FPS ≥55（profile 模式）
- [ ] logcat 包含 `Using HCPP platform view rendering strategy`

**对比基准**（未启用 HCPP）：
- 有轻微撕裂，FPS 波动在 48-55

#### 2. 文本输入（Pixel 7 / API 34）

**场景**：WebView 表单输入

1. 打开包含输入框的 WebView 页面
2. 点击输入框，调起键盘
3. 快速输入 50 个字符（包括中英文混合）

**通过标准**：
- [ ] 输入响应流畅，光标跟手
- [ ] 无可见延迟 >100ms
- [ ] 中英文切换无异常

#### 3. 无障碍（Pixel 7 / API 34）

**场景**：TalkBack 访问 Platform View

1. 启用 TalkBack（设置 → 无障碍 → TalkBack）
2. 用 D-pad 或手势导航到 WebView 内的按钮、链接
3. 确认每个元素可聚焦、可点击

**通过标准**：
- [ ] WebView 内所有交互元素可聚焦
- [ ] TalkBack 朗读正确（元素类型、文本内容）
- [ ] 点击操作生效

#### 4. 自动回退验证（Galaxy S21 / API 33）

**场景**：不满足 HCPP 条件的设备

1. 在 API 33 设备上安装启用 HCPP 的构建
2. 执行与 Pixel 7 相同的测试场景
3. 检查 logcat 是否有回退信息

**通过标准**：
- [ ] 功能无异常（与之前版本表现一致）
- [ ] logcat 包含 `HCPP not supported: API level < 34` 或类似信息
- [ ] 无崩溃、无 UI 错乱

#### 5. logcat 实时监控

```bash
# 启动应用前，在终端执行
adb logcat | grep -i "hcpp\|platform view"

# 预期输出（API 34 Vulkan 设备）：
# Using HCPP platform view rendering strategy

# 预期输出（API 33 设备）：
# HCPP not supported: API level < 34

# 预期输出（Vulkan 不可用）：
# HCPP not supported: Vulkan backend unavailable
```

### 通过条件

- [ ] API 34+ Vulkan 设备所有测试项通过
- [ ] API 33 或 Vulkan 不可用设备自动回退且功能正常
- [ ] 无新增崩溃（对比启用前的崩溃率基线）
```

---

### 子任务 2: 生成 Manifest 配置与 PR 说明

```markdown
为启用 HCPP 生成 Manifest 变更与 PR 说明：

## 背景

[简述为何启用 HCPP，如：]
- WebView 滚动有撕裂问题，影响用户体验
- API 34+ 设备占比 65%，值得启用
- 已在 Pixel 7 验证，效果明显

## 要求

1. **Manifest 配置代码**：
   - 在 `android/app/src/main/AndroidManifest.xml` 加入 `EnableHcpp` meta-data
   - 位置：`<application>` 标签内

2. **PR 描述**（Markdown 格式）：
   - 变更背景与动机
   - 验证设备与测试结果表格
   - 自动回退机制说明（API 33、Vulkan 不可用）
   - 已知限制（复杂 overlay）
   - 回退方案（若出问题如何快速禁用）
   - 请审查清单（给 reviewer）

3. **命令验证**：
   - 如何在本地构建 release 包并安装到设备
   - 如何检查 logcat 确认 HCPP 生效
```

**示例输出**（AI 应返回）：

```markdown
## Manifest 配置

### 文件：`android/app/src/main/AndroidManifest.xml`

在 `<application>` 标签内加入以下配置：

\`\`\`xml
<application
    android:name="${applicationName}"
    android:icon="@mipmap/ic_launcher"
    android:label="YourAppName">
    
    <!-- ✅ 启用 HCPP（Flutter 3.44+ experimental） -->
    <meta-data
        android:name="io.flutter.embedding.android.EnableHcpp"
        android:value="true" />
    
    <activity
        android:name=".MainActivity"
        ...>
    </activity>
</application>
\`\`\`

---

## PR 说明

### 标题
启用 Android HCPP 平台视图合成策略

### 描述

#### 背景

应用在 API 34+ 设备上使用 `webview_flutter` 时，部分用户反馈快速滚动时 WebView 出现撕裂。经 DevTools Timeline 分析，确认瓶颈在 Platform View 合成路径（Hybrid composition 线程合并问题）。

Flutter 3.44+ 提供实验性 HCPP（Hybrid Composition++）策略，解决线程合并、滚动撕裂与输入延迟。

#### 变更内容

在 `AndroidManifest.xml` 加入 `io.flutter.embedding.android.EnableHcpp` meta-data。

#### 验证范围

| 设备 | API Level | Vulkan | 结果 |
|------|-----------|--------|------|
| Pixel 7 | 34 | ✅ | HCPP 启用，滚动流畅无撕裂，FPS 稳定 60 |
| Galaxy S21 | 33 | N/A | 自动回退 Hybrid composition，功能正常 |
| 低端机 | 34 | ❌ (OpenGLES) | 自动回退 Texture layer，功能正常 |

**详细测试**：
- ✅ 滚动：10 秒快速滑动，无撕裂，FPS ≥55
- ✅ 输入：WebView 表单输入 50 字符，响应流畅
- ✅ 无障碍：TalkBack 可正常聚焦所有元素
- ✅ 回归：API 33 及 Vulkan 不可用设备无功能异常

#### 自动回退机制

**设备不满足条件时会自动回退**，无需人工干预：
- **API 33 及以下** → 回退到 Hybrid composition（`webview_flutter` 默认）或 Texture layer
- **Impeller 无可用 Vulkan** → 回退到 OpenGLES 下的现有策略
- 用户无感知，应用功能正常

#### 已知限制

**复杂 overlay 叠加**（极少数场景）：
- Flutter canvas → Platform View → Overlay → Transparent Platform View 四层相交时，透明 Platform View 可能显示不正确
- 应用当前布局不涉及此场景
- 若未来出现，可调整布局或临时禁用 HCPP

#### 回退方案

若发现问题：
1. 移除 Manifest 的 `EnableHcpp` meta-data
2. 发 hotfix 版本（或 Shorebird patch，若原生未改则可补丁）

#### 参考

- 官方文档：https://docs.flutter.dev/platform-integration/android/platform-views
- Flutter 3.50 博客：https://flutter.dev/blog/whats-new-in-flutter-3-50
- 工作流：[workflows/android-hcpp-platform-views.md](../../workflows/android-hcpp-platform-views.md)

#### 请审查

- [ ] Manifest 配置是否正确
- [ ] 验证范围是否覆盖主要设备
- [ ] 回退方案是否可快速执行
- [ ] 是否需要在更多设备上测试

---

## 本地验证命令

### 构建 release 包

\`\`\`bash
# Android APK
flutter build apk --release

# 或 App Bundle（发布到 Google Play）
flutter build appbundle --release
\`\`\`

### 安装到设备

\`\`\`bash
# 安装 APK（API 34+ 设备）
adb install build/app/outputs/flutter-apk/app-release.apk
\`\`\`

### 检查 logcat

\`\`\`bash
# 启动应用后，在终端执行
adb logcat | grep -i hcpp

# 预期输出（API 34 Vulkan 设备）：
# Using HCPP platform view rendering strategy

# 若未出现，检查是否自动回退：
adb logcat | grep -i "hcpp\|platform view"
\`\`\`

### 验证自动回退（API 33 设备）

\`\`\`bash
# 在 API 33 设备上安装同一 APK
adb install build/app/outputs/flutter-apk/app-release.apk

# 检查 logcat
adb logcat | grep -i hcpp
# 预期：HCPP not supported: API level < 34

# 验证功能正常（无崩溃、UI 正确）
\`\`\`
```

---

## ✅ 验证步骤

AI 输出后，人工执行：

### 1. 验证清单可执行性

- [ ] 设备矩阵覆盖主要场景（API 34 Vulkan / API 33 / Vulkan 不可用）
- [ ] 每个测试步骤有具体操作与通过标准
- [ ] logcat 验证命令正确（`adb logcat | grep -i hcpp`）

### 2. Manifest 配置正确性

- [ ] meta-data 的 `name` 为 `io.flutter.embedding.android.EnableHcpp`
- [ ] `value` 为 `true`
- [ ] 位置在 `<application>` 标签内（不是 `<activity>`）

### 3. PR 说明完整性

- [ ] 包含背景、变更内容、验证范围、自动回退、已知限制、回退方案
- [ ] 验证表格列出具体设备、API level、测试结果
- [ ] 给出 reviewer 清晰的审查清单

### 4. 本地验证命令

- [ ] 构建命令正确（`flutter build apk --release`）
- [ ] 安装命令正确（`adb install ...`）
- [ ] logcat 命令正确，能捕获关键信息

---

## 🤔 常见问题

### Q1: AI 生成的 Manifest 配置位置错误（如放在 `<activity>` 内）？

**A**: 
- `EnableHcpp` meta-data 必须在 `<application>` 标签内，不是 `<activity>`。
- 手动调整位置，或提示 AI 重新生成。

### Q2: 验证清单没有覆盖自动回退场景？

**A**: 
- 追问 AI："请增加 API 33 设备的自动回退验证步骤"。
- 确保清单包含不满足条件设备的功能正常验证。

### Q3: PR 说明过于简单，reviewer 看不懂？

**A**: 
- 追问 AI："请详细说明 HCPP 是什么、为何启用、自动回退机制如何工作"。
- 或参考本提示词的示例输出，补充背景说明。

### Q4: logcat 命令在我的设备上没有输出？

**A**: 
- 检查过滤条件是否过严：试用 `adb logcat | grep -i "platform view"` 扩大范围。
- 确认应用已启动并正在使用 Platform View。
- 若仍无输出，可能日志级别过滤，试用 `adb logcat -v brief` 查看完整日志。

---

## 🔗 相关资源

- 工作流：[workflows/android-hcpp-platform-views.md](../../workflows/android-hcpp-platform-views.md)
- 配套提示词：[prompts/platform-views/audit-platform-view-usage.md](audit-platform-view-usage.md)
- 官方文档：[Flutter Platform Views](https://docs.flutter.dev/platform-integration/android/platform-views)

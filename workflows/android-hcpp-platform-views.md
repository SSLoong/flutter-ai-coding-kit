# Android HCPP 平台视图启用与验证工作流

**启用 Hybrid Composition++（HCPP）合成策略、验证效果与自动回退**

> 作者：Loong (SSLoong) | 日期：2026-12-04

本文对齐 **Flutter Platform Views 官方文档**（从 Flutter 3.44 起 HCPP 可用，当前为 experimental / opt-in）与 **Flutter 3.50 博客**（2026-11-11）。HCPP 自 3.49.0-0.1.pre 起在 beta 默认开启，未来稳定版将成为默认。

---

## 📋 背景

Flutter 在 Android 上嵌入原生 View（如 `webview_flutter`、Google Maps、广告 SDK、视频播放器）时，有多种合成策略：

1. **Texture layer**（默认 / `AndroidView`）：Flutter 内容与原生 View 通过纹理合成，性能较好但某些场景有输入延迟或无障碍问题。
2. **Hybrid composition**（`PlatformViewLink` + `AndroidViewSurface`）：Flutter 与原生 View 在同一 Surface 上合成，兼容性好但在某些设备上会遇到线程合并导致的帧率下降、滚动撕裂与文本输入异常。
3. **Hybrid Composition++（HCPP）**（Experimental，Flutter 3.44+）：改进的 Hybrid composition，解决了线程合并、滚动撕裂与输入问题，但需要 **Android API 34+** 和 **Impeller Vulkan 后端**。

**HCPP 的核心价值**：
- 避免旧 Hybrid composition 的线程合并问题（FPS 下降）
- 消除滚动时 Platform View 的撕裂
- 改善文本输入响应
- 保持无障碍与 SurfaceView 的良好支持

**设备不满足条件时会自动回退**：HCPP 要求设备运行 Android API 34+ 且 Impeller 能用 Vulkan 后端。若设备不满足（如 API 33、或 Vulkan 不可用导致 Impeller 回退 OpenGLES），应用会自动回退到已配置的现有平台视图策略（Texture layer 或 Hybrid composition），无需人工干预。

**AI 在此工作流中能帮你**：审计项目使用的 Platform View、判断当前合成路径、生成验证清单、起草 Manifest 变更。但**真机验证与 logcat 分析必须人工完成**，AI 无法替代实际设备测试。

---

## 🎯 目标

- ✅ 判断项目是否使用 Android Platform View，以及当前合成模式
- ✅ 在符合条件的设备上启用 HCPP 并验证效果（滚动流畅度、文本输入、无障碍）
- ✅ 通过 logcat 或实际表现确认走了 HCPP，还是自动回退
- ✅ 为 release 写入 Manifest 配置
- ✅ 理解 HCPP 与其他性能问题、桌面 Impeller 回退的区别
- ✅ 记录已知限制（复杂 overlay 叠加）与回退策略

---

## 🔧 适用场景与决策表

### 场景适用度

| 场景 | 适合度 | 说明 |
|------|--------|------|
| 使用 `webview_flutter`、Google Maps 等插件 | ⭐⭐⭐⭐⭐ | 这些插件嵌入原生 Android View |
| Platform View 滚动时出现撕裂或卡顿 | ⭐⭐⭐⭐⭐ | HCPP 的核心修复场景 |
| Platform View 内文本输入响应慢 | ⭐⭐⭐⭐ | HCPP 改进了输入路径 |
| SurfaceView 与无障碍兼容性问题 | ⭐⭐⭐⭐ | HCPP 保持 Hybrid composition 的兼容性优势 |
| 使用 Platform View 的 API 33 及以下设备 | ⭐ | HCPP 要求 API 34+，不满足会自动回退 |
| 纯 Dart/Widget 卡顿（未用 Platform View） | ⭐ | 应走 [performance-timeline.md](performance-timeline.md)，不是本工作流 |

### 该启用 HCPP 还是保持现状？

```
你的项目：
├─ 是否使用 Platform View（AndroidView / PlatformViewLink / 插件如 webview_flutter）？
│  └─ 否 → 本工作流不适用，无需操作
│
├─ 目标设备是否包含 Android API 34+ 机型？
│  └─ 否 → HCPP 不会生效，自动回退到现有策略
│
├─ 是否已在 Timeline 中排除过度 rebuild、未虚拟化列表等纯 Dart 层问题？
│  └─ 否 → 先走 performance-timeline.md，确认瓶颈在 Platform View 合成路径
│
└─ 是否在滚动、输入或 FPS 上遇到 Platform View 相关问题？
   └─ 是 → 可尝试启用 HCPP 验证效果
```

**与其他工作流的区别**：

| 工作流 | 适用场景 | 与本工作流的关系 |
|--------|----------|------------------|
| [performance-timeline.md](performance-timeline.md) | Dart/Widget 层卡顿、过度 rebuild、列表未虚拟化 | **先用 Timeline 排除应用代码问题**，确认瓶颈在 Platform View 合成路径后再走本流程 |
| PR #28 Impeller 桌面回退 | 桌面（macOS/Windows/Linux）默认 Impeller 保真度与临时 `--no-enable-impeller` | HCPP 要求 **Android Impeller Vulkan 后端**，不涉及桌面渲染器选型 |
| PR #25 AGP 9 / Kotlin 迁移 | Android 构建工具链升级 | 仅构建工具，不涉及平台视图合成 |

**设备要求与自动回退机制**：
- **必须同时满足**：Android API 34+ **且** Impeller 的 Vulkan 后端可用。
- **自动回退**：若设备不满足要求（如 API 33、或 Impeller 因 Vulkan 不可用而回退 OpenGLES），应用会自动回退到已配置的现有平台视图策略（通常是 Texture layer 或 Hybrid composition），无需人工干预，不会崩溃或显示异常。
- **Impeller 的 Vulkan vs OpenGLES**：Impeller 在 Android 上会尝试 Vulkan，若不可用（驱动/设备不支持）会回退 OpenGLES。HCPP 仅在 Vulkan 后端可用，OpenGLES 回退时 HCPP 不可用，应用走现有策略。

---

## 🚀 完整流程

### Step 0: 前置条件（⚠️ 必读）

**开始前确认**：

1. **项目是否使用 Platform View**：
   - 直接使用 `AndroidView`、`PlatformViewLink`、`AndroidViewSurface`
   - 或使用插件如 `webview_flutter`、`google_maps_flutter`、`camera`、广告 SDK 等
   - 若未使用，本工作流不适用

2. **测试设备要求**：
   - 至少一台 **Android API 34+** 的真机或模拟器（如 Pixel 7 / Android 14+）
   - Impeller 需能用 Vulkan 后端（大部分现代设备满足，模拟器可能需配置）

3. **已排除纯 Dart 层问题**：
   - 若卡顿/掉帧未定位到 Platform View，先走 [performance-timeline.md](performance-timeline.md)
   - 用 DevTools Timeline 确认瓶颈在 Platform View 合成路径（Raster 线程异常或滚动时 Platform View 撕裂）

**检查清单**：
- [ ] 项目使用 Platform View 或相关插件
- [ ] 有 API 34+ 测试设备（真机或模拟器）
- [ ] 已用 Timeline 排除过度 rebuild、未虚拟化列表等应用层问题

---

### Step 1: 审计项目的 Platform View 用法

**AI 提示词**（可复制，提示词模板见 [prompts/platform-views/audit-platform-view-usage.md](../prompts/platform-views/audit-platform-view-usage.md)）：

```markdown
审计我的 Flutter 项目中 Android Platform View 的用法：

1. 搜索以下关键字：
   - `AndroidView`
   - `PlatformViewLink`
   - `AndroidViewSurface`
   - 常见插件：`webview_flutter`、`google_maps_flutter`、`camera`、`video_player`

2. 列出所有使用 Platform View 的位置（文件路径 + 代码片段）

3. 判断当前合成模式：
   - `AndroidView` → Texture layer（默认）
   - `PlatformViewLink` + `AndroidViewSurface` → Hybrid composition
   - 插件（需查其实现）

4. 给出是否值得启用 HCPP 的建议（基于使用频率、是否有已知问题）
```

**输出示例**（AI 应返回）：

```markdown
## Platform View 使用清单

### 1. WebView（lib/screens/web_view_screen.dart）

\`\`\`dart
import 'package:webview_flutter/webview_flutter.dart';

Widget build(BuildContext context) {
  return WebViewWidget(
    controller: _controller,
  );
}
\`\`\`

- **当前模式**：webview_flutter 4.0+ 默认使用 Hybrid composition（`AndroidViewSurface`）
- **已知问题**：滚动时 WebView 偶尔出现撕裂

### 2. Google Maps（lib/screens/map_screen.dart）

- **当前模式**：google_maps_flutter 默认 Texture layer
- **表现**：正常，无明显问题

## 建议

**WebView 场景**建议启用 HCPP：
- 频繁使用且有滚动撕裂问题
- API 34+ 设备占比 >60%（查 Firebase Analytics 或 Google Play Console）
- HCPP 可改善体验，不满足条件的设备自动回退
```

**人工确认**：
- [ ] 已识别所有 Platform View 使用位置
- [ ] 已知当前合成模式（Texture layer / Hybrid composition）
- [ ] 已明确是否有滚动撕裂、输入延迟等问题

---

### Step 2: 在本地测试设备启用 HCPP（开发验证）

**人工操作**（在 API 34+ 设备/模拟器上）：

```bash
cd your_flutter_project

# 方式一：临时启用（仅本次运行）
flutter run --enable-hcpp

# 方式二：测试环境验证
flutter test --enable-hcpp
```

**注意**：
- `--enable-hcpp` flag **不能传给 `flutter build`**（官方文档明确说明）。
- 此 flag 仅用于开发验证，release 构建需通过 Manifest 配置（见 Step 4）。

**启动后检查 logcat**（验证是否实际启用）：

```bash
# 在另一终端运行（连接同一设备）
adb logcat | grep -i "hcpp\|platform view"

# 预期输出（若成功启用）：
# Using HCPP platform view rendering strategy

# 若未出现或看到回退信息：
# HCPP not supported on this device, falling back to [Hybrid composition / Texture layer]
```

**验证清单**：

在应用内执行以下操作，对比启用前后的表现：

1. **滚动流畅度**：
   - 场景：快速滚动包含 Platform View 的列表或页面
   - 观察：是否消除了撕裂、卡顿
   - 对比：与 `flutter run`（未加 flag）的表现

2. **文本输入**：
   - 场景：在 Platform View 内的输入框（如 WebView 表单）输入文字
   - 观察：输入响应是否更流畅、光标是否跟手

3. **无障碍**：
   - 启用 TalkBack（Android 无障碍服务）
   - 确认 Platform View 内的元素可聚焦、可操作

4. **SurfaceView 兼容性**（若使用）：
   - 若插件使用 SurfaceView（如视频播放器），确认显示正常

**记录**：
```
设备：Pixel 7 / Android 14
启用前：WebView 滚动时有轻微撕裂，FPS ~50
启用后：滚动流畅，FPS 稳定 60，无撕裂
logcat：看到 "Using HCPP platform view rendering strategy"
结论：✅ HCPP 生效且改善明显
```

**常见情况**：

| logcat 输出 | 原因 | 处理 |
|-------------|------|------|
| `Using HCPP platform view rendering strategy` | 设备满足条件，HCPP 已启用 | ✅ 继续验证效果 |
| `HCPP not supported: API level < 34` | 设备 API 33 及以下 | 自动回退，无需操作；仅在 API 34+ 设备启用 |
| `HCPP not supported: Vulkan backend unavailable` | Impeller 回退到 OpenGLES | 自动回退，无需操作；HCPP 要求 Vulkan |
| 无相关输出 | 可能未正确传 flag 或日志被过滤 | 重新运行 `flutter run --enable-hcpp`，检查 logcat 过滤条件 |

---

### Step 3: AI 生成验证清单与已知限制说明

**AI 提示词**（可复制）：

```markdown
我准备在生产环境为 Android Platform View 启用 HCPP。请生成：

1. **最终验证清单**（QA 团队执行）：
   - 包含滚动、输入、无障碍、不同 API level 设备的具体测试步骤
   - 每项测试的通过标准（如"滚动 10 秒无撕裂"、"TalkBack 可聚焦所有元素"）

2. **已知限制说明**（给团队和用户的文档）：
   - 官方文档提到的复杂 overlay 叠加限制（Flutter canvas → Platform View → Overlay → Transparent Platform View 四层相交时，透明 Platform View 可能显示不正确）
   - 自动回退场景（API 33、Vulkan 不可用）
   - 对用户的影响（大部分场景无感知，特定复杂布局可能需调整）

3. **回退策略**（发现问题时的降级方案）：
   - 如何快速禁用 HCPP（移除 Manifest 配置）
   - 是否需要发 hotfix 或等下次版本
```

**AI 应返回**（示例）：

```markdown
## 最终验证清单（QA 执行）

### 设备矩阵

| 设备/API Level | 预期行为 | 验证项 |
|----------------|----------|--------|
| Pixel 7 / API 34 (Vulkan) | HCPP 启用 | 滚动、输入、无障碍 |
| Galaxy S21 / API 33 | 自动回退 Hybrid composition | 功能正常，无回归 |
| 低端机 / API 34 (OpenGLES) | 自动回退 Texture layer | 功能正常，无回归 |

### 测试步骤

#### 1. 滚动流畅度（API 34+ Vulkan 设备）
- 打开包含 WebView 的页面
- 快速上下滑动 10 秒
- **通过标准**：无撕裂、无掉帧（DevTools 显示 FPS ≥55）

#### 2. 文本输入（API 34+ Vulkan 设备）
- 在 WebView 表单中输入 50 个字符
- **通过标准**：输入响应流畅，光标跟手，无延迟 >100ms

#### 3. 无障碍（API 34+ Vulkan 设备）
- 启用 TalkBack
- 用 D-pad 或手势导航到 Platform View 内的元素
- **通过标准**：所有按钮、输入框可聚焦，TalkBack 朗读正确

#### 4. 回退验证（API 33 设备）
- 在 API 33 设备上运行同样场景
- **通过标准**：功能无异常，与之前版本表现一致（无 HCPP 加持，但也无回归）

#### 5. 复杂 overlay 场景（若适用）
- 若应用有 Flutter canvas → Platform View → Overlay → Transparent Platform View 的四层相交布局
- **通过标准**：透明 Platform View 显示正常，或已调整布局避开此限制

---

## 已知限制

### 1. 复杂 overlay 叠加
- **场景**：Flutter canvas、Platform View、Overlay、Transparent Platform View 四层相交
- **问题**：透明 Platform View 可能显示不正确
- **影响**：极少数复杂布局场景，大部分应用不涉及
- **解决**：调整布局避免四层相交，或等待官方后续修复

### 2. 自动回退条件
- **API 33 及以下**：HCPP 不可用，回退到现有策略（Hybrid composition / Texture layer）
- **Vulkan 不可用**：Impeller 回退 OpenGLES 时，HCPP 不可用
- **影响**：用户无感知，应用功能正常，仅无 HCPP 改善

---

## 回退策略

### 若发现问题（如透明 Platform View 显示异常）

#### 方案一：快速禁用 HCPP
1. 移除 `AndroidManifest.xml` 的 `EnableHcpp` meta-data
2. 发 hotfix 版本（或用 Shorebird patch，若原生未改则可补丁）

#### 方案二：调整布局
- 避免四层相交的复杂 overlay
- 用 `Opacity` 或 `ColorFiltered` 替代透明 Platform View

#### 方案三：等待官方修复
- 在 Flutter GitHub 提 issue，附现场截图与布局代码
- 关注后续版本 release notes
```

**检查清单**：
- [ ] 验证清单覆盖多种设备/API level
- [ ] 已知限制说明清晰，团队理解影响
- [ ] 回退策略可快速执行（无需等商店审核）

---

### Step 4: 为 Release 构建配置 Manifest（生产启用）

**人工操作**：

编辑 `android/app/src/main/AndroidManifest.xml`，在 `<application>` 标签内加入：

```xml
<application
    android:name="${applicationName}"
    android:icon="@mipmap/ic_launcher"
    android:label="your_app_name">
    
    <!-- ✅ 启用 HCPP（Flutter 3.44+ experimental） -->
    <meta-data
        android:name="io.flutter.embedding.android.EnableHcpp"
        android:value="true" />
    
    <activity
        android:name=".MainActivity"
        ...>
    </activity>
</application>
```

**AI 提示词**（生成 PR 说明）：

```markdown
为以下 Manifest 变更生成 PR 描述：

## 变更

在 AndroidManifest.xml 加入 `io.flutter.embedding.android.EnableHcpp` meta-data。

## 要求

1. 说明为何启用 HCPP（解决 WebView 滚动撕裂等问题）
2. 列出验证过的设备与 API level
3. 说明自动回退机制（API 33 及以下、Vulkan 不可用时回退）
4. 附已知限制（复杂 overlay）
5. 给出回退方案（若出问题如何快速禁用）
```

**AI 应返回**（示例 PR 描述）：

```markdown
## 启用 Android HCPP 平台视图合成策略

### 背景

应用在 API 34+ 设备上使用 `webview_flutter` 时，部分用户反馈快速滚动时 WebView 出现撕裂。经 DevTools Timeline 分析，确认瓶颈在 Platform View 合成路径（Hybrid composition 线程合并问题）。

Flutter 3.44+ 提供实验性 HCPP（Hybrid Composition++）策略，解决线程合并、滚动撕裂与输入延迟。

### 变更内容

在 `AndroidManifest.xml` 加入：

\`\`\`xml
<meta-data
    android:name="io.flutter.embedding.android.EnableHcpp"
    android:value="true" />
\`\`\`

### 验证范围

| 设备 | API Level | Vulkan | 结果 |
|------|-----------|--------|------|
| Pixel 7 | 34 | ✅ | HCPP 启用，滚动流畅无撕裂 |
| Galaxy S21 | 33 | N/A | 自动回退 Hybrid composition，功能正常 |
| 低端机 | 34 | ❌ (OpenGLES) | 自动回退 Texture layer，功能正常 |

- **滚动测试**：10 秒快速滑动，无撕裂，FPS 稳定 60
- **输入测试**：WebView 表单输入流畅，无延迟
- **无障碍测试**：TalkBack 可正常聚焦所有元素
- **回归测试**：API 33 及 Vulkan 不可用设备无功能异常

### 自动回退机制

**设备不满足条件时会自动回退**，无需人工干预：
- API 33 及以下 → 回退到 Hybrid composition（`webview_flutter` 默认）或 Texture layer
- Impeller 无可用 Vulkan → 回退到 OpenGLES 下的现有策略
- 用户无感知，应用功能正常

### 已知限制

**复杂 overlay 叠加**（极少数场景）：
- Flutter canvas → Platform View → Overlay → Transparent Platform View 四层相交时，透明 Platform View 可能显示不正确
- 应用当前布局不涉及此场景
- 若未来出现，可调整布局或临时禁用 HCPP

### 回退方案

若发现问题：
1. 移除 Manifest 的 `EnableHcpp` meta-data
2. 发 hotfix 版本（或 Shorebird patch，原生文件改动需走商店）

### 参考

- 官方文档：https://docs.flutter.dev/platform-integration/android/platform-views
- Flutter 3.50 博客：https://flutter.dev/blog/whats-new-in-flutter-3-50

### 请审查

- [ ] Manifest 变更是否正确
- [ ] 验证范围是否覆盖主要设备
- [ ] 回退方案是否可快速执行
```

**构建与验证**：

```bash
# 构建 release 包
flutter build apk --release  # 或 flutter build appbundle --release

# 安装到 API 34+ 设备
adb install build/app/outputs/flutter-apk/app-release.apk

# 检查 logcat
adb logcat | grep -i hcpp
# 预期：Using HCPP platform view rendering strategy

# 在 API 33 设备上安装，确认自动回退且无问题
```

**检查清单**：
- [ ] Manifest 配置正确（`io.flutter.embedding.android.EnableHcpp`）
- [ ] Release 包在 API 34+ 设备启用 HCPP（logcat 确认）
- [ ] Release 包在 API 33 或 Vulkan 不可用设备自动回退且功能正常
- [ ] PR 说明清晰，审查者理解变更与风险

---

### Step 5: 监控与迭代（上线后）

**人工操作**：

1. **接入崩溃监控**（Firebase Crashlytics / Sentry）：
   - 关注新版本上线后的崩溃率
   - 筛选 Platform View 相关堆栈（如 `AndroidViewSurface`、`PlatformView`）

2. **用户反馈**：
   - 收集关于滚动、输入的反馈
   - 对比启用前后的 1-star 评论占比

3. **性能指标**（若有埋点）：
   - 对比 API 34+ 设备的平均 FPS
   - 对比 Platform View 页面的留存率

**若发现问题**：
- 快速回退：移除 Manifest 配置，发 hotfix
- 分析原因：复现问题设备的 logcat、布局代码
- 提交 Flutter issue：附现场信息与最小复现代码

**AI 提示词**（分析监控数据）：

```markdown
对比启用 HCPP 前后的关键指标：

## 崩溃率
- 启用前（v1.0.0）：0.05%
- 启用后（v1.1.0）：0.06%

## 用户反馈（提及 "卡顿" / "滚动"）
- 启用前：12 条负面
- 启用后：5 条负面

## FPS（API 34+ 设备，Platform View 页面）
- 启用前：平均 54 FPS
- 启用后：平均 59 FPS

请分析：
1. HCPP 是否改善了用户体验？
2. 崩溃率微增是否在统计误差范围？
3. 是否建议继续保持 HCPP，还是需回退？
```

---

## 🎨 进阶场景

### 与 Flavor 多环境配合

**背景**：项目有 dev / staging / prod 三个 flavor（见 [workflows/flavor-multi-env.md](flavor-multi-env.md)），希望仅在 prod 启用 HCPP，dev/staging 保持默认以便调试。

**方案**：用不同的 Manifest 文件：

```
android/app/src/
  main/AndroidManifest.xml          # 公共配置
  dev/AndroidManifest.xml           # dev flavor 不加 EnableHcpp
  staging/AndroidManifest.xml       # staging 不加
  prod/AndroidManifest.xml          # prod 加入 EnableHcpp
```

**prod/AndroidManifest.xml**：

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <application>
        <meta-data
            android:name="io.flutter.embedding.android.EnableHcpp"
            android:value="true" />
    </application>
</manifest>
```

**构建命令**：

```bash
# dev：不启用 HCPP
flutter run --flavor dev --target lib/main_dev.dart

# prod：启用 HCPP
flutter run --flavor prod --target lib/main_prod.dart
flutter build apk --release --flavor prod --target lib/main_prod.dart
```

**检查清单**：
- [ ] 每个 flavor 的 Manifest 配置正确
- [ ] dev/staging 未加 `EnableHcpp`（便于调试）
- [ ] prod 加入 `EnableHcpp`（生产优化）

---

### 与 Timeline 性能分析结合

**工作流**：先用 Timeline 排除应用层问题，再启用 HCPP 验证效果。

**步骤**：

1. **Timeline 诊断**（见 [performance-timeline.md](performance-timeline.md)）：
   - 在 profile 模式采集 Timeline
   - 确认卡顿帧是否出现在 Platform View 滚动场景
   - 若 UI 线程 Build 耗时长（如过度 rebuild、未虚拟化列表），先修复应用代码

2. **启用 HCPP 验证**（本工作流）：
   - 应用代码优化后，若 Platform View 滚动仍有撕裂
   - 在 API 34+ 设备启用 HCPP，重测 Timeline
   - 对比 Raster 线程耗时与滚动流畅度

**AI 提示词**（综合分析）：

```markdown
## Timeline 数据

### 优化前（未启用 HCPP）
- Frame #123（卡顿帧）：
  - Total: 45ms
  - UI thread: 12ms（正常）
  - Raster thread: 33ms（瓶颈）
  - 场景：WebView 滚动

### 应用代码优化后（仍未启用 HCPP）
- Frame #145：
  - Total: 20ms
  - UI thread: 10ms
  - Raster thread: 10ms
  - 仍有轻微撕裂

### 启用 HCPP 后
- Frame #167：
  - Total: 14ms
  - UI thread: 9ms
  - Raster thread: 5ms
  - 无撕裂

请分析：
1. 应用代码优化带来的改善（45ms → 20ms）
2. HCPP 进一步改善的原因（20ms → 14ms，消除撕裂）
3. 是否建议同时保留两项优化？
```

**交叉引用**：
- [workflows/performance-timeline.md](performance-timeline.md)：先排除过度 rebuild、未虚拟化列表
- 本工作流：确认瓶颈在 Platform View 合成路径后再启用 HCPP

---

### 在 CI/CD 中自动验证

**目标**：PR 合并前自动在 API 34 模拟器验证 HCPP 是否生效。

**GitHub Actions 示例**（`.github/workflows/test-hcpp.yml`）：

```yaml
name: Test HCPP on API 34

on:
  pull_request:
    branches: [ main ]

jobs:
  test-hcpp:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Flutter
        uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.50.1'
      
      - name: Setup Android SDK
        uses: android-actions/setup-android@v2
      
      - name: Create AVD (API 34)
        run: |
          echo "y" | $ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager --install "system-images;android-34;google_apis;x86_64"
          echo "no" | $ANDROID_HOME/cmdline-tools/latest/bin/avdmanager create avd \
            -n test_avd \
            -k "system-images;android-34;google_apis;x86_64" \
            --force
      
      - name: Start emulator
        run: |
          $ANDROID_HOME/emulator/emulator -avd test_avd -no-window -gpu swiftshader_indirect -no-snapshot -noaudio -no-boot-anim &
          adb wait-for-device
          adb shell input keyevent 82  # 解锁
      
      - name: Run with HCPP flag
        run: |
          flutter run --enable-hcpp -d emulator-5554 &
          sleep 30  # 等待启动
      
      - name: Check logcat for HCPP
        run: |
          adb logcat -d | grep -i "Using HCPP platform view rendering strategy"
          if [ $? -eq 0 ]; then
            echo "✅ HCPP enabled"
          else
            echo "❌ HCPP not found in logcat"
            exit 1
          fi
```

**注意**：
- CI 模拟器需配置 Vulkan 或硬件加速（`-gpu swiftshader_indirect`）
- 若模拟器不支持 Vulkan，会自动回退，CI 应检测回退信息而非失败

---

## ✅ 验证清单

完成工作流后确认：

- [ ] 已审计项目的 Platform View 使用（文件位置、当前合成模式）
- [ ] 在 API 34+ 设备上用 `flutter run --enable-hcpp` 验证效果
- [ ] 通过 logcat 确认 HCPP 是否启用（或自动回退）
- [ ] 验证滚动流畅度、文本输入、无障碍功能正常
- [ ] 在 API 33 或 Vulkan 不可用设备验证自动回退且无问题
- [ ] 为 release 在 `AndroidManifest.xml` 加入 `EnableHcpp` meta-data
- [ ] Release 包在多种设备上测试无回归
- [ ] 理解已知限制（复杂 overlay）与回退策略
- [ ] 上线后监控崩溃率与用户反馈

---

## 🤔 FAQ

### Q1: HCPP 现在是默认还是需要 opt-in？

**A**: 
- **当前（2026-12）**：在 Flutter 稳定版（如 3.50）仍是 **experimental / opt-in**，需手动启用（`--enable-hcpp` 或 Manifest）。
- **beta（3.49.0-0.1.pre+）**：Flutter 3.50 博客写明 HCPP 在 beta 默认开启。
- **未来稳定版**：官方计划在未来稳定版成为默认（具体版本未明确）。

**当前建议**：在生产环境仍需手动启用（Manifest 配置），不要假定已默认开启。

---

### Q2: 能否在 API 33 设备上使用 HCPP？

**A**: ❌ 不能。
- HCPP **要求 Android API 34+**（官方文档明确说明）。
- API 33 及以下设备会**自动回退**到现有平台视图策略（Texture layer 或 Hybrid composition），无需人工干预。
- 应用功能正常，仅无 HCPP 改善。

---

### Q3: Impeller 回退 OpenGLES 时 HCPP 会怎样？

**A**: 
- HCPP **要求 Impeller 的 Vulkan 后端**。
- 若设备不支持 Vulkan（驱动/硬件限制），Impeller 会回退 OpenGLES，此时 HCPP **不可用**。
- 应用会**自动回退**到现有平台视图策略，功能正常。

**如何判断**：logcat 会显示 `HCPP not supported: Vulkan backend unavailable`（或类似信息）。

---

### Q4: `flutter build` 能否传 `--enable-hcpp`？

**A**: ❌ 不能。
- 官方文档明确：`--enable-hcpp` flag 仅用于 `flutter run` / `flutter test`，**不能传给 `flutter build`**。
- Release 构建必须通过 **Manifest 配置**（见 Step 4）。

---

### Q5: HCPP 和桌面 Impeller 回退（PR #28）有什么区别？

**A**: 完全不同的场景：

| 对比项 | HCPP（本工作流） | 桌面 Impeller 回退（PR #28） |
|--------|------------------|------------------------------|
| 平台 | Android | macOS / Windows / Linux |
| 对象 | Platform View 合成策略 | 桌面默认渲染器（Impeller vs Skia） |
| 触发条件 | API 34+ 且 Vulkan | Flutter 3.47+ 桌面默认 Impeller |
| 回退机制 | 自动回退到 Hybrid composition / Texture layer | 临时 `--no-enable-impeller` |
| 目的 | 解决滚动撕裂、输入延迟 | 解决桌面 Impeller 保真度问题 |

**不要混淆**：HCPP 要求 **Android Impeller Vulkan**，不涉及桌面渲染器选型。

---

### Q6: Flutter 3.50 博客提到 `flutter config --enable-hcpp`，该用吗？

**A**: 
- **博客描述**：3.50 博客写 `flutter config --enable-hcpp` 可在受支持的设备上全局启用。
- **文档页未提及**：官方 Platform Views 文档页**未写**此命令，仅写 `flutter run --enable-hcpp` 和 Manifest。
- **建议**：
  - 本地测试用 `flutter run --enable-hcpp`（已验证）
  - Release 用 Manifest 配置（已验证）
  - `flutter config --enable-hcpp` 未充分核对，不作为正式启用方式
  - 若需使用，先在本机执行 `flutter config -h` 核对是否支持

**博客的 logcat 关键字可用**：`Using HCPP platform view rendering strategy` 是有效的验证线索。

---

### Q7: 已知的复杂 overlay 限制具体是什么？

**A**: 
- **场景**：Flutter canvas → Platform View → Overlay → Transparent Platform View **四层相交**时。
- **问题**：最上层的 Transparent Platform View 可能显示不正确（如黑块、无内容）。
- **影响**：极少数复杂布局场景，大部分应用不涉及。
- **解决**：
  - 调整布局避免四层相交
  - 用 `Opacity` Widget 或 `ColorFiltered` 替代透明 Platform View
  - 或等待官方后续修复

---

### Q8: HCPP 和纯 Dart/Widget 卡顿怎么区分？

**A**: 

| 类型 | 表现 | 工作流 |
|------|------|--------|
| **纯 Dart/Widget 卡顿** | Timeline 显示 UI 线程 Build 耗时长、过度 rebuild、未虚拟化列表 | [performance-timeline.md](performance-timeline.md) |
| **Platform View 合成卡顿** | Timeline 显示 Raster 线程异常、或滚动时 Platform View 撕裂、输入延迟 | 本工作流（启用 HCPP） |

**先后顺序**：
1. 先用 Timeline 排除应用代码问题
2. 确认瓶颈在 Platform View 合成路径后再启用 HCPP

---

### Q9: HCPP 对性能有负面影响吗？

**A**: 
- **正面**：解决线程合并、滚动撕裂、输入延迟（官方设计目标）。
- **无明显负面**：官方未提及性能下降。
- **设备要求**：要求 API 34+ 和 Vulkan，满足条件的设备通常性能较好。

**建议**：在真机上对比 Timeline，确认帧耗时无明显增加。

---

### Q10: 能否在 Shorebird patch 中启用 HCPP？

**A**: ❌ 不能。
- 启用 HCPP 需修改 `AndroidManifest.xml`（原生文件）。
- Shorebird patch **不能修改原生代码或资产**（见 [workflows/shorebird-code-push.md](shorebird-code-push.md)）。
- 必须发新 release（`shorebird release`）并提交商店。

---

## 💡 最佳实践

1. **先用 Timeline 排除应用层问题**
   - 过度 rebuild、未虚拟化列表等纯 Dart 问题优先修复
   - 确认瓶颈在 Platform View 合成路径后再启用 HCPP

2. **在 API 34+ 真机验证**
   - 模拟器可能不支持 Vulkan，真机测试更可靠
   - 覆盖主流机型（如 Pixel、Galaxy）

3. **监控自动回退情况**
   - logcat 记录回退原因（API 33、Vulkan 不可用）
   - 确认回退后功能无异常

4. **分阶段上线**
   - 先在 beta track 或内部测试组验证
   - 监控崩溃率与用户反馈 1-2 周后全量

5. **记录复杂 overlay 场景**
   - 若应用有四层相交布局，提前测试透明 Platform View 显示
   - 或调整布局避开此限制

6. **配合 Flavor 管理**
   - dev/staging 保持默认（便于调试）
   - prod 启用 HCPP（生产优化）

7. **在 CI 中自动验证**
   - PR 合并前在 API 34 模拟器检查 logcat
   - 确保 Manifest 配置不会被误删

8. **不要混淆 HCPP 与桌面 Impeller**
   - HCPP 是 Android Platform View 合成策略
   - 桌面 Impeller 是渲染器选型（macOS/Windows/Linux）
   - 两者无关，不要交叉引用错误

9. **理解 opt-in 状态**
   - 当前（2026-12）仍需手动启用（Manifest 配置）
   - 不要假定已默认开启，直到官方明确声明

10. **准备快速回退方案**
    - 若出现问题，移除 Manifest 配置发 hotfix
    - 记录问题现场（logcat、布局代码）提交 Flutter issue

---

## 🔗 相关资源

### 本仓库资源

- 提示词模板：
  - [prompts/platform-views/audit-platform-view-usage.md](../prompts/platform-views/audit-platform-view-usage.md) — 审计 Platform View 用法与当前合成路径
  - [prompts/platform-views/enable-and-verify-hcpp.md](../prompts/platform-views/enable-and-verify-hcpp.md) — 按官方方式启用、验证与回退
- 交叉工作流：
  - [workflows/performance-timeline.md](performance-timeline.md) — 先排除纯 Dart/Widget 卡顿
  - [workflows/flavor-multi-env.md](flavor-multi-env.md) — 配合 Flavor 在不同环境启用
  - [workflows/shorebird-code-push.md](shorebird-code-push.md) — Manifest 变更不可补丁，需发 release

### Flutter 官方文档

- **Platform Views 官方文档**（启用方式权威来源）：[https://docs.flutter.dev/platform-integration/android/platform-views](https://docs.flutter.dev/platform-integration/android/platform-views)
- **Flutter 3.50 博客**（2026-11-11）：[https://flutter.dev/blog/whats-new-in-flutter-3-50](https://flutter.dev/blog/whats-new-in-flutter-3-50)
- **Flutter 3.44 博客**（HCPP 引入背景）：[https://flutter.dev/blog/whats-new-in-flutter-3-44](https://flutter.dev/blog/whats-new-in-flutter-3-44)
- **Platform Views 性能最佳实践**：[https://docs.flutter.dev/perf/best-practices#platform-views](https://docs.flutter.dev/perf/best-practices#platform-views)

---

**让 Platform View 更流畅 🚀**

# Impeller 桌面默认渲染器验证与临时回退工作流

**验证 Flutter 3.47+ 桌面平台 Impeller 默认渲染器并在必要时临时回退**

> 作者：Loong (SSLoong) | 日期：2026-12-03

---

## 📋 背景

Flutter 3.47（2026-08-12 发布，官方博客：[What's new in Flutter 3.47](https://flutter.dev/blog/whats-new-in-flutter-3-47)）将 Impeller 设为 **macOS、Windows、Linux 的默认渲染器**，取代 Skia。

**Impeller 是什么**：Flutter 的新一代渲染引擎，在 engine build time 预编译一套更小、更简单的 shader 集合，避免运行时首次动画时的 shader compilation jank（着色器编译卡顿），从第一帧起就能提供流畅的过渡效果。详见[官方文档](https://docs.flutter.dev/perf/impeller)。

**为什么需要本工作流**：
- **与 `performance-timeline.md` 的区别**：[性能 Timeline 分析工作流](./performance-timeline.md)讲的是用 DevTools Performance/Timeline 解读 UI/Raster 卡顿并改 Dart/Widget 代码（如过度 rebuild、列表未虚拟化）。它**不涉及**渲染器选型、升级后默认引擎变化、分平台临时回退或向 Flutter 团队提单。
- **桌面平台的特殊性**：iOS（3.27 起默认 Impeller，无法切回 Skia）和 Android API 29+（3.27 起默认 Impeller，低版本自动回退 OpenGL）的默认情况早已落地，而 **macOS/Windows/Linux 从 3.47 起才默认 Impeller**，官方说明临时 opt-out 会在未来版本移除。
- **需要可重复的验证流程**：团队需要在升级到 3.47+ 后，对比验证 Impeller vs Skia 在桌面平台上的保真度（fidelity）和性能表现，只有在确认渲染器回归（regression）且阻塞发布时才临时回退，并同时向官方提单。

**⚠️ 重要声明**：
- **iOS 无法回退 Skia**：iOS 上 Impeller 是唯一受支持的渲染器（官方文档明确说明："Impeller is the only supported rendering engine on iOS with no ability to switch to Skia"），请勿在 iOS 项目中尝试禁用 Impeller。
- **Android 自动回退**：Android API 29+ 默认 Impeller，更低版本或不支持 Vulkan 时自动回退到遗留 OpenGL，无需人工干预。若要禁用 Impeller，使用官方 `AndroidManifest.xml` 配置（见下文）。
- **Web 仍用 Skia**：Flutter on the web 当前仍使用 Skia 渲染，官方文档只说 "It might use Impeller in the future"，不要写成 Web 已默认 Impeller。
- **临时回退不是长期方案**：官方已明确 "In a future release, the ability to opt out of using Impeller will be removed"，临时回退只应用于阻塞发布的回归问题，同时必须准备向官方提单。

---

## 🎯 目标

- ✅ 判断当前 Flutter 版本下 Impeller 在桌面平台（macOS/Windows/Linux）是否默认、能否回退
- ✅ 升级到 3.47+ 后在桌面平台做对比验证（默认 Impeller vs `flutter run --no-enable-impeller`）
- ✅ 区分「应用代码/时间线问题」和「渲染器保真度/性能回归」
- ✅ 仅在确认 Impeller 回归且阻塞发布时，才按官方方式临时 opt-out，并同时准备向官方提单

---

## 🔧 适用场景

| 场景 | 适合度 | 说明 |
|------|--------|------|
| 升级 Flutter 3.47+ 后桌面应用出现渲染异常 | ⭐⭐⭐⭐⭐ | 对比验证是否为 Impeller 回归 |
| 桌面应用动画首帧卡顿明显改善或变差 | ⭐⭐⭐⭐⭐ | Impeller 预编译 shader 的核心价值 |
| macOS 应用颜色显示差异（饱和度、色彩空间） | ⭐⭐⭐⭐ | Wide Gamut Color 默认开启可能影响视觉 |
| 桌面平台特定复杂图层渲染问题 | ⭐⭐⭐⭐ | Metal/Vulkan 后端与 Skia 行为差异 |
| 升级前评估 Impeller 兼容性 | ⭐⭐⭐⭐⭐ | 提前发现问题避免紧急回退 |
| iOS 或 Android 应用卡顿 | ⭐ | iOS 无法切回 Skia；Android 低版本自动回退；应先走 Timeline 工作流 |
| Web 应用渲染问题 | ⭐ | Web 当前仍用 Skia，不适用本工作流 |

---

## 🚀 完整流程

### Step 0: 判断当前项目的渲染器状态

**人工操作**：

1. 检查当前 Flutter 版本：
   ```bash
   flutter --version
   ```
   
   关键信息：
   - **< 3.27**：iOS 和 Android 默认 Skia，可手动启用 Impeller
   - **3.27 - 3.46**：iOS 和 Android API 29+ 默认 Impeller，桌面仍默认 Skia
   - **>= 3.47**：iOS、Android API 29+、macOS、Windows、Linux 均默认 Impeller

2. 检查项目中是否已有 Impeller 开关配置：
   ```bash
   # macOS
   grep -r "FLTEnableImpeller" macos/ 2>/dev/null || echo "未找到配置"
   
   # Windows
   grep -r "set_impeller_switch" windows/ 2>/dev/null || echo "未找到配置"
   
   # Linux
   grep -r "set_enable_impeller" linux/ 2>/dev/null || echo "未找到配置"
   
   # Android
   grep -r "EnableImpeller" android/ 2>/dev/null || echo "未找到配置"
   ```

**AI 提示词**（可复制，使用提示词模板：[prompts/rendering/audit-impeller-status.md](../prompts/rendering/audit-impeller-status.md)）：

```markdown
我的项目当前 Flutter 版本是 [粘贴 flutter --version 输出]，目标平台包括 [如：macOS、Windows、iOS]。

**请分析**：
1. 在当前版本下，各目标平台默认使用 Impeller 还是 Skia？
2. 我的项目代码中是否已有 Impeller 开关配置？（已检查结果：[粘贴上述 grep 输出]）
3. 如果我升级到 Flutter 3.47 或更新版本，需要验证什么？
4. iOS 是否能切回 Skia？Android 是否需要手动配置回退？

**要求**：
- 明确每个平台的默认渲染器（基于官方文档）
- 指出已有配置是否过期或写错（如在 iOS 配置了回退开关）
- 给出升级后必须验证的检查清单
```

**AI 输出示例**（参考）：

```markdown
## 渲染器状态分析

### 当前版本：Flutter 3.46.0

| 平台 | 默认渲染器 | 能否切回 Skia | 说明 |
|------|-----------|-------------|------|
| iOS | Impeller | ❌ 不能 | 3.27 起 iOS 仅支持 Impeller |
| Android | 混合（API 29+ 默认 Impeller，< 29 自动回退 OpenGL） | ⚠️ 可通过 AndroidManifest 禁用 | 低版本自动回退无需配置 |
| macOS | Skia（3.46 默认） | - | 3.47 起将默认 Impeller |
| Windows | Skia（3.46 默认） | - | 3.47 起将默认 Impeller |
| Linux | Skia（3.46 默认） | - | 3.47 起将默认 Impeller |

### 现有配置检查

✅ **未找到任何 Impeller 开关配置** — 当前使用各平台默认渲染器。

### 升级到 3.47+ 后的变化

⚠️ **桌面平台将默认切换到 Impeller**：
- macOS/Windows/Linux 将从 Skia 切换到 Impeller
- 官方说明未来版本将移除 opt-out 能力
- **必须验证**：渲染保真度、动画流畅度、颜色显示（macOS Wide Gamut Color）

### 建议行动

1. ✅ **升级前在测试环境提前验证**（见 Step 1）
2. ✅ **准备对比测试用例**（见 Step 2）
3. ⚠️ **仅在发现阻塞性回归时临时回退**（见 Step 4），同时向官方提单（见 Step 5）
```

**检查点**：确认已清楚当前版本下各平台的默认渲染器，以及升级后需要验证的平台。

---

### Step 1: 准备验证环境与基准用例

**人工操作**：

1. 准备测试设备：
   - **macOS**：建议用真机测试，尤其关注带 Wide Gamut 显示屏的机型（如 MacBook Pro with Retina Display）
   - **Windows**：准备支持 D3D11 的设备（Vulkan 后端）
   - **Linux**：准备支持 Vulkan 的设备或虚拟机

2. 选择关键验证场景（优先覆盖容易出现渲染差异的部分）：
   - ✅ 复杂动画（尤其是首次播放时的流畅度）
   - ✅ 自定义 `CustomPaint` 或 `CustomClipper`
   - ✅ 使用 `Opacity`、`ClipRRect`、`BackdropFilter` 等图层混合
   - ✅ 大量图片或视频播放
   - ✅ 文字渲染（尤其是自定义字体、emoji）
   - ✅ macOS 特别关注：颜色饱和度（Wide Gamut Color）

3. 记录当前版本的基准表现：
   - 截图/录屏保存当前渲染结果
   - 记录首次动画卡顿情况（Skia 可能有 shader compilation jank）
   - 记录帧率（如有性能监控工具）

**AI 提示词**（可复制）：

```markdown
我的桌面应用包含以下 UI 特性：[如：首页有轮播动画、详情页有高斯模糊背景、自定义图表用 CustomPaint 绘制]

**请帮我设计 Impeller 验证测试用例**：
1. 哪些场景最容易出现 Impeller vs Skia 的渲染差异？
2. 需要重点关注哪些视觉细节（如颜色、模糊效果、文字清晰度）？
3. 如何量化对比结果（帧率、首帧卡顿时间等）？

输出格式：
- 验证场景清单（每个场景包含操作步骤和验证点）
- 对比维度（视觉保真度、性能、边界情况）
```

**输出示例**（参考）：

```markdown
## Impeller 验证测试用例

### 场景 1：首页轮播动画
**操作步骤**：
1. 冷启动应用
2. 观察首页轮播图首次滑动

**验证点**：
- ✅ **流畅度**：Skia 可能首次滑动有短暂卡顿（shader 编译），Impeller 应从第一帧就流畅
- ✅ **视觉**：图片边缘是否清晰，渐变色是否一致

**对比维度**：首帧卡顿时间（用 Timeline 录制，或肉眼观察）

---

### 场景 2：详情页高斯模糊背景
**操作步骤**：
1. 打开详情页（包含 `BackdropFilter` 实现的毛玻璃效果）
2. 滚动页面观察模糊区域

**验证点**：
- ✅ **视觉**：模糊效果是否与 Skia 一致（半径、透明度）
- ⚠️ **边界情况**：快速滚动时是否有撕裂或闪烁

**对比维度**：截图对比、录屏对比

---

### 场景 3：自定义图表（CustomPaint）
**操作步骤**：
1. 打开统计页面查看图表
2. 触发图表动画（如柱状图上升）

**验证点**：
- ✅ **视觉**：线条粗细、颜色、抗锯齿是否一致
- ✅ **性能**：复杂路径绘制的帧率

**对比维度**：DevTools Performance 录制帧耗时

---

### 场景 4：macOS 颜色显示（Wide Gamut Color）
**操作步骤**：
1. 在支持 Wide Gamut 的 macOS 设备上打开应用
2. 对比品牌色、渐变色显示

**验证点**：
- ⚠️ **颜色饱和度**：Impeller 默认启用 Wide Gamut，颜色可能更鲜艳
- ⚠️ **设计一致性**：是否需要调整色值以匹配设计稿

**对比维度**：截图 + 色彩分析工具（如 Digital Color Meter）

---

## 对比维度总结

| 维度 | Skia（3.46） | Impeller（3.47+） | 验证工具 |
|------|-------------|------------------|---------|
| 首帧卡顿 | 有（shader 编译） | 无（预编译 shader） | 肉眼观察 / Timeline |
| 视觉保真度 | 基准 | 需验证 | 截图对比 |
| 颜色显示（macOS） | 标准色域 | Wide Gamut 默认开启 | Digital Color Meter |
| 复杂图层性能 | 基准 | Metal/Vulkan 加速 | Timeline 帧耗时 |
```

**检查点**：已准备好可重复执行的测试用例，涵盖视觉保真度、性能、边界情况。

---

### Step 2: 对比测试 Impeller vs Skia（3.47+ 桌面平台）

**人工操作**：

1. **测试 Skia（作为基准）**：
   
   在 **Flutter 3.47+ 版本**下临时禁用 Impeller：
   ```bash
   # macOS
   flutter run --no-enable-impeller -d macos
   
   # Windows
   flutter run --no-enable-impeller -d windows
   
   # Linux
   flutter run --no-enable-impeller -d linux
   ```
   
   执行 Step 1 准备的测试用例，记录：
   - 截图/录屏（命名：`skia-场景名.png`）
   - 首帧卡顿观察结果
   - DevTools Timeline 数据（如有性能敏感场景）

2. **测试 Impeller（默认）**：
   
   使用默认配置运行（不加 `--no-enable-impeller`）：
   ```bash
   # macOS
   flutter run -d macos
   
   # Windows
   flutter run -d windows
   
   # Linux
   flutter run -d linux
   ```
   
   执行相同测试用例，记录：
   - 截图/录屏（命名：`impeller-场景名.png`）
   - 首帧卡顿观察结果
   - DevTools Timeline 数据

3. **并排对比**：
   - 视觉差异：用图片对比工具（如 Beyond Compare、Photoshop）对比截图
   - 性能差异：对比 Timeline 中的帧耗时、Raster 线程占用
   - 边界情况：是否有闪烁、撕裂、崩溃等异常

**AI 提示词**（可复制，使用提示词模板：[prompts/rendering/compare-and-report-impeller.md](../prompts/rendering/compare-and-report-impeller.md)）：

```markdown
我在 Flutter 3.47+ 下对比测试了 Impeller 和 Skia，以下是结果：

**测试环境**：
- Flutter 版本：[粘贴 flutter --version]
- 操作系统：[如 macOS 14.5, Apple M2 Pro]
- 设备信息：[芯片型号、GPU、是否支持 Wide Gamut]

**场景 1：首页轮播动画**
- Skia：首次滑动有约 100-150ms 卡顿（观察到的）
- Impeller：首次滑动流畅，无明显卡顿
- 视觉差异：[无 / 有，详细描述]

**场景 2：详情页高斯模糊**
- Skia：[截图：skia-blur.png]
- Impeller：[截图：impeller-blur.png]
- 差异：Impeller 的模糊半径似乎略小，或色彩饱和度更高

**场景 3：自定义图表**
- Skia Timeline：平均帧耗时 12ms
- Impeller Timeline：平均帧耗时 10ms
- 差异：性能略有提升

**整体结论**：[总结 Impeller 是否达到预期，是否有阻塞性问题]

请分析：
1. 上述差异中哪些属于正常范围（如 Wide Gamut Color 导致的颜色差异）？
2. 哪些可能是 Impeller 的回归问题（regression）？
3. 如果需要向 Flutter 团队提单，我应该如何准备材料？
4. 是否需要临时回退到 Skia？
```

**AI 输出示例**（参考）：

```markdown
## 对比分析结果

### 正常范围内的差异

✅ **场景 1：首帧流畅度提升**
- **原因**：Impeller 预编译 shader，消除了 shader compilation jank，这是**预期行为**
- **结论**：这是 Impeller 的核心优势，无需处理

✅ **场景 3：性能略有提升**
- **原因**：Metal/Vulkan 后端在某些场景下比 OpenGL/Skia 更高效
- **结论**：性能改善符合预期

---

### 需要关注的差异

⚠️ **场景 2：模糊效果视觉差异**
- **现象**：Impeller 的 `BackdropFilter` 模糊半径看起来比 Skia 小，或颜色更鲜艳
- **可能原因**：
  1. **Wide Gamut Color 影响**（macOS）：Impeller 默认启用 Wide Gamut，色彩空间更广，显示更鲜艳
  2. **模糊算法差异**：Impeller 实现可能与 Skia 不完全一致
- **判断方法**：
  1. 用 Digital Color Meter 比对具体色值
  2. 在 sRGB 显示器上测试（排除 Wide Gamut 影响）
  3. 检查 `BackdropFilter` 参数是否被意外修改

---

### 是否需要提单？

**判断标准**：
- ✅ **需要提单**：如果模糊效果差异是**算法回归**（非 Wide Gamut 导致），且影响用户体验
- ❌ **无需提单**：如果只是 Wide Gamut Color 导致的颜色更鲜艳，属于预期行为

**建议操作**：
1. 先在 sRGB 显示器（或虚拟机）上复现测试，排除 Wide Gamut 影响
2. 如果确认是算法问题，准备以下材料：
   - 最小可复现用例（单独的 `BackdropFilter` 示例）
   - 对比截图（Skia vs Impeller）
   - 设备信息（macOS 版本、芯片、GPU）
   - Timeline 数据（如有性能差异）

---

### 是否需要临时回退？

**判断标准**：
- ✅ **需要临时回退**：如果发现**阻塞发布**的严重回归（如崩溃、严重视觉错误、性能严重倒退）
- ❌ **无需回退**：如果只是轻微视觉差异或性能改善

**当前建议**：
- **不建议立即回退**：当前差异需进一步确认是否为 Wide Gamut Color 导致
- **如果确认是回归且阻塞发布**：按 Step 4 配置临时 opt-out，并同时准备 Step 5 的官方提单
```

**检查点**：已完成对比测试，明确哪些差异属于正常、哪些可能是回归。

---

### Step 3: 区分「应用代码问题」vs「渲染器回归」

**重要**：在怀疑 Impeller 回归之前，先用 [性能 Timeline 分析工作流](./performance-timeline.md) 排查是否为应用代码问题。

**AI 提示词**（可复制）：

```markdown
我的桌面应用在升级 Flutter 3.47 后出现以下问题：[如：列表滚动卡顿、动画掉帧、颜色显示异常]

**对比测试结果**：
- 用 `--no-enable-impeller` 运行（Skia）：[问题是否复现？]
- 用默认配置运行（Impeller）：[问题是否复现？]

**Timeline 数据**（已用 DevTools Performance 采集）：
[粘贴 Timeline 摘要或关键指标]

请帮我判断：
1. 这是应用代码问题（如过度 rebuild、列表未虚拟化）还是渲染器回归？
2. 如果是代码问题，应该走 Timeline 工作流还是本工作流？
3. 如果是渲染器回归，应该如何进一步确认？
```

**AI 输出示例**（参考）：

```markdown
## 问题根因分析

### 场景：列表滚动卡顿

**Timeline 数据显示**：
- UI 线程：Build 阶段耗时 40ms，远超 16ms 预算
- Raster 线程：正常（5ms）

**对比测试结果**：
- Skia：同样卡顿（Build 耗时 42ms）
- Impeller：卡顿（Build 耗时 40ms）

**结论**：
✅ **这是应用代码问题**，与渲染器无关
- 根因：过度 rebuild（`UserListItem` 在单帧内被调用 25 次）
- **建议**：先按 [Timeline 工作流](./performance-timeline.md) 优化代码（减少 rebuild、添加 const、RepaintBoundary），而不是回退渲染器

---

### 场景：macOS 颜色异常（品牌色过于鲜艳）

**对比测试结果**：
- Skia：颜色符合设计稿（sRGB 色域）
- Impeller：颜色明显更鲜艳（Wide Gamut）

**Timeline 数据**：性能正常，无卡顿

**结论**：
⚠️ **这是 Impeller Wide Gamut Color 的预期行为**，不是回归
- **原因**：Impeller 在 macOS 默认启用 Wide Gamut Color，色彩空间更广
- **解决方案**：
  1. **推荐**：调整设计稿色值以利用 Wide Gamut 的优势
  2. **临时**：如果必须保持 sRGB 一致性，可临时禁用 Impeller（不推荐）

**无需提单**，这是官方文档已说明的特性。

---

### 场景：自定义 CustomPaint 绘制错误

**对比测试结果**：
- Skia：路径绘制正确
- Impeller：路径部分缺失或错位

**Timeline 数据**：性能正常

**结论**：
🚨 **这可能是 Impeller 的渲染回归**
- **需要进一步确认**：
  1. 准备最小可复现用例（单独的 CustomPaint 示例）
  2. 测试多个设备（排除设备特定问题）
  3. 检查是否使用了不兼容的绘图 API

**建议**：按 Step 5 准备提单材料，如果阻塞发布则按 Step 4 临时回退。
```

**检查点**：已明确问题是代码层面还是渲染器层面，避免误判导致不必要的回退。

---

### Step 4: 临时禁用 Impeller（仅在阻塞发布时）

**⚠️ 警告**：
- 临时禁用 Impeller **不是长期方案**，官方将在未来版本移除 opt-out 能力
- **仅在以下情况使用**：
  1. 确认是 Impeller 渲染回归（已完成 Step 2、Step 3）
  2. 该回归阻塞应用发布
  3. 已准备向官方提单（Step 5）

**人工操作**：

根据目标平台选择以下配置方式：

#### macOS

在 `macos/Runner/Info.plist` 文件的顶层 `<dict>` 下添加（官方文档原样）：

```xml
<key>FLTEnableImpeller</key>
<false />
```

完整示例：
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>CFBundleName</key>
    <string>your_app_name</string>
    <!-- 其他配置 -->
    
    <!-- 临时禁用 Impeller -->
    <key>FLTEnableImpeller</key>
    <false />
</dict>
</plist>
```

#### Linux

在 `linux/runner/my_application.cc` 的 `my_application_startup()` 函数中，在创建 `FlDartProject` 后、启动 engine 前添加（官方文档原样）：

```cpp
g_autoptr(FlDartProject) project = fl_dart_project_new();

// 临时禁用 Impeller
fl_dart_project_set_enable_impeller(project, FALSE);

g_autoptr(FlView) view = fl_view_new(project);
// ...
```

#### Windows

在 `windows/runner/main.cpp` 的 `wWinMain` 函数中，创建 `flutter::DartProject` 后、运行前添加（官方文档原样）：

```cpp
flutter::DartProject project(L"data");

// 临时禁用 Impeller
project.set_impeller_switch(flutter::ImpellerSwitch::Disabled);

FlutterWindow window(project);
// ...
```

#### Android（若需禁用）

在 `android/app/src/main/AndroidManifest.xml` 的 `<application>` 标签下添加（官方文档原样）：

```xml
<application
    android:name="${applicationName}"
    android:label="your_app_name"
    android:icon="@mipmap/ic_launcher">
    
    <!-- 临时禁用 Impeller（仅适用于 API 29+） -->
    <meta-data
        android:name="io.flutter.embedding.android.EnableImpeller"
        android:value="false" />
    
    <!-- 其他配置 -->
</application>
```

**验证配置**：

```bash
# macOS
flutter run --release -d macos
# 观察启动日志，应显示使用 Skia

# Windows
flutter run --release -d windows

# Linux
flutter run --release -d linux

# Android
flutter run --release -d <device-id>
```

**检查点**：
- [ ] 配置已生效（应用使用 Skia 渲染）
- [ ] 原问题已解决
- [ ] 无新增功能 bug
- [ ] 已在代码中注释说明这是临时方案，包含 GitHub issue 链接（Step 5 创建后补充）

---

### Step 5: 向 Flutter 官方提单

**重要**：即使临时回退了 Impeller，也**必须**向官方提单，帮助团队修复回归。

**人工操作**：

1. 准备最小可复现用例：
   - 创建一个独立的最小 Flutter 项目，只包含复现问题的代码
   - 去除业务逻辑和第三方依赖
   - 确保在 Impeller 下可稳定复现

2. 收集必要信息（官方要求）：
   - **设备信息**：操作系统版本、芯片型号（如 Apple M2 Pro、Intel Core i7-12700K）、GPU 型号
   - **Flutter 版本**：`flutter --version` 的完整输出
   - **截图或录屏**：清晰展示问题（Skia vs Impeller 对比）
   - **Performance trace**（如有性能问题）：
     ```bash
     # 在 DevTools Performance 面板导出 trace
     # 压缩为 .zip 文件
     zip performance-trace.zip timeline-data.json
     ```

3. 在 GitHub 创建 issue：
   - 仓库：[https://github.com/flutter/flutter/issues](https://github.com/flutter/flutter/issues)
   - **标题格式**：`[Impeller] 简短描述问题（如：BackdropFilter 模糊效果在 macOS 上与 Skia 不一致）`
   - **内容模板**（必须包含以下部分）：

**AI 提示词**（可复制，使用提示词模板：[prompts/rendering/compare-and-report-impeller.md](../prompts/rendering/compare-and-report-impeller.md)）：

```markdown
我需要向 Flutter 官方提交一个 Impeller 回归问题的 issue，请帮我整理提单材料。

**问题描述**：
[简短描述问题，如：在 macOS 上使用 BackdropFilter 时，Impeller 的模糊半径明显小于 Skia]

**复现环境**：
- Flutter 版本：[粘贴 flutter --version 输出]
- 操作系统：[如 macOS 14.5]
- 芯片：[如 Apple M2 Pro]
- GPU：[如 Apple M2 Pro 16-core GPU]

**复现步骤**：
1. [步骤 1]
2. [步骤 2]
3. [观察结果]

**对比结果**：
- Skia（`--no-enable-impeller`）：[截图/描述]
- Impeller（默认）：[截图/描述]

**最小可复现用例**：
[粘贴 main.dart 代码或 GitHub gist 链接]

请按照 Flutter 官方要求生成 GitHub issue 正文，包括：
1. 清晰的问题标题（带 `[Impeller]` 前缀）
2. 结构化的 issue 正文（Background、Steps to Reproduce、Expected Behavior、Actual Behavior、Device Info）
3. 需要附上的文件清单（截图、录屏、trace）
```

**AI 输出示例**（issue 正文模板）：

````markdown
## 🐛 Issue 标题
[Impeller] BackdropFilter blur radius appears smaller on macOS compared to Skia

---

## 📝 Background

After upgrading to Flutter 3.47, we noticed that `BackdropFilter` with `ImageFilter.blur` renders with a visibly smaller blur radius when using Impeller (default) compared to Skia on macOS.

This affects the visual consistency of our glassmorphism UI components.

---

## 🔄 Steps to Reproduce

1. Create a new Flutter project (macOS target)
2. Add the following code to `lib/main.dart`:

```dart
import 'dart:ui';
import 'package:flutter/material.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        body: Stack(
          children: [
            // Background image
            Container(
              decoration: const BoxDecoration(
                image: DecorationImage(
                  image: NetworkImage('https://picsum.photos/800/600'),
                  fit: BoxFit.cover,
                ),
              ),
            ),
            // Glassmorphism card
            Center(
              child: ClipRRect(
                borderRadius: BorderRadius.circular(20),
                child: BackdropFilter(
                  filter: ImageFilter.blur(sigmaX: 10, sigmaY: 10),
                  child: Container(
                    width: 300,
                    height: 200,
                    decoration: BoxDecoration(
                      color: Colors.white.withOpacity(0.2),
                      borderRadius: BorderRadius.circular(20),
                    ),
                    child: const Center(
                      child: Text(
                        'Glassmorphism',
                        style: TextStyle(fontSize: 24, color: Colors.white),
                      ),
                    ),
                  ),
                ),
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```

3. Run with Skia:
   ```bash
   flutter run --no-enable-impeller -d macos
   ```
   Take a screenshot (skia.png)

4. Run with Impeller (default):
   ```bash
   flutter run -d macos
   ```
   Take a screenshot (impeller.png)

5. Compare the two screenshots

---

## ✅ Expected Behavior

The blur radius in Impeller should visually match the Skia rendering, with `sigmaX: 10, sigmaY: 10` producing the same amount of blur.

---

## ❌ Actual Behavior

Impeller renders a noticeably smaller blur radius than Skia. The background image is more visible through the glassmorphism card in Impeller.

**Comparison**:
- Skia: [Attach skia.png]
- Impeller: [Attach impeller.png]

---

## 🖥️ Device Information

- **Device**: MacBook Pro 14-inch (2023)
- **Chip**: Apple M2 Pro
- **GPU**: Apple M2 Pro 16-core GPU
- **OS**: macOS 14.5 (23F79)
- **Display**: Built-in Retina Display (supports Wide Gamut)

---

## 📊 Flutter Version

```
Flutter 3.47.0 • channel stable • https://github.com/flutter/flutter.git
Framework • revision 1234567890 (1 day ago) • 2026-08-13 10:00:00 -0700
Engine • revision abcdef123456
Tools • Dart 3.8.0 • DevTools 2.40.0
```

---

## 📎 Attachments

- `skia.png` — Screenshot with Skia rendering
- `impeller.png` — Screenshot with Impeller rendering
- `minimal-repro.zip` — Minimal reproducible project (if needed)

---

## 🔍 Additional Context

- Tested on both sRGB and Wide Gamut displays, issue occurs on both
- Performance is normal (no jank), only visual fidelity is affected
- Other `ImageFilter` effects (e.g., matrix) also appear to have subtle differences
````

**检查点**：
- [ ] Issue 标题包含 `[Impeller]` 前缀
- [ ] 包含最小可复现用例
- [ ] 包含设备和芯片详细信息
- [ ] 附上对比截图或录屏
- [ ] 附上 performance trace（如有）

---

## ✅ 验证清单

完成后确认：

- [ ] 已用 AI 分析当前 Flutter 版本下各平台的默认渲染器（Step 0）
- [ ] 已准备验证测试用例，涵盖关键渲染场景（Step 1）
- [ ] 已完成 Impeller vs Skia 对比测试（Step 2）
- [ ] 已区分「应用代码问题」和「渲染器回归」（Step 3）
- [ ] 如发现阻塞性回归，已按官方方式临时禁用 Impeller（Step 4）
- [ ] 已向 Flutter 官方提交 issue，包含完整复现材料（Step 5）
- [ ] 在代码中注释说明临时方案，并附上 GitHub issue 链接
- [ ] 定期检查 issue 进度，准备在官方修复后移除 opt-out 配置

---

## 🤔 FAQ

### Q1: iOS 能回退到 Skia 吗？
**A**: ❌ **不能**。官方文档明确说明："Impeller is the only supported rendering engine on iOS with no ability to switch to Skia"。iOS 从 Flutter 3.27 起只支持 Impeller，任何尝试禁用 Impeller 的配置都无效且不受支持。

---

### Q2: Android 需要手动配置回退吗？
**A**: ⚠️ **通常不需要**。Android API 29+ 默认 Impeller，更低版本或不支持 Vulkan 时会**自动回退**到遗留 OpenGL 渲染器，无需人工干预。

**仅在以下情况手动禁用 Impeller**（使用 `AndroidManifest.xml` 配置）：
- 确认是 Impeller 在 Android API 29+ 设备上的回归问题
- 该问题阻塞发布

---

### Q3: Web 应用能用 Impeller 吗？
**A**: ❌ **当前不能**。官方文档说明："Flutter on the web currently uses Skia for rendering. It might use Impeller in the future." Web 平台仍使用 Skia，本工作流不适用于 Web。

---

### Q4: Wide Gamut Color 是什么？能禁用吗？
**A**: 
- **What**：Wide Gamut Color（宽色域）是一种更广的色彩空间，可以显示比 sRGB 更鲜艳、更丰富的颜色。Impeller 在 macOS 上默认启用（官方博客说明："Wide Gamut Color is now active by default on macOS"）。
- **影响**：在支持 Wide Gamut 的显示器上，颜色可能比 Skia 更鲜艳。
- **能否禁用**：官方未提供单独禁用 Wide Gamut 的选项（只能整体禁用 Impeller）。
- **建议**：
  1. ✅ **推荐**：调整设计稿色值以利用 Wide Gamut 的优势
  2. ⚠️ **不推荐**：为了保持颜色一致性而禁用 Impeller（丢失其他性能优势）
  3. ✅ **妥协方案**：在代码中检测 Wide Gamut 并动态调整色值

---

### Q5: 如何判断问题是 Impeller 回归还是应用代码问题？
**A**: 按以下步骤排查：

1. **对比测试**（Step 2）：
   - 用 `--no-enable-impeller` 运行（Skia）
   - 用默认配置运行（Impeller）
   - 如果 Skia 下问题消失，可能是 Impeller 回归

2. **Timeline 分析**（Step 3）：
   - 用 DevTools Performance 采集 Timeline
   - 如果 UI 线程 Build/Layout 耗时过长，是**代码问题**（先走 [Timeline 工作流](./performance-timeline.md)）
   - 如果 Raster 线程异常且仅在 Impeller 下发生，可能是**渲染器回归**

3. **最小化复现**：
   - 创建最小示例，去除业务逻辑
   - 如果最小示例仍复现，大概率是 Impeller 回归
   - 如果最小示例不复现，是应用架构问题

---

### Q6: 临时回退后需要做什么？
**A**: 
1. ✅ **立即**：向 Flutter 官方提交 issue（Step 5）
2. ✅ **代码中**：在配置处添加注释，说明这是临时方案并附上 issue 链接
   ```cpp
   // 临时禁用 Impeller（GitHub issue: https://github.com/flutter/flutter/issues/xxxxx）
   // TODO: 待官方修复后移除此配置（预计 Flutter 3.48+）
   fl_dart_project_set_enable_impeller(project, FALSE);
   ```
3. ✅ **定期检查**：每次 Flutter 版本更新后重新验证，确认问题是否修复
4. ✅ **清理配置**：官方修复后立即移除 opt-out 配置，恢复 Impeller

---

### Q7: Impeller 对桌面应用性能有多大提升？
**A**: 
- **首帧流畅度**：消除 shader compilation jank，首次动画从第一帧就流畅（Skia 可能有 100-200ms 卡顿）
- **整体性能**：Metal/Vulkan 后端在某些场景下比 OpenGL/Skia 更高效（但不是所有场景）
- **实测建议**：用 Timeline 对比具体场景的帧耗时，不要只看理论数据

---

### Q8: 桌面应用的 Flavor 配置与 Impeller 冲突吗？
**A**: ❌ **不冲突**。Flavor（多环境配置）与渲染器选择是独立的：
- Flavor 控制：资源路径、环境变量、build variant
- Impeller 配置：渲染器选择（Metal/Vulkan vs Skia）

可以在某个 Flavor 下临时禁用 Impeller，不影响其他 Flavor。

---

### Q9: 实验性多窗口功能需要 Impeller 吗？
**A**: ⚠️ **不强制，但推荐**。Linux 和 Windows 的实验性多窗口 API（popup windows、dockable panes）在 Impeller 和 Skia 下均可工作，但 Impeller 提供更好的性能和未来兼容性。

**注意**：多窗口功能仍在实验阶段，与 Impeller 验证是两个独立主题，不要混为一谈。

---

### Q10: 如何自动化 Impeller 验证测试？
**A**: 
1. **Golden 测试**：生成 Skia 和 Impeller 的 Golden 文件，自动对比视觉差异
   ```bash
   # 生成 Skia Golden
   flutter test --update-goldens --dart-define=FLUTTER_RENDERER=skia
   
   # 生成 Impeller Golden
   flutter test --update-goldens --dart-define=FLUTTER_RENDERER=impeller
   
   # 对比差异（需自定义脚本）
   ```

2. **Performance 基准测试**：用 `flutter drive` 录制 Timeline，对比帧耗时
   ```bash
   flutter drive --target=test_driver/perf_test.dart --profile --no-enable-impeller
   flutter drive --target=test_driver/perf_test.dart --profile
   ```

3. **CI 集成**：在 CI 中运行对比测试，自动检测回归

---

## 💡 最佳实践

1. **升级前提前验证**
   - 在测试环境升级到 Flutter 3.47+ 并完成对比测试
   - 不要在生产环境直接升级

2. **优先使用 Impeller**
   - Impeller 是官方未来方向，opt-out 能力将移除
   - 临时回退只应用于阻塞性回归，不要因轻微差异就放弃 Impeller

3. **区分正常差异与回归**
   - Wide Gamut Color 导致的颜色更鲜艳是**预期行为**，不是回归
   - 首帧流畅度提升是 Impeller 的**核心优势**，不是异常

4. **积极向官方反馈**
   - 即使临时回退，也必须提交 issue
   - 提供高质量的复现材料，帮助团队快速修复

5. **记录验证结果**
   - 保存对比测试的截图、Timeline 数据
   - 在项目文档中记录已知差异和临时方案

6. **定期重测**
   - 每次 Flutter 版本更新后重新验证
   - 官方修复后立即移除 opt-out 配置

7. **自动化对比测试**
   - 用 Golden 测试自动检测视觉差异
   - 用 Performance 基准测试自动检测性能回归

---

## 🔗 相关资源

- 官方文档：[Impeller rendering engine](https://docs.flutter.dev/perf/impeller)
- 官方博客：[What's new in Flutter 3.47](https://flutter.dev/blog/whats-new-in-flutter-3-47)
- 平台支持：[Can I use Impeller?](https://docs.flutter.dev/perf/impeller) 页面中的 "Availability" 部分
- 提示词模板：
  - [审计 Impeller 状态](../prompts/rendering/audit-impeller-status.md)
  - [对比与提单](../prompts/rendering/compare-and-report-impeller.md)
- 互补工作流：[性能 Timeline 分析](./performance-timeline.md) — 先用 Timeline 排查应用代码问题，再走本工作流验证渲染器
- GitHub Issues：[Flutter Issues](https://github.com/flutter/flutter/issues)（搜索 `[Impeller]` 查看已知问题）

---

**让桌面应用渲染更流畅、更现代 🎨**

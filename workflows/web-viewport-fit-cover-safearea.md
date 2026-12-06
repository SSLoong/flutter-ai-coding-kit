# Flutter Web：viewport-fit=cover 与 SafeArea 工作流

**移动浏览器全屏模式下安全区适配：判断、迁移与验证**

> 作者：Loong (SSLoong) | 日期：2026-12-06

本文对齐 **Flutter 3.50**（2026-11-11 稳定版）及官方文档核对日期 **2026-12-06**。先在本机执行 `flutter --version` 确认版本 ≥ 3.50；低于 3.50 时，Flutter Web 仍会强制剥离 `viewport-fit=cover`，`SafeArea` 在 Web 上报告 `ViewPadding.zero`。

---

## 📋 背景

Flutter 3.50 修改了 Flutter Web 引擎对 `web/index.html` 中 `viewport` meta 标签的处理行为，特别是 `viewport-fit=cover` 属性。这是一项 **breaking change**，影响现有项目在移动浏览器（iOS Safari、Android Chrome）上的显示行为。

### 过去的行为（Flutter 3.50 之前）

- 在全页模式下，Flutter Web 引擎会替换 `web/index.html` 里的 `<meta name="viewport">` 标签
- 即使开发者手动写了 `viewport-fit=cover`，引擎也会将其剥离
- `FlutterView.viewPadding` 始终报告 `ViewPadding.zero`
- 应用无法获知移动浏览器的刘海/挖孔/Home 指示条等安全区 inset
- 应用内容始终被浏览器约束在安全区内（`viewport-fit=contain` 默认行为）

### 现在的行为（Flutter 3.50+）

Flutter Web 引擎在替换 viewport 标签前会先检查已有配置：

1. **未设置 `viewport-fit=cover`（默认情况）**：
   - 应用在浏览器安全区内渲染（`viewport-fit=contain`）
   - `FlutterView.viewPadding` 报告 `ViewPadding.zero`
   - **行为与旧版本一致，无破坏性影响**

2. **已设置 `viewport-fit=cover`**：
   - 引擎保留该属性，应用可铺满整个屏幕
   - 引擎测量浏览器 CSS `env(safe-area-inset-*)`
   - 通过 `FlutterView.viewPadding`、`MediaQuery.paddingOf` 和 `SafeArea` 暴露 inset 值
   - **应用会在刘海/挖孔/Home 指示条后面渲染，可交互控件可能被遮挡**

### 为什么会产生破坏性影响

如果你的现有项目的 `web/index.html` 里已经写了 `viewport-fit=cover`（尝试全屏显示但在旧版本被引擎剥离），升级到 Flutter 3.50 后：

- ✅ `viewport-fit=cover` 终于生效
- ⚠️ 应用会在移动浏览器上铺到屏幕边缘
- ❌ **底部按钮可能被 Home 指示条遮挡，顶部文字可能被刘海/挖孔遮挡**
- ❌ 若未使用 `SafeArea` 避开这些区域，用户体验会严重受损

技术负责人需要一张可执行的决策表：**先判断现有配置，再决定要么包 SafeArea，要么移除 viewport-fit=cover**。用 AI 协助审计 `web/index.html` 配置、检查根布局、落地迁移方案，并在目标设备或模拟器上验证。

---

## 🎯 目标

- ✅ 判断项目是否受 Flutter 3.50 breaking change 影响
- ✅ 检查 `web/index.html` 的 viewport 配置
- ✅ 决策：保持 edge-to-edge 还是回到安全区内
- ✅ 若保持全屏，包装 `SafeArea` 或读取 `MediaQuery.paddingOf`
- ✅ 若回到安全区内，移除 `viewport-fit=cover`
- ✅ 在目标移动浏览器（或开发者工具设备模式）验证视觉正确性

---

## 🔧 适用场景

| 场景 | 适合度 | 说明 |
|------|--------|------|
| 现有 Web 项目 `index.html` 含 `viewport-fit=cover` | ⭐⭐⭐⭐⭐ | **必须处理**，否则升级到 3.50+ 后控件会被遮挡 |
| 现有 Web 项目未设置 `viewport-fit` | ⭐ | 无破坏性影响，行为不变；可选择性启用全屏模式 |
| 新项目想启用 edge-to-edge 设计 | ⭐⭐⭐⭐ | 主动添加 `viewport-fit=cover` 并使用 `SafeArea` |
| 应用设计要求铺满屏幕（如游戏、媒体播放器） | ⭐⭐⭐⭐⭐ | 需要 edge-to-edge 渲染，使用 `SafeArea` 或自定义 padding |
| 应用有固定底部导航栏或浮动按钮 | ⭐⭐⭐⭐⭐ | 若启用 `viewport-fit=cover`，底部导航栏必须包在 `SafeArea` 中 |
| 只在桌面浏览器上运行（无移动设备目标） | ⭐ | 桌面浏览器无刘海/Home 指示条，SafeArea inset 为零，影响小 |

**怎么选：**

- **必须审计（本文）**：现有项目的 `web/index.html` 里写了 `viewport-fit=cover`，或计划启用全屏模式。
- **保持全屏 + SafeArea**：设计要求 edge-to-edge 视觉（如背景图铺满），交互控件需避开刘海/Home 指示条。
- **移除 viewport-fit=cover**：设计不需要全屏，或不想维护移动浏览器安全区适配。
- **与本仓库其它工作流的关系**：
  - **Wasm 编译、缓存策略**：走 [flutter-web-wasm-and-caching.md](flutter-web-wasm-and-caching.md)，本文只聚焦视口/安全区。
  - **无障碍 Semantics**：走 [semantics-accessibility.md](semantics-accessibility.md)；`SafeArea` 是视觉遮挡问题，不是无障碍语义问题。

---

## 📐 决策表：我需要做什么

在开始任何修改前，先按这张表判断你的项目属于哪种情况：

| 条件 | 是否受影响 | 需要的操作 |
|------|------------|------------|
| `web/index.html` **未包含** `viewport-fit=cover` | ❌ 不受影响 | 无需修改；可选择性跳转到「启用全屏模式」流程 |
| `web/index.html` **包含** `viewport-fit=cover`，Flutter 版本 < 3.50 | ✅ 升级后受影响 | 升级前选择迁移路径：保持全屏（包 SafeArea）或移除 cover |
| `web/index.html` **包含** `viewport-fit=cover`，Flutter 版本 ≥ 3.50 | ✅ 已受影响 | 检查控件是否被遮挡；若是，立即选择迁移路径 |
| 新项目，想启用 edge-to-edge 设计 | ➕ 主动启用 | 添加 `viewport-fit=cover` 并跟随「包装 SafeArea」流程 |

**迁移路径选择：**

| 我想要的效果 | 迁移路径 | 步骤 |
|--------------|----------|------|
| 应用铺满屏幕，背景/图片延伸到边缘，但交互控件避开刘海/Home 指示条 | **保持 edge-to-edge** | 保留 `viewport-fit=cover`，包装 `SafeArea` → 见 Step 3A |
| 应用内容在安全区内，不延伸到屏幕边缘，不关心刘海后面 | **回到默认安全区** | 移除 `viewport-fit=cover` → 见 Step 3B |
| 只想在移动浏览器上验证是否被遮挡，暂不确定路径 | **先验证再决策** | 见 Step 2，在设备/模拟器上测试 |

---

## 🚀 完整流程

下面用「现有 Flutter Web 项目，`web/index.html` 里写了 `viewport-fit=cover`，升级到 Flutter 3.50，要判断并落地迁移」贯穿全流程。

### Step 1: 准备上下文

**人工操作**：

1. 确认 Flutter 版本：
   ```bash
   flutter --version
   # 确认是否 ≥ 3.50（稳定版 2026-11-11 发布）
   ```

2. 在 Cursor 中打开以下文件：
   - `web/index.html`
   - 根布局文件（通常是 `lib/main.dart` 中的 `MaterialApp` / `CupertinoApp` / `Scaffold.body`）
   - 底部导航栏/浮动按钮相关文件（若有）

3. 在移动浏览器或开发者工具的设备模拟模式下运行应用（见 Step 2 验证部分）

**AI 提示词**（可复制）：

```markdown
我要审计 Flutter Web 项目在 Flutter 3.50 下的 viewport-fit=cover 与 SafeArea 兼容性。请先确认，不要写代码：

1. 我的 `web/index.html` 文件里是否包含 `viewport-fit=cover`？
2. 当前 Flutter 版本是多少？（运行 `flutter --version` 并粘贴结果）
3. 项目的根布局是否已经使用了 `SafeArea` 或 `MediaQuery.paddingOf`？
4. 是否有底部导航栏（`BottomNavigationBar`）、浮动按钮（`FloatingActionButton`）或固定顶部栏（`AppBar`）？
5. 应用的设计需求：是希望 edge-to-edge 铺满屏幕（如背景图延伸），还是内容在安全区内就足够？

约束：Flutter 3.50 官方 breaking change，不用实验特性。先列出判断结果，再给出迁移方案。
```

**检查点**：
- 明确 `web/index.html` 是否含 `viewport-fit=cover`
- 明确设计意图：全屏还是安全区内
- 准备好在移动浏览器上测试（真机或模拟器）

---

### Step 2: 审计 viewport 配置与视觉验证

**人工操作**：

1. 检查 `web/index.html` 的 viewport meta：
   ```bash
   cd /path/to/your_flutter_project
   grep "viewport" web/index.html
   ```

   期望输出示例（若含 `viewport-fit=cover`）：
   ```html
   <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
   ```

   若输出不含 `viewport-fit=cover` 或只是 `width=device-width, initial-scale=1.0`，则**不受影响**，可跳过本流程。

2. 在移动设备或浏览器开发者工具的设备模式下运行应用：
   ```bash
   # 若使用 Chrome 开发者工具，按 F12，点击设备工具栏图标
   # 选择 iPhone 14 Pro、Pixel 7 等有刘海/挖孔/Home 指示条的设备
   flutter run -d chrome --profile
   ```

   或在真机上测试：
   ```bash
   # 确保真机连接并被识别
   flutter devices
   # 在真机的移动浏览器（Safari/Chrome）上运行
   flutter run -d web-server --web-port 8080 --web-hostname 0.0.0.0
   # 然后在手机浏览器访问 http://<你的电脑IP>:8080
   ```

3. 视觉检查：
   - **顶部内容**（标题、文字、图标）是否被刘海/挖孔遮挡？
   - **底部按钮**（导航栏、浮动按钮）是否被 Home 指示条遮挡？
   - **左右内容**（侧边菜单、图片）是否被圆角屏幕裁切？

**AI 提示词**（可复制，使用提示词模板：[prompts/web/audit-viewport-fit-and-safearea.md](../prompts/web/audit-viewport-fit-and-safearea.md)）：

```markdown
我用以下命令检查了 `web/index.html`：

grep "viewport" web/index.html

输出：

<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">

Flutter 版本：

[粘贴 `flutter --version` 结果]

根布局代码（`lib/main.dart` 或 `lib/app.dart`）：

[粘贴 MaterialApp / Scaffold 相关代码]

**视觉检查结果**（在 iPhone 14 Pro 模拟器 / 真机上）：

- 顶部 AppBar 的标题被刘海遮挡了一部分
- 底部 BottomNavigationBar 的图标被 Home 指示条覆盖，点击困难
- [或：没有发现明显遮挡问题]

**分析要求**：

1. 确认项目是否受 Flutter 3.50 breaking change 影响？
2. 若受影响，当前根布局是否已使用 `SafeArea`？
3. 给出迁移路径建议：保持 edge-to-edge + 包装 SafeArea，还是移除 `viewport-fit=cover`？
4. 列出需要修改的文件与代码位置（不要立即生成代码）。

输出格式：

## 审计结果

### 配置检查

- `web/index.html` 包含 `viewport-fit=cover`：**是 / 否**
- Flutter 版本：**3.50 / 其它**
- 根布局已使用 `SafeArea`：**是 / 否**

### 视觉问题清单

1. 顶部：[描述遮挡情况]
2. 底部：[描述遮挡情况]
3. 左右：[描述遮挡情况]

### 迁移建议

**推荐路径**：[保持 edge-to-edge / 移除 viewport-fit=cover]

**理由**：[基于设计需求与现有布局的分析]

**待修改文件**：
- `web/index.html`
- `lib/main.dart`（若需包装 SafeArea）
- [其它相关文件]
```

**检查点**：
- 明确是否受影响
- 明确视觉问题的严重程度
- 明确迁移路径（Step 3A 或 3B）

---

### Step 3A: 迁移路径 — 保持 edge-to-edge + 包装 SafeArea

**适用场景**：设计要求背景/图片铺满屏幕，但交互控件避开刘海/Home 指示条。

**人工操作**：

1. **保留** `web/index.html` 中的 `viewport-fit=cover`（不做修改）

2. 在根布局或需要避开安全区的地方包装 `SafeArea`

**AI 提示词**（可复制，使用提示词模板：[prompts/web/migrate-viewport-fit-cover-safearea.md](../prompts/web/migrate-viewport-fit-cover-safearea.md)）：

```markdown
我要保持 Flutter Web 应用的 edge-to-edge 渲染，请帮我包装 `SafeArea` 避开移动浏览器的刘海/挖孔/Home 指示条。

**当前根布局代码**（`lib/main.dart`）：

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Flutter Demo',
      theme: ThemeData(
        primarySwatch: Colors.blue,
      ),
      home: const MyHomePage(title: 'Flutter Demo Home Page'),
    );
  }
}

class MyHomePage extends StatelessWidget {
  const MyHomePage({super.key, required this.title});

  final String title;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text(title),
      ),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: <Widget>[
            const Text('You have pushed the button this many times:'),
          ],
        ),
      ),
      bottomNavigationBar: BottomNavigationBar(
        items: const [
          BottomNavigationBarItem(icon: Icon(Icons.home), label: 'Home'),
          BottomNavigationBarItem(icon: Icon(Icons.settings), label: 'Settings'),
        ],
      ),
    );
  }
}
```

**要求**：

1. 在 `Scaffold.body` 外包装 `SafeArea`，确保 `body` 内容避开刘海/挖孔
2. **不要**在 `Scaffold` 整体外包装 `SafeArea`，因为 `AppBar` 本身已经处理了顶部安全区
3. 底部 `BottomNavigationBar` 会被 Home 指示条遮挡，需要包装或调整
4. 给出完整的 Before/After 代码对比
5. 若有特殊需求（如背景图需要铺到边缘，但文字避开），也说明如何实现

输出格式：

## 迁移代码

### Before（当前代码）

[粘贴原始代码]

### After（包装 SafeArea）

```dart
// lib/main.dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Flutter Demo',
      theme: ThemeData(
        primarySwatch: Colors.blue,
      ),
      home: const MyHomePage(title: 'Flutter Demo Home Page'),
    );
  }
}

class MyHomePage extends StatelessWidget {
  const MyHomePage({super.key, required this.title});

  final String title;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text(title),
      ),
      // 包装 body 在 SafeArea 中，避开刘海和底部 Home 指示条
      body: SafeArea(
        child: Center(
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: <Widget>[
              const Text('You have pushed the button this many times:'),
            ],
          ),
        ),
      ),
      // BottomNavigationBar 会被 Home 指示条遮挡，需要包装
      bottomNavigationBar: SafeArea(
        child: BottomNavigationBar(
          items: const [
            BottomNavigationBarItem(icon: Icon(Icons.home), label: 'Home'),
            BottomNavigationBarItem(icon: Icon(Icons.settings), label: 'Settings'),
          ],
        ),
      ),
    );
  }
}
```

### 说明

- `SafeArea` 会自动读取 `MediaQuery.paddingOf(context)` 并为子 Widget 添加对应的 padding
- 顶部 `AppBar` 本身已处理安全区，所以不需要在 `Scaffold` 外再包 `SafeArea`
- 底部导航栏单独包装，避免 Home 指示条遮挡图标
- 若需更精细控制，可用 `SafeArea` 的参数禁用某一侧：
  ```dart
  SafeArea(
    top: false,     // 不避开顶部
    bottom: true,   // 只避开底部
    child: ...
  )
  ```

### 验证

1. 应用修改
2. 重新运行 `flutter run -d chrome --profile` 或在真机浏览器测试
3. 确认顶部文字、底部导航栏图标不再被遮挡
```

**人工执行**：

1. 应用 AI 生成的代码
2. 重新运行应用：
   ```bash
   flutter run -d chrome --profile
   # 或在真机浏览器测试
   ```
3. 在设备模式或真机上检查：
   - 顶部内容不再被刘海遮挡
   - 底部导航栏不再被 Home 指示条遮挡
   - 背景图（如有）仍然铺满屏幕边缘

4. 若有问题，追问 AI：
   ```markdown
   底部导航栏仍然被遮挡，请检查代码：
   [粘贴当前 bottomNavigationBar 代码]
   ```

**检查点**：
- 视觉上所有交互控件都可见、可点击
- `SafeArea` 包装位置正确（不要过度包装导致留白过多）

---

### Step 3B: 迁移路径 — 移除 viewport-fit=cover

**适用场景**：设计不需要 edge-to-edge，或不想维护移动浏览器安全区适配。

**人工操作**：

1. 修改 `web/index.html`，移除 `viewport-fit=cover`：

   **Before**：
   ```html
   <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
   ```

   **After**：
   ```html
   <meta name="viewport" content="width=device-width, initial-scale=1.0">
   ```

2. **不需要**修改 Dart 代码（除非你之前已经添加了 `SafeArea` 只是为了应对这个问题）

3. 重新运行应用验证：
   ```bash
   flutter run -d chrome --profile
   # 或在真机浏览器测试
   ```

4. 确认：
   - 应用内容在浏览器安全区内渲染，不延伸到边缘
   - 刘海/挖孔/Home 指示条后面是浏览器默认背景（通常是白色或黑色）
   - 所有控件可见、可点击

**AI 提示词**（可复制）：

```markdown
我要将 Flutter Web 应用回退到默认的安全区内渲染，不再使用 edge-to-edge。

**当前 `web/index.html` 的 viewport 配置**：

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
```

**要求**：

1. 给出修改后的 viewport 配置（移除 `viewport-fit=cover`）
2. 确认是否需要修改 Dart 代码（如之前添加的 `SafeArea`）
3. 验证步骤

输出格式：

## 迁移代码

### Before（当前配置）

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
```

### After（移除 viewport-fit=cover）

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

### 说明

- 移除 `viewport-fit=cover` 后，浏览器会使用默认的 `viewport-fit=contain`
- Flutter Web 引擎会将 `FlutterView.viewPadding` 报告为 `ViewPadding.zero`
- 应用内容会被浏览器自动约束在安全区内，不会延伸到刘海/挖孔/Home 指示条后面
- 若之前为了应对这个问题添加了 `SafeArea`，现在可以考虑移除（但保留也无害，`SafeArea` 会读取 zero padding 并不添加额外间距）

### 验证

1. 应用修改
2. 清除浏览器缓存（或硬刷新：Ctrl+Shift+R / Cmd+Shift+R）
3. 重新运行 `flutter run -d chrome --profile` 或在真机浏览器测试
4. 确认应用内容在安全区内，不再被遮挡
```

**检查点**：
- `web/index.html` 不再包含 `viewport-fit=cover`
- 应用在移动浏览器上显示正常，无遮挡
- 若有之前添加的 `SafeArea`，考虑保留（无害）或移除

---

### Step 4: 高级用法 — 直接读取 MediaQuery.paddingOf

**适用场景**：需要更精细的控制，例如背景图铺满边缘，但只在特定区域（如卡片内部）避开安全区。

`SafeArea` 底层使用 `MediaQuery.paddingOf(context)` 来获取安全区 inset。若需自定义布局，可以直接读取：

```dart
import 'package:flutter/material.dart';

class CustomLayoutPage extends StatelessWidget {
  const CustomLayoutPage({super.key});

  @override
  Widget build(BuildContext context) {
    // 读取安全区 padding
    final padding = MediaQuery.paddingOf(context);

    return Scaffold(
      body: Stack(
        children: [
          // 背景图铺满整个屏幕，包括刘海/Home 指示条后面
          Positioned.fill(
            child: Image.asset(
              'assets/background.jpg',
              fit: BoxFit.cover,
            ),
          ),
          // 交互内容手动添加 padding 避开安全区
          Positioned(
            top: padding.top,       // 顶部避开刘海/挖孔
            left: padding.left,     // 左侧避开圆角
            right: padding.right,   // 右侧避开圆角
            bottom: padding.bottom, // 底部避开 Home 指示条
            child: Center(
              child: ElevatedButton(
                onPressed: () {},
                child: const Text('Click Me'),
              ),
            ),
          ),
        ],
      ),
    );
  }
}
```

**对比 SafeArea**：

- `SafeArea`：自动包装子 Widget，添加 `Padding`，简单易用
- `MediaQuery.paddingOf`：手动读取 inset 值，适合自定义布局（如 `Stack`、`Positioned`）

**注意**：

- `MediaQuery.paddingOf(context)` 返回 `EdgeInsets`，包含 `top`、`bottom`、`left`、`right`
- 在桌面浏览器上，所有值为 0
- 在移动浏览器上，只有设置了 `viewport-fit=cover` 时才有非零值

---

### Step 5: 验证与测试

**验证清单**：

1. **代码层面**：
   ```bash
   # 确认 web/index.html 配置正确
   grep "viewport" web/index.html

   # 确认 Dart 代码编译无误
   flutter analyze
   ```

2. **视觉层面**（移动浏览器或设备模式）：
   - [ ] 顶部内容（AppBar、标题、图标）不被刘海/挖孔遮挡
   - [ ] 底部内容（导航栏、浮动按钮）不被 Home 指示条遮挡
   - [ ] 左右内容不被圆角裁切
   - [ ] 交互控件（按钮、输入框、导航栏图标）可正常点击

3. **设备覆盖**（建议测试）：
   - iOS Safari（iPhone 14 Pro、iPhone 15 Pro Max 等有刘海/动态岛设备）
   - Android Chrome（Pixel 7、Samsung Galaxy S23 等有挖孔设备）
   - 开发者工具设备模式（Chrome DevTools、Safari Web Inspector）

4. **桌面浏览器**（可选）：
   - 确认在桌面浏览器上显示正常（`SafeArea` 和 `MediaQuery.paddingOf` 会返回 zero padding，不影响布局）

**测试场景**：

- **场景 1**：纵向模式（Portrait）
- **场景 2**：横向模式（Landscape）
- **场景 3**：浏览器全屏模式（若应用支持）
- **场景 4**：从桌面浏览器访问（确认无异常）

**常见问题排查**：

| 问题 | 可能原因 | 解决方案 |
|------|----------|----------|
| 修改后仍然被遮挡 | 浏览器缓存了旧的 `index.html` | 硬刷新（Ctrl+Shift+R / Cmd+Shift+R）或清除缓存 |
| `SafeArea` 包装后留白过多 | `SafeArea` 位置不对，或重复包装 | 检查是否在 `Scaffold` 外也包了 `SafeArea`；通常只需在 `body` 或 `bottomNavigationBar` 包装 |
| 桌面浏览器上多了额外间距 | `SafeArea` 在桌面上也生效（但 padding 为零） | 正常现象，不影响；若想只在移动端生效，用条件判断 `Theme.of(context).platform` |
| 背景图不能铺满边缘 | `SafeArea` 包装了整个 `Scaffold` | 将 `SafeArea` 移到 `body` 内部，让背景在 `Scaffold` 层铺满 |

---

## 📖 FAQ

### 1. 什么是 `viewport-fit=cover`？

`viewport-fit` 是 CSS 标准的一部分，用于控制网页在移动设备上的渲染行为：

- `viewport-fit=contain`（默认）：网页内容被约束在浏览器的「安全区」内，不延伸到刘海/挖孔/Home 指示条后面
- `viewport-fit=cover`：网页内容可以铺满整个屏幕，包括刘海/挖孔/Home 指示条后面的区域

Flutter 3.50 之前，Flutter Web 引擎会强制剥离 `viewport-fit=cover`；Flutter 3.50 起，引擎会保留该属性并暴露安全区 inset。

### 2. `SafeArea` 和 `MediaQuery.paddingOf` 有什么区别？

- **SafeArea**：
  - 自动包装子 Widget，添加 `Padding` 避开安全区
  - 简单易用，适合大多数场景
  - 会修改传递给子 Widget 的 `MediaQuery`，使其认为 padding 为零（避免嵌套时重复添加）

- **MediaQuery.paddingOf**：
  - 返回原始的安全区 `EdgeInsets`
  - 需要手动处理布局（如 `Padding`、`Positioned`）
  - 适合自定义布局（如 `Stack`、`CustomScrollView`）

### 3. 我的应用只在桌面浏览器运行，需要处理吗？

不需要。桌面浏览器没有刘海/挖孔/Home 指示条，`MediaQuery.paddingOf` 会返回 `EdgeInsets.zero`，`SafeArea` 不会添加额外间距。

但若你的 `web/index.html` 包含 `viewport-fit=cover` 且将来可能在移动设备上运行，建议提前处理，避免将来出现问题。

### 4. 新模板里的 `index.html` 有 `viewport-fit=cover` 吗?

根据官方 deployment/web 文档，新创建的 `web/index.html` 模板中，`viewport-fit=cover` 是**可选项**，默认注释掉：

```html
<!-- Uncomment the following line to enable edge-to-edge rendering -->
<!-- <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover"> -->
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

若你运行 `flutter create new_project`，默认不启用 edge-to-edge。

### 5. 是否可以只在移动端启用 `SafeArea`，桌面端不启用？

可以，但通常不需要。`SafeArea` 在桌面浏览器上会读取 zero padding，不影响布局。

若确实需要条件判断，可以这样：

```dart
import 'package:flutter/foundation.dart' show kIsWeb;
import 'package:flutter/material.dart';

@override
Widget build(BuildContext context) {
  final isMobile = Theme.of(context).platform == TargetPlatform.iOS ||
                   Theme.of(context).platform == TargetPlatform.android;

  Widget body = Center(child: Text('Content'));

  // 只在移动端包装 SafeArea
  if (kIsWeb && isMobile) {
    body = SafeArea(child: body);
  }

  return Scaffold(body: body);
}
```

但更推荐**始终使用 SafeArea**，因为它在桌面上也无害。

### 6. `viewport-fit=cover` 和 Wasm 编译有关系吗？

**无关**。`viewport-fit=cover` 是浏览器视口配置，影响的是渲染区域；Wasm 编译是 Flutter 应用的编译目标，影响的是性能和兼容性。

两者可以独立配置：

- 可以同时启用 `--wasm` 编译和 `viewport-fit=cover` + `SafeArea`
- 也可以只启用其中一个
- 参考 [flutter-web-wasm-and-caching.md](flutter-web-wasm-and-caching.md) 了解 Wasm 编译与缓存策略

### 7. 我的应用是 PWA，需要注意什么？

若你的 PWA 使用了自定义 Service Worker 或 `manifest.json` 配置了 `display: standalone` / `display: fullscreen`，启用 `viewport-fit=cover` 后：

- 应用会在独立窗口模式下铺满屏幕
- **必须使用 SafeArea 避开安全区**，否则底部导航栏/按钮会被 Home 指示条完全遮挡
- 在 iOS Safari 上，独立模式下刘海/动态岛区域尤其明显

### 8. 是否需要为 `viewport-fit=cover` 配置权限或 CSP？

不需要。`viewport-fit` 是标准的 `<meta>` 标签属性，不需要额外权限或 Content Security Policy 配置。

---

## 🎯 最佳实践

### 1. 推荐布局模式：Scaffold + SafeArea

大多数 Flutter Web 应用使用 `Scaffold` 作为根布局，推荐模式如下：

```dart
import 'package:flutter/material.dart';

class MyHomePage extends StatelessWidget {
  const MyHomePage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      // AppBar 本身已处理顶部安全区，不需要再包 SafeArea
      appBar: AppBar(
        title: const Text('My App'),
      ),
      // body 包在 SafeArea 中，避开刘海和底部 Home 指示条
      body: SafeArea(
        child: ListView(
          children: [
            ListTile(title: Text('Item 1')),
            ListTile(title: Text('Item 2')),
            // ...
          ],
        ),
      ),
      // 若有底部导航栏，单独包装
      bottomNavigationBar: SafeArea(
        child: BottomNavigationBar(
          items: const [
            BottomNavigationBarItem(icon: Icon(Icons.home), label: 'Home'),
            BottomNavigationBarItem(icon: Icon(Icons.settings), label: 'Settings'),
          ],
        ),
      ),
      // 浮动按钮通常也需要避开 Home 指示条
      floatingActionButton: SafeArea(
        child: FloatingActionButton(
          onPressed: () {},
          child: const Icon(Icons.add),
        ),
      ),
    );
  }
}
```

### 2. 背景图铺满 + 交互内容避开

若设计要求背景图铺满屏幕边缘，但交互内容避开安全区：

```dart
import 'package:flutter/material.dart';

class FullScreenBackgroundPage extends StatelessWidget {
  const FullScreenBackgroundPage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      // 不设置 appBar，自己处理顶部
      body: Stack(
        children: [
          // 背景图铺满整个 Scaffold.body，包括安全区外
          Positioned.fill(
            child: Image.asset(
              'assets/background.jpg',
              fit: BoxFit.cover,
            ),
          ),
          // 交互内容包在 SafeArea 中
          SafeArea(
            child: Column(
              children: [
                // 自定义顶栏（替代 AppBar）
                Padding(
                  padding: const EdgeInsets.all(16.0),
                  child: Row(
                    mainAxisAlignment: MainAxisAlignment.spaceBetween,
                    children: [
                      Text('My App', style: TextStyle(fontSize: 20, color: Colors.white)),
                      IconButton(
                        icon: Icon(Icons.menu, color: Colors.white),
                        onPressed: () {},
                      ),
                    ],
                  ),
                ),
                Expanded(
                  child: Center(
                    child: ElevatedButton(
                      onPressed: () {},
                      child: const Text('Click Me'),
                    ),
                  ),
                ),
              ],
            ),
          ),
        ],
      ),
    );
  }
}
```

### 3. 只避开某一侧（如只避开底部）

`SafeArea` 可以通过参数禁用某一侧：

```dart
SafeArea(
  top: false,     // 不避开顶部（如背景图延伸到刘海后面）
  bottom: true,   // 只避开底部 Home 指示条
  left: false,    // 不避开左侧
  right: false,   // 不避开右侧
  child: MyContent(),
)
```

### 4. 在条件导入中处理（高级）

若应用同时支持移动端和桌面端，且希望在移动端启用 edge-to-edge，桌面端使用默认行为，可以通过条件导入为不同平台使用不同的 `index.html`：

**web/index.html**（桌面端，默认）：
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

**web/index_mobile.html**（移动端，edge-to-edge）：
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
```

然后在构建时指定：
```bash
# 桌面端构建
flutter build web

# 移动端构建（需手动替换 index.html）
flutter build web
cp web/index_mobile.html build/web/index.html
```

**注意**：Flutter 官方不直接支持多 `index.html` 构建，需要自行在 CI/CD 中处理。

### 5. 与现有 Web 页面集成

若 Flutter Web 应用嵌入到现有 HTML 页面中（通过 `<iframe>` 或 partial embedding），`viewport-fit=cover` 只影响顶层 HTML 文档的 `<meta>` 标签，不影响嵌入的 Flutter 应用。

在这种情况下，Flutter 应用的 `SafeArea` 会读取 `<iframe>` 的可视区域，通常已被外层页面处理好。

---

## 🔗 相关资源

### 官方文档（已核对，2026-12-06）

- **Flutter 3.50 Breaking Change 指南**：https://docs.flutter.dev/release/breaking-changes/viewport-fit-cover-safe-area
- **Flutter Web 发布文档（Mobile browser viewport and SafeArea 一节）**：https://docs.flutter.dev/deployment/web
- **SafeArea 与 MediaQuery 概念页**：https://docs.flutter.dev/ui/adaptive-responsive/safearea-mediaquery

### 本仓库相关工作流

- **Flutter Web Wasm 与缓存**：[flutter-web-wasm-and-caching.md](flutter-web-wasm-and-caching.md) — Wasm 编译、`--web-content-hash` 缓存破坏、JS interop 审计迁移（构建与部署层面）
- **Semantics 无障碍**：[semantics-accessibility.md](semantics-accessibility.md) — 无障碍语义标签与测试（`SafeArea` 是视觉遮挡问题,不是 Semantics 问题）

### 配套提示词

- **审计提示词**：[prompts/web/audit-viewport-fit-and-safearea.md](../prompts/web/audit-viewport-fit-and-safearea.md)
- **迁移提示词**：[prompts/web/migrate-viewport-fit-cover-safearea.md](../prompts/web/migrate-viewport-fit-cover-safearea.md)

### 相关 Issue / PR（仅供参考）

- **Issue 84833**：https://github.com/flutter/flutter/issues/84833
- **PR 191647**：https://github.com/flutter/engine/pull/191647

---

## 📝 总结

Flutter 3.50 的 `viewport-fit=cover` breaking change 是一项提升移动 Web 体验的重要更新，但需要开发者主动适配。核心原则：

1. **先判断后改**：检查 `web/index.html` 是否含 `viewport-fit=cover`，明确是否受影响
2. **选择合适路径**：edge-to-edge + SafeArea（全屏设计），或移除 viewport-fit=cover（安全区内）
3. **用 SafeArea 包装交互内容**：让 Flutter 自动处理安全区 inset，而非手动计算 padding
4. **在目标设备验证**：移动浏览器（真机或模拟器）实测，确认无遮挡

**不要**：

- ❌ 不要在桌面浏览器上验证后就认为没问题（移动设备才有刘海/Home 指示条）
- ❌ 不要把 `SafeArea` 包在 `Scaffold` 外（`AppBar` 本身已处理顶部安全区）
- ❌ 不要重复包装 `SafeArea`（会导致留白过多）
- ❌ 不要把 `SafeArea` 误认为是 Semantics 无障碍功能（它只是视觉布局辅助）

**先审计，再迁移，确保每一步都在目标设备上验证通过。**

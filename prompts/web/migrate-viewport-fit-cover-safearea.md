# 提示词：迁移 viewport-fit=cover 与 SafeArea

**用途**：根据审计结果选择的迁移路径（保持 edge-to-edge + SafeArea，或移除 viewport-fit=cover），生成可落地的修改代码、配置变更，并提供详细验证说明。

---

## 📋 适用场景

- 审计完成后，确定了迁移路径（路径 A：保持全屏，或路径 B：回到安全区内）
- 需要生成具体的 Before/After 代码对比
- 需要验证修改后的应用在移动浏览器上显示正确

---

## 📥 输入要求

在 Cursor 中准备以下上下文：

1. **审计结果**：已完成审计（见 [audit-viewport-fit-and-safearea.md](audit-viewport-fit-and-safearea.md)），明确选择的迁移路径

2. **当前根布局代码**：打开 `lib/main.dart`、`lib/app.dart` 或其它包含 `Scaffold` 的文件

3. **web/index.html**：若选择路径 B（移除 viewport-fit=cover），准备修改该文件

---

## 🎯 提示词模板

根据选择的迁移路径使用对应的模板：

---

### 路径 A：保持 edge-to-edge + 包装 SafeArea

```markdown
我要保持 Flutter Web 应用的 edge-to-edge 渲染（`viewport-fit=cover`），请帮我包装 `SafeArea` 避开移动浏览器的刘海/挖孔/Home 指示条。

**当前根布局代码**（`lib/main.dart` 或类似文件）：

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
      floatingActionButton: FloatingActionButton(
        onPressed: () {},
        child: const Icon(Icons.add),
      ),
    );
  }
}
```

**要求**：

1. 在 `Scaffold.body` 外包装 `SafeArea`，确保 `body` 内容避开刘海/挖孔/Home 指示条
2. **不要**在 `Scaffold` 整体外包装 `SafeArea`（`AppBar` 本身已处理顶部安全区）
3. 若有 `bottomNavigationBar`，单独包装，避免 Home 指示条遮挡图标
4. 若有 `floatingActionButton`，也单独包装
5. 给出完整的 Before/After 代码对比
6. 若有特殊需求（如背景图需要铺到边缘，但文字避开），也说明如何实现

**特殊布局需求**（可选）：

[若有特殊需求，在此说明]

示例：
- 我有一个全屏背景图，希望背景铺满边缘，但文字内容避开刘海
- 我的底部导航栏需要半透明效果，不能有额外的白色 padding

**输出格式**：

## 迁移代码

### Before（当前代码）

```dart
// lib/main.dart
// [粘贴原始代码]
```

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
      // ✅ 包装 body 在 SafeArea 中，避开刘海和底部 Home 指示条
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
      // ✅ BottomNavigationBar 单独包装，避免 Home 指示条遮挡图标
      bottomNavigationBar: SafeArea(
        child: BottomNavigationBar(
          items: const [
            BottomNavigationBarItem(icon: Icon(Icons.home), label: 'Home'),
            BottomNavigationBarItem(icon: Icon(Icons.settings), label: 'Settings'),
          ],
        ),
      ),
      // ✅ FloatingActionButton 单独包装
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

### 修改说明

**关键变更**：

1. **Scaffold.body**：
   - 包装在 `SafeArea` 中，自动避开顶部刘海/挖孔和底部 Home 指示条
   - `AppBar` 本身已处理顶部安全区，所以不需要在 `Scaffold` 外再包 `SafeArea`

2. **bottomNavigationBar**：
   - 单独包装在 `SafeArea` 中，避免底部导航栏图标被 Home 指示条遮挡
   - 若导航栏有背景色，`SafeArea` 会在导航栏上方添加 padding，背景色仍然延伸到屏幕底部

3. **floatingActionButton**：
   - 单独包装，避免浮动按钮被 Home 指示条遮挡

**SafeArea 工作原理**：

- `SafeArea` 会读取 `MediaQuery.paddingOf(context)` 获取安全区 inset
- 自动在子 Widget 周围添加 `Padding`，避开设备的刘海/挖孔/Home 指示条/圆角等
- 在桌面浏览器上，所有 inset 为 0，不影响布局

**可选参数**（若需更精细控制）：

```dart
SafeArea(
  top: true,      // 避开顶部（默认 true）
  bottom: true,   // 避开底部（默认 true）
  left: true,     // 避开左侧（默认 true）
  right: true,    // 避开右侧（默认 true）
  child: MyContent(),
)
```

示例：若背景图需要延伸到顶部刘海后面，但文字避开：

```dart
body: Stack(
  children: [
    // 背景图铺满整个 body，包括安全区外
    Positioned.fill(
      child: Image.asset('assets/background.jpg', fit: BoxFit.cover),
    ),
    // 文字内容包在 SafeArea 中
    SafeArea(
      child: Center(
        child: Text('Hello, World!'),
      ),
    ),
  ],
)
```

### 验证步骤

1. 应用上述修改到 `lib/main.dart`
2. 确保 `web/index.html` 仍然保留 `viewport-fit=cover`：
   ```bash
   grep "viewport" web/index.html
   # 应输出：<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
   ```
3. 重新运行应用：
   ```bash
   # 在 Chrome 开发者工具设备模式下测试（推荐）
   flutter run -d chrome --profile
   # 在浏览器开发者工具中，点击设备工具栏图标（Ctrl+Shift+M / Cmd+Shift+M）
   # 选择 iPhone 14 Pro、Pixel 7 等有刘海/挖孔/Home 指示条的设备
   ```
   或在真机上测试：
   ```bash
   flutter run -d web-server --web-port 8080 --web-hostname 0.0.0.0
   # 然后在手机浏览器（iOS Safari 或 Android Chrome）访问 http://<你的电脑IP>:8080
   ```
4. 视觉检查：
   - [ ] 顶部 AppBar 标题不被刘海/挖孔遮挡
   - [ ] `body` 内容（文字、按钮）不被刘海或 Home 指示条遮挡
   - [ ] 底部导航栏图标不被 Home 指示条遮挡，可正常点击
   - [ ] 浮动按钮不被 Home 指示条遮挡，可正常点击
   - [ ] 背景（若有）仍然铺满屏幕边缘（edge-to-edge 效果）
5. 若仍有问题：
   - 检查 `SafeArea` 包装位置是否正确（不要重复包装）
   - 检查是否在 `Scaffold` 外也包了 `SafeArea`（会导致留白过多）
   - 追问 AI 并粘贴当前代码

### 注意事项

- **不要在 `Scaffold` 外包装 `SafeArea`**：`AppBar` 本身已经处理了顶部安全区（会延伸到刘海后面，标题文字自动避开），在 `Scaffold` 外再包会导致顶部多余的留白
- **不要重复包装**：若父 Widget 已包 `SafeArea`，子 Widget 不需要再包（`SafeArea` 会修改 `MediaQuery` 让子 Widget 认为 padding 为零）
- **桌面浏览器上也无害**：`SafeArea` 在桌面浏览器上会读取 zero padding，不影响布局，所以不需要条件判断
```

---

### 路径 B：移除 viewport-fit=cover

```markdown
我要将 Flutter Web 应用回退到默认的安全区内渲染，不再使用 edge-to-edge。

**当前 `web/index.html` 的 viewport 配置**：

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
```

**要求**：

1. 给出修改后的 viewport 配置（移除 `viewport-fit=cover`）
2. 确认是否需要修改 Dart 代码（如之前为了应对这个问题添加的 `SafeArea`）
3. 提供验证步骤

**输出格式**：

## 迁移代码

### Before（当前配置）

**web/index.html**：
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
```

### After（移除 viewport-fit=cover）

**web/index.html**：
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

### 修改说明

**关键变更**：

1. **移除 `viewport-fit=cover` 属性**：
   - 浏览器会使用默认的 `viewport-fit=contain`
   - 应用内容会被浏览器自动约束在安全区内，不会延伸到刘海/挖孔/Home 指示条后面
   - Flutter Web 引擎会将 `FlutterView.viewPadding` 报告为 `ViewPadding.zero`

2. **Dart 代码是否需要修改**：
   - 若之前**未添加** `SafeArea`：**无需修改** Dart 代码
   - 若之前**已添加** `SafeArea` 只是为了应对这个问题：
     - 可以考虑**移除**（让代码更简洁）
     - 也可以**保留**（`SafeArea` 会读取 zero padding 并不添加额外间距，无害）

**推荐做法**：保留现有的 `SafeArea`（若有），因为：
- 对布局无影响（padding 为零）
- 若将来重新启用 `viewport-fit=cover`，不需要再改代码
- 对代码可读性影响小

### 验证步骤

1. 应用上述修改到 `web/index.html`
2. **清除浏览器缓存**（重要！否则可能仍加载旧的 `index.html`）：
   - Chrome / Edge：Ctrl+Shift+R（Windows/Linux）或 Cmd+Shift+R（Mac）硬刷新
   - 或打开开发者工具 → 右键刷新按钮 → 清空缓存并硬性重新加载
3. 重新运行应用：
   ```bash
   # 先停止当前运行
   # 重新编译并运行
   flutter run -d chrome --profile
   ```
   或在真机上测试：
   ```bash
   flutter run -d web-server --web-port 8080 --web-hostname 0.0.0.0
   # 然后在手机浏览器访问 http://<你的电脑IP>:8080
   ```
4. 视觉检查：
   - [ ] 应用内容在浏览器安全区内渲染，不延伸到屏幕边缘
   - [ ] 刘海/挖孔/Home 指示条后面是浏览器默认背景（通常是白色或黑色）
   - [ ] 顶部、底部、左右所有控件可见、可点击
   - [ ] 在移动设备模拟器（如 iPhone 14 Pro）和真机上均正常
5. 若修改未生效：
   - 确认 `web/index.html` 文件已保存
   - 再次清除浏览器缓存
   - 检查开发者工具 Network 标签，确认 `index.html` 是否重新加载（Status 200，而非 304 缓存）
   - 若仍未生效，停止 `flutter run` 并重新启动

### 注意事项

- **一定要清除浏览器缓存**：`index.html` 是应用入口文件，浏览器可能缓存了旧版本
- **桌面浏览器看不出区别**：桌面浏览器无刘海/Home 指示条，`viewport-fit=contain` 和 `viewport-fit=cover` 效果相同，必须在移动设备上测试
- **不影响其它 Web 特性**：移除 `viewport-fit=cover` 不影响 Wasm 编译、缓存策略、PWA 等其它 Web 特性
```

---

## ✅ 验证输出质量

AI 输出应包含：

- [ ] 完整的 Before/After 代码对比（路径 A：Dart 代码；路径 B：`web/index.html`）
- [ ] 明确的修改说明（为什么这样改，`SafeArea` 包装位置的理由）
- [ ] 可执行的验证步骤（在移动设备或开发者工具设备模式下测试）
- [ ] 视觉检查清单（顶部、底部、左右是否被遮挡）
- [ ] 常见问题排查（如浏览器缓存、`SafeArea` 位置不当）

若 AI 只给出简单的"加个 SafeArea"而无详细说明，追问：

```markdown
请给出完整的 Before/After 代码对比，包括：
1. 在 `Scaffold.body` 外如何包装 `SafeArea`？
2. 若有 `bottomNavigationBar` 或 `floatingActionButton`，如何处理？
3. 为什么不在 `Scaffold` 外包装 `SafeArea`？（`AppBar` 已处理顶部）
4. 给出可复制的验证命令和检查清单
```

---

## 🔗 相关资源

- Flutter Web viewport-fit=cover 工作流：[workflows/web-viewport-fit-cover-safearea.md](../../workflows/web-viewport-fit-cover-safearea.md)
- 审计提示词：[audit-viewport-fit-and-safearea.md](audit-viewport-fit-and-safearea.md)
- Flutter 官方 breaking change 指南：[https://docs.flutter.dev/release/breaking-changes/viewport-fit-cover-safe-area](https://docs.flutter.dev/release/breaking-changes/viewport-fit-cover-safe-area)
- SafeArea API 文档：[https://api.flutter.dev/flutter/widgets/SafeArea-class.html](https://api.flutter.dev/flutter/widgets/SafeArea-class.html)

---

**先审计确定路径，再迁移落地，确保每一步都在目标设备上验证通过。**

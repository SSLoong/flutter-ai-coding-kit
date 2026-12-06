# 提示词：审计 viewport-fit=cover 与 SafeArea 兼容性

**用途**：检查 `web/index.html` 的 viewport 配置、Flutter SDK 版本、根布局是否已用 SafeArea，判断项目是否受 Flutter 3.50 breaking change 影响，列出需要迁移的位置，给出明确的迁移路径建议。

---

## 📋 适用场景

- 现有 Flutter Web 项目升级到 Flutter 3.50+，检查是否受 `viewport-fit=cover` breaking change 影响
- 在移动浏览器（iOS Safari、Android Chrome）上发现控件被刘海/挖孔/Home 指示条遮挡
- 新项目计划启用 edge-to-edge 设计，提前审计布局兼容性
- 检查根布局是否正确使用了 `SafeArea` 或 `MediaQuery.paddingOf`

---

## 📥 输入要求

在 Cursor 中准备以下上下文：

1. **web/index.html**：打开文件，或运行以下命令并粘贴输出
   ```bash
   grep "viewport" web/index.html
   ```

2. **Flutter 版本信息**：运行以下命令并粘贴输出
   ```bash
   flutter --version
   ```

3. **根布局代码**：打开 `lib/main.dart`、`lib/app.dart` 或其它包含 `MaterialApp`、`Scaffold` 的文件

4. **视觉检查结果**（可选但强烈建议）：在移动设备或浏览器开发者工具的设备模式（如 iPhone 14 Pro、Pixel 7）下运行应用，观察是否有遮挡

---

## 🎯 提示词模板

```markdown
我要审计 Flutter Web 项目在 Flutter 3.50 下的 viewport-fit=cover 与 SafeArea 兼容性。

**Flutter 版本**：

[运行 `flutter --version` 并粘贴结果]

示例：
```
Flutter 3.50.0 • channel stable • https://github.com/flutter/flutter.git
Framework • revision abcdef123456 (2026-11-11 12:00:00 -0800)
Engine • revision 1234567890ab
Tools • Dart 3.8.0 • DevTools 2.40.0
```

**web/index.html viewport 配置**：

[运行 `grep "viewport" web/index.html` 并粘贴结果，或直接粘贴该行代码]

示例：
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
```

或
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

**根布局代码**（`lib/main.dart` 或类似文件）：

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

**视觉检查结果**（在移动浏览器或开发者工具设备模式下）：

[可选但强烈建议填写]

示例：
- 在 iPhone 14 Pro 模拟器（Chrome DevTools）上测试
- 顶部 AppBar 的标题文字被刘海遮挡了约 20px
- 底部 BottomNavigationBar 的图标被 Home 指示条覆盖，点击困难
- 左右内容正常，无圆角裁切

或
- 在 Chrome 桌面浏览器测试，无明显问题（但桌面无刘海/Home 指示条，不代表移动端没问题）

**分析要求**：

1. **判断是否受影响**：
   - 项目是否包含 `viewport-fit=cover`？
   - Flutter 版本是否 ≥ 3.50？
   - 若两者都满足，项目**已受影响或将受影响**

2. **检查当前布局**：
   - 根布局是否已使用 `SafeArea`？
   - `SafeArea` 位置是否正确（通常在 `Scaffold.body` 或 `bottomNavigationBar` 包装，而非 `Scaffold` 外）？
   - 是否有其它可能被遮挡的控件（如 `FloatingActionButton`、顶部自定义栏）？

3. **给出迁移路径建议**：
   - **保持 edge-to-edge + 包装 SafeArea**：若设计要求背景图铺满边缘，或希望利用全屏空间
   - **移除 viewport-fit=cover**：若设计不需要 edge-to-edge，或不想维护安全区适配
   - 明确哪些文件需要修改

4. **列出待办清单**：
   - 需要修改的文件路径
   - 需要包装 `SafeArea` 的具体 Widget 位置
   - 验证步骤（如何在移动设备上测试）

**输出格式**：

## 审计结果

### 配置检查

- **web/index.html 包含 `viewport-fit=cover`**：**是 / 否**
- **Flutter 版本**：**3.50+ / 其它版本（3.xx.x）**
- **是否受影响**：**是（已受或将受）/ 否（无影响）**

### 布局检查

**根布局结构**：
- `MaterialApp` → `MyHomePage` (Scaffold)
- `Scaffold.appBar`：AppBar（已有）
- `Scaffold.body`：Center → Column（**未包装 SafeArea**）
- `Scaffold.bottomNavigationBar`：BottomNavigationBar（**未包装 SafeArea**）
- [根据实际代码列出]

**SafeArea 使用情况**：
- **当前是否使用 SafeArea**：**是 / 否**
- 若使用，位置是否正确：**正确 / 位置不当（如包在 Scaffold 外）**

### 视觉问题清单

[基于提供的视觉检查结果，或推断可能的问题]

1. **顶部**：AppBar 标题可能被刘海/挖孔遮挡（若未用 SafeArea）
2. **底部**：BottomNavigationBar 图标可能被 Home 指示条遮挡（若未用 SafeArea）
3. **左右**：通常无问题（除非设备有特殊圆角或折叠屏）

[若用户提供了实测结果，直接引用]

### 迁移建议

**推荐路径**：

[根据以下条件判断]

**条件 1**：设计要求背景铺满边缘、或明确需要 edge-to-edge
→ **推荐：保持 `viewport-fit=cover` + 包装 SafeArea**

**条件 2**：设计不需要全屏、或不想维护安全区适配
→ **推荐：移除 `viewport-fit=cover`**

**理由**：[基于项目布局、设计需求、当前代码复杂度给出具体理由]

示例：
- 项目有全屏背景图，需要延伸到屏幕边缘 → 保持 cover + SafeArea
- 项目只有简单列表页面，无全屏需求 → 移除 cover，更简单

**待修改文件**：

[若选择保持 edge-to-edge]
1. `web/index.html`：**无需修改**（保留 `viewport-fit=cover`）
2. `lib/main.dart`（或根布局文件）：
   - 在 `Scaffold.body` 外包装 `SafeArea`
   - 在 `Scaffold.bottomNavigationBar` 外包装 `SafeArea`（若有）
   - 在 `Scaffold.floatingActionButton` 外包装 `SafeArea`（若有）

[若选择移除 viewport-fit=cover]
1. `web/index.html`：移除 `viewport-fit=cover` 属性
2. `lib/main.dart`：**无需修改**（或移除不必要的 SafeArea）

### 待办清单

#### 路径 A：保持 edge-to-edge + SafeArea

- [ ] 保持 `web/index.html` 的 `viewport-fit=cover`
- [ ] 修改 `lib/main.dart`，在 `Scaffold.body` 外包装 `SafeArea`
- [ ] 修改 `lib/main.dart`，在 `bottomNavigationBar` 外包装 `SafeArea`
- [ ] 若有 `floatingActionButton`，也包装 `SafeArea`
- [ ] 在移动设备或开发者工具设备模式（iPhone 14 Pro、Pixel 7）下验证
- [ ] 确认顶部、底部控件不被遮挡

#### 路径 B：移除 viewport-fit=cover

- [ ] 修改 `web/index.html`，移除 `viewport-fit=cover` 属性
- [ ] 清除浏览器缓存或硬刷新（Ctrl+Shift+R / Cmd+Shift+R）
- [ ] 在移动设备或开发者工具设备模式下验证
- [ ] 确认应用内容在安全区内，无遮挡

### 验证步骤

1. 应用修改（根据选择的路径）
2. 运行应用：
   ```bash
   # 在 Chrome 开发者工具设备模式下测试
   flutter run -d chrome --profile
   # 或在真机浏览器测试
   flutter run -d web-server --web-port 8080 --web-hostname 0.0.0.0
   # 然后在手机浏览器访问 http://<你的电脑IP>:8080
   ```
3. 在设备模式或真机上打开应用
4. 检查：
   - 顶部内容（AppBar 标题、图标）不被刘海/挖孔遮挡
   - 底部内容（导航栏图标、浮动按钮）不被 Home 指示条遮挡
   - 交互控件可正常点击
5. 若仍有问题，检查 `SafeArea` 位置或追问 AI

### 结论

✅ **受影响，需要迁移**：项目包含 `viewport-fit=cover` 且 Flutter 版本 ≥ 3.50（或即将升级），建议 [路径 A / 路径 B]

或

❌ **不受影响**：项目未包含 `viewport-fit=cover`，Flutter 3.50 breaking change 无破坏性影响，行为保持一致

或

⚠️ **潜在风险**：项目当前 Flutter 版本 < 3.50，但 `web/index.html` 包含 `viewport-fit=cover`，升级到 3.50+ 后会受影响，建议提前规划迁移
```

---

## ✅ 验证输出质量

AI 输出应包含：

- [ ] 明确判断是否受 Flutter 3.50 breaking change 影响（基于 viewport 配置和 Flutter 版本）
- [ ] 检查根布局是否已使用 `SafeArea`，以及使用位置是否正确
- [ ] 给出清晰的迁移路径建议（保持 edge-to-edge 还是移除 viewport-fit=cover），并说明理由
- [ ] 列出需要修改的具体文件路径和 Widget 位置（不要只说"优化布局"）
- [ ] 提供可执行的验证步骤（在移动设备或开发者工具设备模式下测试）

若 AI 只给出空泛建议（如"优化兼容性"、"考虑使用 SafeArea"），追问：

```markdown
请明确指出：
1. 我的项目是否受 Flutter 3.50 breaking change 影响？（基于 viewport 配置和版本）
2. 推荐哪条迁移路径？（保持 edge-to-edge + SafeArea，还是移除 viewport-fit=cover）
3. 需要修改哪些文件？（具体文件路径）
4. 在哪些 Widget 外包装 `SafeArea`？（如 `Scaffold.body`、`bottomNavigationBar`）
5. 给出可复制的验证命令和检查清单
```

---

## 🔗 相关资源

- Flutter Web viewport-fit=cover 工作流：[workflows/web-viewport-fit-cover-safearea.md](../../workflows/web-viewport-fit-cover-safearea.md)
- 迁移落地提示词：[migrate-viewport-fit-cover-safearea.md](migrate-viewport-fit-cover-safearea.md)
- Flutter 官方 breaking change 指南：[https://docs.flutter.dev/release/breaking-changes/viewport-fit-cover-safe-area](https://docs.flutter.dev/release/breaking-changes/viewport-fit-cover-safe-area)
- SafeArea 与 MediaQuery 概念：[https://docs.flutter.dev/ui/adaptive-responsive/safearea-mediaquery](https://docs.flutter.dev/ui/adaptive-responsive/safearea-mediaquery)

---

**先审计，再决策，确保每一步都有明确目标和验证方法。**

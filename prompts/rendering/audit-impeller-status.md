# 审计项目 Impeller 配置状态

**用于检查项目中已有的 Impeller 开关配置，判断默认渲染器并给出升级建议**

---

## 📋 适用场景

- 升级 Flutter 版本前评估 Impeller 兼容性
- 检查项目中是否有过期或错误的 Impeller 配置
- 判断各平台当前使用的渲染器（Impeller vs Skia）
- 为升级到 Flutter 3.47+ 做准备

---

## 🎯 输入要求

提供以下信息：

1. **Flutter 版本**：
   ```bash
   flutter --version
   ```
   复制完整输出

2. **目标平台**：
   列出项目支持的平台（如：iOS, Android, macOS, Windows, Linux, Web）

3. **现有配置检查**：
   ```bash
   # macOS
   grep -r "FLTEnableImpeller" macos/ 2>/dev/null || echo "未找到配置"
   
   # Windows
   grep -r "set_impeller_switch" windows/ 2>/dev/null || echo "未找到配置"
   
   # Linux
   grep -r "set_enable_impeller" linux/ 2>/dev/null || echo "未找到配置"
   
   # Android
   grep -r "EnableImpeller" android/ 2>/dev/null || echo "未找到配置"
   
   # iOS（iOS 无法禁用，不应有配置）
   grep -r "EnableImpeller\|FLTEnableImpeller" ios/ 2>/dev/null || echo "未找到配置"
   ```
   复制所有输出结果

4. **计划升级的版本**（可选）：
   如计划升级到特定版本（如 Flutter 3.47 或 3.50），请说明

---

## 📝 提示词模板

```markdown
我的项目当前 Flutter 版本是：

[粘贴 flutter --version 输出]

目标平台包括：[列出平台，如：iOS, Android, macOS, Windows]

现有 Impeller 配置检查结果：

**macOS**:
[粘贴 grep 输出或"未找到配置"]

**Windows**:
[粘贴 grep 输出或"未找到配置"]

**Linux**:
[粘贴 grep 输出或"未找到配置"]

**Android**:
[粘贴 grep 输出或"未找到配置"]

**iOS**:
[粘贴 grep 输出或"未找到配置"]

[可选] 我计划升级到：Flutter [版本号]

---

请分析：

1. **当前状态**：在当前版本下，各目标平台默认使用 Impeller 还是 Skia？
2. **配置审查**：我的项目代码中是否已有 Impeller 开关配置？这些配置是否正确、是否过期？
3. **潜在问题**：
   - iOS 是否错误配置了禁用 Impeller 的代码（iOS 无法禁用）？
   - 配置语法是否正确（如 Info.plist 格式、C++ 函数调用）？
   - 是否有多余或冲突的配置？
4. **升级影响**（如计划升级）：升级到目标版本后，各平台的默认渲染器会如何变化？
5. **验证清单**：给出升级后必须验证的检查项（哪些平台会切换到 Impeller）

输出格式：

## 渲染器状态分析

### 当前版本：Flutter [版本]

| 平台 | 默认渲染器 | 能否切回 Skia | 说明 |
|------|-----------|-------------|------|
| iOS | ... | ... | ... |
| Android | ... | ... | ... |
| macOS | ... | ... | ... |
| Windows | ... | ... | ... |
| Linux | ... | ... | ... |
| Web | ... | ... | ... |

### 现有配置检查

[列出发现的配置，逐条评估正确性]

### 潜在问题

[列出发现的问题，如过期配置、错误配置]

### 升级后变化（如适用）

[说明升级后各平台的默认渲染器变化]

### 建议行动

[给出具体的验证步骤和清理建议]
```

---

## ✅ 验证步骤

1. **粘贴所有必需信息**（Flutter 版本、平台、grep 输出）
2. **让 AI 分析**，获得渲染器状态报告
3. **检查 AI 输出**：
   - [ ] 各平台的默认渲染器判断是否基于官方文档
   - [ ] 已有配置是否被正确识别（位置、语法）
   - [ ] iOS 是否被标记为"无法禁用 Impeller"
   - [ ] 升级影响是否明确（哪些平台会切换）
4. **清理过期配置**（如 AI 建议）：
   - 移除 iOS 中任何尝试禁用 Impeller 的代码（无效且不受支持）
   - 更正语法错误的配置
   - 删除多余或冲突的配置

---

## 🤔 常见问题

### Q1: AI 说 iOS 可以禁用 Impeller？
**A**: ❌ **这是错误的**。如果 AI 给出这样的结论，请追问并指出：
```markdown
请重新检查：iOS 能否禁用 Impeller？

根据官方文档（https://docs.flutter.dev/perf/impeller）："Impeller is the only supported rendering engine on iOS with no ability to switch to Skia"。

请更正你的分析。
```

---

### Q2: AI 建议在所有平台禁用 Impeller？
**A**: ⚠️ **不推荐**。除非有明确的阻塞性回归，否则应优先使用 Impeller。请追问：
```markdown
为什么建议禁用 Impeller？请说明具体原因。

如果没有已知的回归问题，我希望优先使用 Impeller（官方未来方向）。
```

---

### Q3: 配置文件路径找不到？
**A**: 
- **macOS**：`macos/Runner/Info.plist`
- **Windows**：`windows/runner/main.cpp`
- **Linux**：`linux/runner/my_application.cc`
- **Android**：`android/app/src/main/AndroidManifest.xml`

如果项目目录结构不同，请调整 grep 路径。

---

## 🔗 相关资源

- 官方文档：[Impeller rendering engine](https://docs.flutter.dev/perf/impeller)
- 完整工作流：[Impeller 桌面默认渲染器验证与临时回退](../../workflows/impeller-desktop-default.md)
- 对比测试提示词：[compare-and-report-impeller.md](./compare-and-report-impeller.md)

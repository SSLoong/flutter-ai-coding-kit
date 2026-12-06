# 审计 Android Platform View 用法与合成路径

**用途**：审计项目中的 Android Platform View 使用情况，判断当前合成模式与是否值得启用 HCPP。

---

## 📋 适用场景

- 项目包含 `webview_flutter`、`google_maps_flutter`、`camera`、广告 SDK 等原生视图插件
- 需要了解当前使用哪种平台视图合成策略（Texture layer / Hybrid composition）
- 判断是否值得启用 HCPP（Hybrid Composition++）以改善滚动、输入体验

---

## 📥 输入要求

在使用此提示词前，请在 Cursor 中：

1. **打开项目根目录**（包含 `pubspec.yaml`）
2. **确保以下文件可访问**：
   - `pubspec.yaml`（查看依赖插件）
   - `lib/` 下的 Dart 源码（搜索 Platform View 用法）
   - 可选：`android/app/src/main/AndroidManifest.xml`（查看现有配置）

---

## 💬 提示词模板

```markdown
审计我的 Flutter 项目中 Android Platform View 的用法：

## 任务

### 1. 搜索 Platform View 使用位置

请搜索以下关键字，列出所有使用位置（文件路径 + 代码片段）：

- `AndroidView`
- `PlatformViewLink`
- `AndroidViewSurface`

### 2. 识别插件

检查 `pubspec.yaml` 中是否包含以下常见插件（或其他嵌入原生视图的插件）：

- `webview_flutter`
- `google_maps_flutter`
- `camera`
- `video_player`
- `google_mobile_ads`
- 其他可能用到原生视图的插件

### 3. 判断当前合成模式

对于每个使用位置，判断：

- **Texture layer**（默认）：
  - 使用 `AndroidView` Widget
  - 或插件默认模式（如早期版本 `google_maps_flutter`）
  
- **Hybrid composition**：
  - 使用 `PlatformViewLink` + `AndroidViewSurface`
  - 或插件显式启用（如 `webview_flutter` 4.0+ 默认）

### 4. 评估是否值得启用 HCPP

考虑以下因素给出建议：

- **使用频率**：Platform View 是否在核心功能或高频页面使用？
- **已知问题**：是否有用户反馈滚动卡顿、撕裂、输入延迟？
- **设备占比**：项目目标设备中 Android API 34+ 占比是多少？（需查 Firebase Analytics 或 Google Play Console，若无数据则说明）
- **风险评估**：启用 HCPP 是 experimental 特性，是否可在小范围试验？

## 输出格式

请按以下格式输出：

\`\`\`markdown
## Platform View 使用清单

### 1. [组件/功能名称]（文件路径）

**代码片段**：
\`\`\`dart
// 粘贴相关代码
\`\`\`

- **当前合成模式**：[Texture layer / Hybrid composition / 未知]
- **插件版本**（若适用）：[如 webview_flutter 4.4.0]
- **表现**：[正常 / 有滚动撕裂 / 有输入延迟 / 其他问题]

### 2. [下一个使用位置]
...

---

## 判断结果

| 因素 | 评估 |
|------|------|
| 使用频率 | [高 / 中 / 低] |
| 已知问题 | [有滚动撕裂 / 有输入延迟 / 无明显问题] |
| API 34+ 设备占比 | [>80% / 50-80% / <50% / 未知] |
| 风险可控性 | [可小范围试验 / 需全量上线 / 高风险] |

**建议**：
- [ ] ✅ 建议启用 HCPP（理由：...）
- [ ] ⚠️ 可选启用（理由：...）
- [ ] ❌ 暂不建议（理由：...）

**下一步**：
- 若建议启用，参考 [workflows/android-hcpp-platform-views.md](../../workflows/android-hcpp-platform-views.md) Step 2 在本地验证
- 若存在问题但不确定原因，先用 [workflows/performance-timeline.md](../../workflows/performance-timeline.md) 排除应用层问题
\`\`\`
```

---

## ✅ 验证步骤

AI 输出后，人工确认：

1. **审计完整性**：
   - [ ] 已搜索所有 `AndroidView` / `PlatformViewLink` / `AndroidViewSurface` 使用
   - [ ] 已检查 `pubspec.yaml` 的相关插件
   - [ ] 对于每个使用位置，已识别合成模式

2. **建议合理性**：
   - [ ] 建议是否考虑了使用频率、已知问题、设备占比？
   - [ ] 若建议启用，是否有清晰的下一步（如本地验证、小范围试验）？
   - [ ] 若不建议，是否说明了原因（如无 Platform View 使用、API 34+ 占比低）？

3. **与工作流对齐**：
   - [ ] AI 是否引用了正确的工作流文档（`android-hcpp-platform-views.md` / `performance-timeline.md`）？
   - [ ] 若存在性能问题，是否建议先用 Timeline 排除应用层问题？

---

## 🤔 常见问题

### Q1: AI 说"未找到 Platform View 使用"，但我明确用了某插件？

**A**: 
- 部分插件可能在原生层实现 Platform View，Dart 层无明显关键字。
- 手动检查插件文档或源码，确认是否使用 Platform View。
- 常见插件默认行为：
  - `webview_flutter` 4.0+：默认 Hybrid composition
  - `google_maps_flutter`：默认 Texture layer（早期版本），可配置 Hybrid composition
  - `camera`：Texture layer
  - `video_player`：Texture layer（使用 TextureView）

### Q2: AI 判断合成模式为"未知"？

**A**: 
- 若插件未显式声明，可能需要查看插件源码或文档。
- 或在本地运行 `flutter run --enable-hcpp`，通过 logcat 观察实际行为。

### Q3: 如何查询 API 34+ 设备占比？

**A**: 
- **Firebase Analytics**：Audiences → 新建受众，条件为 "操作系统版本 >= Android 14"
- **Google Play Console**：统计信息 → Android 版本分布
- 若无数据，可参考 [Android Dashboards](https://developer.android.com/about/dashboards)（全球统计）

---

## 🔗 相关资源

- 工作流：[workflows/android-hcpp-platform-views.md](../../workflows/android-hcpp-platform-views.md)
- 配套提示词：[prompts/platform-views/enable-and-verify-hcpp.md](enable-and-verify-hcpp.md)
- 官方文档：[Flutter Platform Views](https://docs.flutter.dev/platform-integration/android/platform-views)

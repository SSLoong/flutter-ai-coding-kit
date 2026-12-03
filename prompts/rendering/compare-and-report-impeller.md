# 对比 Impeller vs Skia 并准备官方提单

**用于对比测试 Impeller 和 Skia 的渲染差异，并生成符合 Flutter 官方要求的 GitHub issue**

---

## 📋 适用场景

- 升级到 Flutter 3.47+ 后发现桌面应用渲染异常
- 对比验证 Impeller 和 Skia 的视觉保真度或性能差异
- 准备向 Flutter 官方提交 Impeller 回归问题的 issue
- 判断差异是正常（如 Wide Gamut Color）还是回归

---

## 🎯 输入要求

完成对比测试后，提供以下信息：

1. **测试环境**：
   - Flutter 版本（`flutter --version` 完整输出）
   - 操作系统（版本号，如 macOS 14.5）
   - 设备信息：
     - 芯片型号（如 Apple M2 Pro, Intel Core i7-12700K）
     - GPU 型号（如 Apple M2 Pro 16-core GPU, NVIDIA GeForce RTX 3080）
     - 显示器信息（是否支持 Wide Gamut，分辨率）

2. **对比测试结果**：
   - **Skia 表现**：用 `flutter run --no-enable-impeller` 运行后的观察结果
   - **Impeller 表现**：用默认配置运行后的观察结果
   - **截图/录屏**：保存对比材料（命名：`skia-场景名.png` 和 `impeller-场景名.png`）

3. **问题描述**：
   - 简短描述发现的差异（如：模糊效果不一致、颜色更鲜艳、动画卡顿）
   - 是否阻塞应用发布

4. **Timeline 数据**（如有性能问题）：
   - DevTools Performance 录制的关键指标
   - 或导出的 Timeline JSON 文件

---

## 📝 提示词模板（阶段一：分析差异）

```markdown
我在 Flutter 3.47+ 下对比测试了 Impeller 和 Skia，以下是结果：

**测试环境**：
- Flutter 版本：
  [粘贴 flutter --version 输出]

- 操作系统：[如 macOS 14.5]
- 芯片：[如 Apple M2 Pro]
- GPU：[如 Apple M2 Pro 16-core GPU]
- 显示器：[是否支持 Wide Gamut，分辨率]

**对比测试结果**：

### 场景 1：[场景名称，如"首页轮播动画"]
- **Skia 表现**：[描述，如"首次滑动有约 100-150ms 卡顿"]
- **Impeller 表现**：[描述，如"首次滑动流畅，无明显卡顿"]
- **视觉差异**：[无 / 有（详细描述）]
- **截图**：[附上截图文件名或链接]

### 场景 2：[场景名称]
- **Skia 表现**：...
- **Impeller 表现**：...
- **视觉差异**：...
- **截图**：...

[继续添加其他测试场景]

**Timeline 数据**（如有）：
- Skia 平均帧耗时：[如 12ms]
- Impeller 平均帧耗时：[如 10ms]
- UI 线程耗时差异：...
- Raster 线程耗时差异：...

**整体结论**：
[总结 Impeller 是否达到预期，是否有阻塞性问题]

---

请分析：

1. **差异分类**：上述差异中哪些属于正常范围（如 Wide Gamut Color 导致的颜色差异、shader 预编译带来的流畅度提升），哪些可能是 Impeller 的回归问题（regression）？

2. **根因推断**：对于可能的回归问题，推测可能的技术原因（如算法差异、Metal/Vulkan 后端问题）。

3. **需要提单吗**：判断是否需要向 Flutter 官方提交 issue？如果不需要（如是正常差异），请说明原因。

4. **临时回退建议**：是否建议临时禁用 Impeller？基于什么判断标准（如是否阻塞发布）？

输出格式：

## 对比分析结果

### 正常范围内的差异
[列出并解释]

### 需要关注的差异
[列出可能的回归问题]

### 是否需要提单？
[判断并说明理由]

### 是否需要临时回退？
[判断并说明理由]
```

---

## 📝 提示词模板（阶段二：生成 GitHub issue）

**仅在阶段一判断需要提单时使用**

```markdown
我需要向 Flutter 官方提交一个 Impeller 回归问题的 issue，请帮我整理提单材料。

**问题简述**：
[一句话描述问题，如"在 macOS 上使用 BackdropFilter 时，Impeller 的模糊半径明显小于 Skia"]

**复现环境**：
- Flutter 版本：
  [粘贴 flutter --version 输出]

- 操作系统：[如 macOS 14.5]
- 芯片：[如 Apple M2 Pro]
- GPU：[如 Apple M2 Pro 16-core GPU]
- 显示器：[支持 Wide Gamut / 仅 sRGB]

**复现步骤**：
1. [步骤 1]
2. [步骤 2]
3. [观察结果]

**对比结果**：
- **Skia**（`--no-enable-impeller`）：[描述或截图链接]
- **Impeller**（默认）：[描述或截图链接]

**最小可复现用例**：
[粘贴 main.dart 代码或 GitHub gist 链接]

[可选] **Timeline 数据**：
[粘贴关键指标或说明已附上 trace 文件]

---

请按照 Flutter 官方要求生成 GitHub issue，包括：

1. **Issue 标题**（必须带 `[Impeller]` 前缀）
2. **结构化正文**，包含以下部分：
   - 📝 Background（背景说明）
   - 🔄 Steps to Reproduce（复现步骤，含完整代码）
   - ✅ Expected Behavior（预期行为）
   - ❌ Actual Behavior（实际行为）
   - 🖥️ Device Information（设备详细信息）
   - 📊 Flutter Version（完整版本输出）
   - 📎 Attachments（需附上的文件清单）
3. **需要附上的文件清单**（截图、录屏、trace 等）

输出格式：Markdown 格式的完整 issue 正文（可直接复制到 GitHub）
```

---

## ✅ 验证步骤

### 阶段一：分析差异

1. **完成对比测试**（见[工作流 Step 2](../../workflows/impeller-desktop-default.md)）
2. **使用提示词模板（阶段一）**，粘贴所有必需信息
3. **检查 AI 输出**：
   - [ ] 是否明确区分了"正常差异"和"可能的回归"
   - [ ] Wide Gamut Color 相关差异是否被标记为正常（macOS）
   - [ ] 首帧流畅度提升是否被标记为正常（Impeller 优势）
   - [ ] 是否给出了明确的"是否需要提单"判断
4. **追问细节**（如 AI 判断不清）：
   ```markdown
   请再次确认：[具体差异] 是正常行为还是回归？
   
   如果是回归，请说明判断依据。
   如果是正常，请解释技术原因。
   ```

### 阶段二：生成提单（如需要）

1. **仅在阶段一判断需要提单时进行**
2. **准备最小可复现用例**（单独的 `main.dart` 或小项目）
3. **使用提示词模板（阶段二）**，提供问题详情
4. **检查 AI 输出**：
   - [ ] 标题是否包含 `[Impeller]` 前缀
   - [ ] 是否包含完整的复现步骤（代码可直接运行）
   - [ ] 是否包含设备和芯片详细信息
   - [ ] 是否列出需要附上的文件（截图、trace）
5. **手动完善**：
   - 在 GitHub 创建 issue：[https://github.com/flutter/flutter/issues](https://github.com/flutter/flutter/issues)
   - 复制 AI 生成的正文
   - 上传截图、录屏、trace 文件（压缩为 .zip）
6. **更新项目代码**（如临时回退了 Impeller）：
   - 在配置处添加注释，附上 issue 链接
   ```cpp
   // 临时禁用 Impeller（GitHub issue: https://github.com/flutter/flutter/issues/xxxxx）
   // TODO: 待官方修复后移除此配置（预计 Flutter 3.48+）
   fl_dart_project_set_enable_impeller(project, FALSE);
   ```

---

## 🤔 常见问题

### Q1: AI 说不需要提单，但我觉得是问题？
**A**: 追问并提供更多细节：
```markdown
我认为这是回归问题，因为：
[说明理由，如"用户反馈无法接受"、"与设计稿严重不符"]

请重新评估是否需要提单。如果仍不建议，请详细解释原因。
```

如果你仍然确信是问题，可以直接提单，AI 判断仅供参考。

---

### Q2: AI 生成的 issue 正文太简略？
**A**: 追问要求补充：
```markdown
请完善 issue 正文，确保包括：
1. 完整的 main.dart 代码（可直接运行）
2. 详细的设备信息（芯片、GPU 型号）
3. 对比截图说明（Skia vs Impeller）
4. 预期行为和实际行为的明确对比
```

---

### Q3: 最小可复现用例难以准备？
**A**: 
1. **优先级**：先用业务代码提单（包含完整项目），注明"暂未最小化"
2. **后续补充**：官方可能要求提供最小用例，届时再简化
3. **AI 辅助**：让 AI 帮你从业务代码中提取最小示例：
   ```markdown
   我的业务代码如下：[粘贴相关代码]
   
   请帮我提取最小可复现用例（单文件 main.dart），只保留复现问题的必要代码。
   ```

---

### Q4: Timeline 数据文件太大怎么办？
**A**: 
1. **压缩**：用 zip 压缩后附上（官方要求）
   ```bash
   zip performance-trace.zip timeline-data.json
   ```
2. **提取关键帧**：只保留异常帧的数据（手动编辑 JSON）
3. **仅上传摘要**：在 issue 中粘贴关键指标（帧耗时、UI/Raster 线程占用），注明"完整 trace 可按需提供"

---

### Q5: 提单后多久会有回复？
**A**: 
- **通常**：1-7 天内会有 Flutter 团队成员 triage
- **高优先级**：如标记为 P1（严重回归），可能更快
- **社区参与**：其他开发者可能先回复，提供 workaround 或确认复现

**建议**：
- 定期检查 issue 是否有回复（GitHub 会邮件通知）
- 如 2 周无回复，可礼貌地 ping（comment："Any updates on this issue?"）

---

### Q6: 官方要求提供更多信息怎么办？
**A**: 
- **及时响应**：通常会要求最小用例、更多设备测试、具体参数
- **再次使用 AI**：把官方要求粘贴给 AI，让它帮你准备补充材料：
  ```markdown
  官方在我的 issue 下回复：[粘贴回复内容]
  
  请帮我准备回复，包括：[按官方要求列出]
  ```

---

## 💡 最佳实践

1. **先分析后提单**
   - 不要因为轻微差异就立即提单
   - 确认是回归且影响用户体验后再提单

2. **提供高质量材料**
   - 最小可复现用例（越简单越好）
   - 清晰的对比截图（Skia vs Impeller 并排）
   - 详细的设备信息（芯片、GPU 型号）

3. **区分视觉差异和性能差异**
   - 视觉差异：附上对比截图
   - 性能差异：附上 Timeline 数据和帧耗时对比

4. **礼貌专业**
   - 使用礼貌用语（"I noticed..."、"Could you please..."）
   - 避免指责性语言（"Impeller 坏了"→"Impeller 的行为与 Skia 不一致"）

5. **持续跟进**
   - 定期检查 issue 进度
   - 官方修复后及时验证并反馈
   - 验证通过后移除临时 opt-out 配置

---

## 🔗 相关资源

- 官方 Issue 追踪：[Flutter GitHub Issues](https://github.com/flutter/flutter/issues)
- 搜索已知 Impeller 问题：[GitHub Issues with `[Impeller]`](https://github.com/flutter/flutter/issues?q=is%3Aissue+%5BImpeller%5D)
- 官方文档：[Impeller rendering engine](https://docs.flutter.dev/perf/impeller)
- 完整工作流：[Impeller 桌面默认渲染器验证与临时回退](../../workflows/impeller-desktop-default.md)
- 审计提示词：[audit-impeller-status.md](./audit-impeller-status.md)

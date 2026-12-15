# 提示词:场景方案边界映射

**用途**:给定具体产品场景,逐场景判定该用会话壳、事件协议、原生 GenUI(A2UI)、MCP Apps 还是确定性页面,而不是再做一次总会话壳选型

---

## 📋 适用场景

- 已完成对话方案总选型(已选定会话壳、是否用 GenUI、是否用事件协议)
- 需要落地到具体场景:哪些对话在会话壳里、哪些跳确定性页面、哪些需 GenUI、哪些需 MCP Apps
- 判断高风险操作(登录/支付/下单)的回跳边界
- 评估是否要把助手分发到外部 MCP 宿主(Claude / ChatGPT / VS Code)

---

## 📥 输入要求

在 Cursor 中准备:

1. **已选定的技术栈**(如:会话壳用 Flutter AI Toolkit、原生 GenUI 用 A2UI、事件协议用 AG-UI 或无)
2. **具体场景列表**(如:推荐酒店、查看详情、改行程、预订、登录)
3. **现有页面结构**(若有:详情页、预订页、支付页、登录页代码)
4. **产品边界**(哪些操作必须人确认)

---

## 💬 提示词模板

```markdown
我需要为以下具体场景判定技术边界,不是再做一次总选型,而是落地到每个场景该用哪一层。

**已选定技术栈**:
- 会话壳:[自研 / Flutter AI Toolkit / Stream / CopilotKit / 其它]
- 原生 GenUI:[A2UI / 无]
- 事件协议:[AG-UI / 自定义 / 无]
- 现有确定性页面:[列出已有页面,如登录页、详情页、支付页]

**具体场景**:
[列出需要判定的场景,例如:
1. AI 对话(推荐、问答)
2. 行程编辑(草案 vs 正式提交)
3. 酒店详情查看
4. 景区详情查看
5. 预订酒店
6. 支付
7. 登录
8. 是否要把助手分发到外部 MCP 宿主(Claude / ChatGPT / VS Code)]

**产品边界**:
- 哪些操作必须回正式 App 由人确认:[如登录、支付、正式下单]
- 哪些操作可以在对话里完成:[如推荐、查询、编辑草案]

---

**判定要求**:

1. **逐场景填表**:

   | 场景 | 会话壳 | 事件协议 | 原生 GenUI(A2UI) | MCP Apps | 确定性页面 | 是否必须回正式 App 由人确认 | 依据 |
   |------|-------|---------|----------------|----------|-----------|------------------------|------|
   | [场景 1] | [是/否] | [用/不用,若用填协议名] | [用/不用] | [用/不用] | [用/不用] | [是/否] | [为什么] |
   | [场景 2] | ... | ... | ... | ... | ... | ... | ... |
   | ... | ... | ... | ... | ... | ... | ... | ... |

   表格列说明:
   - **会话壳**:该场景的入口或回复是否在聊天窗口里(是/否)
   - **事件协议**:若在会话壳里,是否需要细粒度事件(如 AG-UI 的文本增量、工具调用、确认);填「用」或「不用」,若用填协议名
   - **原生 GenUI(A2UI)**:该场景是否需要 Agent 生成随上下文变化的交互界面;填「用」或「不用」
   - **MCP Apps**:该场景是否需要在外部 MCP 宿主(Claude / ChatGPT / VS Code)里显示交互 HTML;填「用」或「不用」
   - **确定性页面**:该场景是否跳转到固定结构页面;填「用」或「不用」,若用填页面名(如「酒店详情页」、「支付页」)
   - **是否必须回正式 App 由人确认**:高风险操作(登录/支付/下单)必须回正式 App;填「是」或「否」
   - **依据**:判断理由(如「结构固定」、「可交互对比」、「涉及资金」、「分发到外部宿主」)

2. **边界说明**:

   针对以下关键边界,逐一说明:

   **会话壳 vs 确定性页面**:
   - 哪些场景只在会话壳里回复文本/卡片
   - 哪些场景必须跳转确定性页面
   - 判断依据(结构固定、高风险、交互复杂度)

   **原生 GenUI vs 文本/固定卡片**:
   - 哪些场景需要 A2UI GenUI surface(随上下文变化的交互界面)
   - 哪些场景只需文本或固定卡片
   - 判断依据(界面是否随推理变化、是否需要用户编辑)

   **原生 GenUI vs 确定性页面**:
   - 哪些交互场景用 GenUI,哪些用确定性页面
   - 判断依据(结构是否固定、是否需要正式确认)

   **MCP Apps vs App 内会话壳**:
   - 是否需要把助手分发到 Claude / ChatGPT / VS Code
   - 若需要,该场景是否替换 App 内会话壳(答案通常是**否**)
   - 判断依据(外部宿主分发 vs App 内对话)

   **行程编辑的草案 vs 正式提交**:
   - 草案阶段:在会话壳里用 GenUI 可编辑草案 or 跳转确定性编辑页
   - 正式提交阶段:若涉及下单/支付,必须回正式 App
   - 判断依据(可撤销 vs 不可逆)

   **会话历史持久化与跨端恢复**(若场景涉及隔天重开或换设备续聊):
   - 标明该场景的历史由谁持有、是否需要本地落盘或跨设备同步
   - 不要把「有序列化接口」写成「自动持久化/自动同步」;正式提交仍回正式页面

   **登录、支付、下单的强制回跳**:
   - 这些操作**必须回正式 App**,不能在会话壳/GenUI surface/MCP Apps iframe 里完成
   - 判断依据(账户安全、资金安全、不可逆交易)

3. **协议分层清单(核对)**:

   确认以下协议/技术**不混为一谈**:
   - [ ] MCP:Agent ↔ Tools & Data(工具协议)
   - [ ] MCP Apps:MCP 的官方扩展,返回交互式 HTML,在外部 MCP 宿主里渲染
   - [ ] AG-UI:Agent ↔ User Interaction(事件协议);`ag_ui` 是该协议的 Dart 客户端,不是会话壳
   - [ ] A2UI:生成式 UI 描述,客户端用原生组件渲染
   - [ ] Flutter 会话壳:自研 / Flutter AI Toolkit / Stream / CopilotKit(聊天窗口)

   若上述有混淆,明确指出。

4. **Flutter 侧 MCP Apps 支持现状(核对)**:

   **a2ui_flutter 0.6.0 basic catalog**:
   - Layout: Row, Column, List, Card, Tabs, Modal, Divider
   - Content: Text, Image, Icon, Video, AudioPlayer
   - Input: Button, TextField, CheckBox, ChoicePicker, Slider, DateTimeInput

   **没有**:
   - [ ] `McpApp` 组件
   - [ ] `WebView` 组件
   - [ ] `iframe` 支持

   **结论**:
   - ❌ 不要写「a2ui_flutter 已支持嵌入 MCP Apps」
   - ✅ 写「Flutter 侧是否能嵌 MCP Apps,以 a2ui_flutter 官方文档为准;当前 0.6.0 basic catalog 未列出 McpApp」
   - ⚠️ 若提到社区包 `flutter_genui_mcp`,标明「第三方包,非 Flutter 团队官方,不是 MCP Apps 官方扩展」;更稳妥做法:**不推荐它**

5. **禁止写法清单(必须遵守)**:

   - ❌ 不要把 MCP、MCP Apps、AG-UI、A2UI 写成同一个东西
   - ❌ 不要把第三方包(如 `flutter_genui_mcp`)说成 Flutter 官方或 MCP Apps 官方扩展
   - ❌ 不要把「默认需人确认」写成「Agent 不能自主执行」或「Agent 做不了」
   - ❌ 不要建议在聊天气泡/GenUI surface/MCP Apps iframe 里完成登录、支付、正式下单
   - ❌ 不要重复 A2UI 接入步骤(若需要接入指南,链接已有工作流 `workflows/a2ui-flutter-generative-ui.md`)
   - ❌ 不要编造版本号、API、计费
   - ❌ 不要说「Agent 做不了支付」,应说「支付技术上可以调 API,但产品边界要求必须回正式 App 由人确认」
   - ❌ **不要把已停用的 `package:genui` 列为候选方案**:它已由 `a2ui_flutter`、`a2ui_core`、`a2ui_agent` 替代(官方明确说明,核对日期 2026-12-11)。`genui` 的 `Conversation` 门面不是会话壳。

6. **验证步骤**:

   给出验证清单,确保每个场景的判定可落地:
   - [ ] 会话壳里的场景:用户能输入、Agent 能回复
   - [ ] GenUI 场景:Agent 能生成 A2UI JSON,客户端能渲染并回传 action
   - [ ] 确定性页面:能正确跳转、回传数据
   - [ ] 高风险操作:必须回正式 App,绝不在聊天/GenUI/MCP Apps 里完成
   - [ ] MCP Apps 分发:外部宿主能加载,不替换 App 内会话壳

---

**输出格式**:

## 场景方案边界映射

### 1. 场景决策表

| 场景 | 会话壳 | 事件协议 | 原生 GenUI(A2UI) | MCP Apps | 确定性页面 | 是否必须回正式 App 由人确认 | 依据 |
|------|-------|---------|----------------|----------|-----------|------------------------|------|
| ... | ... | ... | ... | ... | ... | ... | ... |

### 2. 边界说明

**会话壳 vs 确定性页面**:
- [说明]

**原生 GenUI vs 文本/固定卡片**:
- [说明]

**原生 GenUI vs 确定性页面**:
- [说明]

**MCP Apps vs App 内会话壳**:
- [说明]

**行程编辑的草案 vs 正式提交**:
- [说明]

**会话历史持久化与跨端恢复**:
- [说明;若场景无关可写「不适用」]

**登录、支付、下单的强制回跳**:
- [说明]

### 3. 协议分层清单(核对)

- [x] MCP:Agent ↔ Tools & Data
- [x] MCP Apps:外部 MCP 宿主渲染 HTML
- [x] AG-UI:Agent ↔ User Interaction 事件协议
- [x] A2UI:生成式 UI 描述
- [x] Flutter 会话壳:聊天窗口

无混淆。

### 4. Flutter 侧 MCP Apps 支持现状

**a2ui_flutter 0.6.0**:
- 没有 `McpApp`、`WebView`、`iframe`
- 不要写「a2ui_flutter 已支持嵌入 MCP Apps」
- 以官方文档为准

### 5. 验证清单

- [ ] 会话壳场景验证
- [ ] GenUI 场景验证
- [ ] 确定性页面跳转验证
- [ ] 高风险操作强制回跳验证
- [ ] MCP Apps 外部宿主验证(若需要)

请详细分析,不要省略。给出的判定必须能对照产品需求与官方文档核对。
```

---

## ✅ 验证步骤

AI 给出场景映射后:

1. **审查决策表**:
   - 每个场景的判定是否合理
   - 是否有场景遗漏
   - 高风险操作是否都标记为「必须回正式 App」

2. **审查边界说明**:
   - 会话壳 vs 确定性页面的边界是否清晰
   - GenUI 适用场景是否合理(不过度使用)
   - MCP Apps 是否误写成 App 内会话壳的替代选项

3. **审查协议分层清单**:
   - MCP、MCP Apps、AG-UI、A2UI 是否被混为一谈
   - 若有混淆,追问清楚

4. **审查 Flutter 侧 MCP Apps 支持现状**:
   - 是否误写「a2ui_flutter 已支持嵌入 MCP Apps」
   - 是否把第三方包说成官方
   - 若推荐 `flutter_genui_mcp`,追问为什么(应不推荐)

5. **审查禁止写法**:
   - 是否写了「Agent 做不了支付」(应写「产品边界要求必须回正式 App」)
   - 是否建议在聊天/GenUI/MCP Apps 里完成登录/支付
   - 是否重复 A2UI 接入步骤(应链接已有工作流)

6. **咨询团队**:
   - 产品经理确认场景边界
   - 技术负责人确认技术可行性
   - 安全团队审查高风险操作回跳

---

## 🛠️ 常见调整

1. **AI 把确定性页面场景判为 GenUI**:
   - 追问:「这个场景界面结构固定吗?为什么不用确定性 UI?」
   - 追问:「用户每次查看酒店详情,界面结构是否相同?」

2. **AI 把 MCP Apps 写成 App 内会话壳的替代选项**:
   - 追问:「MCP Apps 是外部宿主分发,还是 App 内聊天窗口?」
   - 追问:「若要在 App 内做对话,该用什么?(答案:会话壳,不是 MCP Apps)」

3. **AI 写「Agent 做不了支付」**:
   - 追问:「Agent 技术上能调用支付 API 吗?」
   - 追问:「为什么不让 Agent 在聊天里自动支付?(答案:产品策略,不是能力缺失)」

4. **AI 建议在聊天气泡/GenUI 里完成登录**:
   - 追问:「登录操作是否涉及账户安全?」
   - 追问:「在聊天气泡里输入密码,风险是什么?」
   - 追问:「正确做法是什么?(答案:回正式 App 登录页)」

5. **AI 混淆 MCP、MCP Apps、AG-UI、A2UI**:
   - 追问:「MCP 解决什么?(答案:Agent ↔ Tools & Data)」
   - 追问:「MCP Apps 解决什么?(答案:外部宿主渲染 HTML)」
   - 追问:「AG-UI 解决什么?(答案:Agent ↔ User Interaction 事件协议)」
   - 追问:「A2UI 解决什么?(答案:生成式 UI 描述)」

6. **AI 推荐 flutter_genui_mcp**:
   - 追问:「这是 Flutter 团队官方包吗?」
   - 追问:「这是 MCP Apps 官方扩展吗?」
   - 追问:「更稳妥的做法是什么?(答案:以 a2ui_flutter 官方文档为准,不推荐第三方包)」

---

## 🔗 相关

- 工作流:[workflows/agent-conversation-ui-selection.md](../../workflows/agent-conversation-ui-selection.md)
- 审计对话方案:[audit-conversation-approach.md](audit-conversation-approach.md)
- 起草分层架构:[draft-conversation-architecture.md](draft-conversation-architecture.md)
- A2UI 接入:[workflows/a2ui-flutter-generative-ui.md](../../workflows/a2ui-flutter-generative-ui.md)
- 审计 GenUI 适用性:[../genui/audit-genui-fit.md](../genui/audit-genui-fit.md)
- 官方文档:
  - MCP:https://modelcontextprotocol.io/
  - MCP Apps:https://modelcontextprotocol.io/extensions/apps/overview
  - A2UI 的 MCP 集成:https://a2ui.org/guides/mcp-overview/
  - AG-UI:https://docs.ag-ui.com/
  - A2UI:https://a2ui.org
  - Flutter AI Toolkit:https://docs.flutter.dev/ai/ai-toolkit

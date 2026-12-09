# 提示词:起草对话分层架构

**用途**:按审计结果起草分层方案,明确会话壳、事件协议、GenUI 表面、确定性页面的职责与数据流向

---

## 📋 适用场景

- 审计完成,需要起草技术方案
- 明确各层职责与接口
- 画出数据流向与回跳路径
- 给出实现步骤与验证清单

---

## 📥 输入要求

在 Cursor 中准备:

1. **审计结果**(来自 `audit-conversation-approach.md`,包含会话壳选择、GenUI 场景、高风险操作清单)
2. **现有代码**(若有:登录页、详情页、支付页等)
3. **技术约束**(Flutter 版本、已有依赖、性能要求)

---

## 💬 提示词模板

```markdown
请为我起草对话分层架构,明确各层职责、数据流向与实现步骤。

**审计结果**(来自审计提示词):

**会话壳选择**:[自研 / Flutter AI Toolkit / Stream / CopilotKit Flutter / 其它]

**GenUI 场景**:
| 场景 | GenUI / 确定性 UI | 渲染器选择 | 理由 |
|------|-----------------|-----------|------|
| [场景 1] | [选择] | [官方 a2ui_flutter / Stream 渲染器 / 无] | [理由] |
| [场景 2] | [选择] | [官方 a2ui_flutter / Stream 渲染器 / 无] | [理由] |
| ... | ... | ... | ... |

**GenUI 渲染器决策**:
- 协议选择:[A2UI JSON / OpenUI Lang / 无]
- Flutter 渲染器:[官方 a2ui_flutter 0.6.0 / Stream stream_chat_flutter_ai_a2ui 0.3.0 / Stream stream_chat_flutter_ai_openui 0.3.0]
- 是否绑定 Stream 会话壳:[是/否]
- a2ui_core 版本验证结果:[若同时用官方与 Stream A2UI,需验证是否冲突]

**高风险操作**:
- [ ] 登录
- [ ] 支付
- [ ] [其它]

**现有技术栈**:
- Flutter 版本:[如 3.50]
- 已有页面:[登录页、详情页、支付页等]
- 已有依赖:[如 Riverpod、go_router、Dio]

---

**起草要求**:

1. **架构图**(文字 ASCII 图):
   画出四个层次及其关系:
   - 会话壳(Conversation Shell)
   - 事件协议(可选)
   - GenUI 表面(可选)
   - 确定性页面

   示例格式:
   ```
   ┌───────────────────────────────────────────┐
   │ 会话壳(LlmChatView / 自研)                  │
   │ ├─ 负责:历史消息、输入框、流式文本             │
   │ └─ 自定义 LlmProvider 连接后端              │
   └───────────────────────────────────────────┘
                 │ 用户输入 & Agent 回复
                 ↓
   ┌───────────────────────────────────────────┐
   │ ResponseBuilder / 消息解析                  │
   │ ├─ 文本回复 → 显示                           │
   │ ├─ 工具调用 → 卡片                           │
   │ ├─ GenUI 标记 → A2uiSurface                 │
   │ └─ 回跳标记 → Navigator.push                │
   └───────────────────────────────────────────┘
                 │ 条件分支
                 ↓
   ┌───────────────────────────────────────────┐
   │ A2UI GenUI Surface(嵌入消息中)              │
   │ ├─ 对比卡片                                  │
   │ ├─ 筛选控件                                  │
   │ └─ 用户交互 → action 回传 Agent             │
   └───────────────────────────────────────────┘
                 │ 高风险操作
                 ↓
   ┌───────────────────────────────────────────┐
   │ 确定性页面(Navigator.push)                  │
   │ ├─ 详情页                                    │
   │ ├─ 预订页                                    │
   │ ├─ 支付页                                    │
   │ └─ 登录页                                    │
   └───────────────────────────────────────────┘
   ```

2. **各层职责**:
   明确每一层负责什么、不负责什么:

   | 层次 | 负责 | 不负责 |
   |------|------|--------|
   | 会话壳 | 聊天窗口、历史消息、输入框 | Agent 能力、UI 描述 |
   | 事件协议 | 事件传递(文本/工具/确认) | 如何渲染 |
   | GenUI | 交互界面 | 聊天历史、高风险操作 |
   | 确定性页面 | 固定流程、高风险操作 | 是否对话 |

3. **数据流向**:
   描述用户输入到 Agent 回复的完整路径:

   1. **用户输入 → 后端**:
      - [如:LlmProvider.sendMessageStream(prompt) → WebSocket → 后端]

   2. **后端 → Agent → 回复**:
      - [如:后端调 Agent,Agent 返回文本/工具调用/GenUI JSON]

   3. **回复 → 渲染**:
      - 文本 → [如何显示]
      - 工具调用 → [如何渲染卡片]
      - GenUI JSON → [如何渲染 A2uiSurface]

   4. **用户交互 → 回传**:
      - GenUI action → [如:outboundListener → 发送给 Agent]
      - 点击「查看详情」→ [如:Navigator.push(DetailPage)]

   5. **高风险操作 → 回跳**:
      - 点击「预订」→ [如:Navigator.push(BookingPage)]
      - 点击「支付」→ [如:Navigator.push(PaymentPage)]
      - 完成后 → [如:返回聊天显示结果]

4. **必做回跳点清单**:
   列出哪些操作必须回正式页面,并给出跳转路径:

   - [ ] 登录授权:聊天 → LoginPage → 完成后返回聊天
   - [ ] 预订确认:聊天 → BookingPage(填写信息)→ PaymentPage → 完成后返回聊天
   - [ ] 支付:不能在聊天里完成,必须回 PaymentPage
   - [ ] [其它]

5. **接口设计**(伪代码,不要完整实现):
   给出关键接口/类/方法的签名:

   ```dart
   // 自定义 LlmProvider
   class MyLlmProvider extends LlmProvider {
     @override
     Stream<String> sendMessageStream(String prompt, {Iterable<Attachment> attachments}) {
       // 连接后端 WebSocket/HTTP
     }
   }

   // 自定义 ResponseBuilder
   Widget buildResponse(ChatMessage message) {
     // 解析 message.text
     // 若是 GenUI JSON → 渲染 A2uiSurface
     // 若是回跳标记 → Navigator.push
     // 否则 → 默认显示
   }

   // GenUI MessageProcessor
   final processor = MessageProcessor<ComponentImplementation>(
     catalogs: [basicCatalog()],
     outboundListener: (message) {
       // 发送 action 给 Agent
     },
   );
   ```

6. **实现步骤**(概要,不要完整代码):
   列出关键步骤,不要写具体代码:

   1. **搭建会话壳**:
      - [如:安装 flutter_ai_toolkit,实现自定义 LlmProvider]

   2. **实现消息解析**:
      - [如:在 ResponseBuilder 中解析 Agent 回复 JSON]

   3. **接入 GenUI**(若需要):
      - [如:安装 a2ui_flutter,创建 MessageProcessor]

   4. **实现回跳逻辑**:
      - [如:解析回跳标记,调用 Navigator.push]

   5. **测试高风险路径**:
      - [如:模拟点击「预订」→ 跳转预订页]

7. **验证清单**:
   列出每个步骤的验证标准:

   - [ ] 步骤 1:用户能输入问题,Agent 能回复文本
   - [ ] 步骤 2:工具调用能显示自定义卡片
   - [ ] 步骤 3:GenUI JSON 能渲染 A2uiSurface
   - [ ] 步骤 4:「查看详情」能跳转详情页
   - [ ] 步骤 5:「预订」→ 预订页 → 支付页,不在聊天里完成

8. **风险缓解措施**:
   针对审计出的风险,给出具体缓解措施:

   | 风险 | 缓解措施 | 验证方式 |
   |------|---------|---------|
   | GenUI 组件过重 | 遵守协议的深度上限(a2ui_core 当前为全局深度上限 50),监控渲染耗时 | 监控渲染耗时 |
   | 用户在聊天里支付 | 产品设计不提供支付入口 | 代码审查 + 测试 |
   | Agent 伪造登录界面 | A2UI 不注册 TextField(密码输入) | Catalog 白名单审查 |
   | ... | ... | ... |

---

**输出格式**:

## 分层架构方案

### 1. 架构图

```
[ASCII 图]
```

### 2. 各层职责

| 层次 | 负责 | 不负责 |
|------|------|--------|
| ... | ... | ... |

### 3. 数据流向

1. **用户输入 → 后端**:
   - [流程]

2. **后端 → Agent → 回复**:
   - [流程]

3. **回复 → 渲染**:
   - [流程]

4. **用户交互 → 回传**:
   - [流程]

5. **高风险操作 → 回跳**:
   - [流程]

### 4. 必做回跳点清单

- [ ] [操作 1]:[路径]
- [ ] [操作 2]:[路径]
- ...

### 5. 接口设计(伪代码)

```dart
[伪代码,不要完整实现]
```

### 6. 实现步骤

1. [步骤 1]
2. [步骤 2]
3. ...

### 7. 验证清单

- [ ] [验证项 1]
- [ ] [验证项 2]
- ...

### 8. 风险缓解措施

| 风险 | 缓解措施 | 验证方式 |
|------|---------|---------|
| ... | ... | ... |

请详细说明,不要省略。各层职责必须清晰,数据流向必须完整。
```

---

## ✅ 验证步骤

AI 给出架构方案后:

1. **审查架构图**:
   - 四个层次是否清晰
   - 数据流向是否合理
   - 是否有循环依赖或模糊边界

2. **审查各层职责**:
   - 职责是否单一
   - 边界是否清晰
   - 是否有职责重叠或遗漏

3. **审查数据流向**:
   - 用户输入到 Agent 回复的路径是否完整
   - 高风险操作回跳路径是否明确
   - 是否有数据流断点

4. **审查必做回跳点**:
   - 登录、支付、下单是否都回正式页面
   - 跳转路径是否可行
   - 完成后是否正确返回

5. **审查实现步骤**:
   - 步骤是否可执行
   - 是否有遗漏的关键步骤
   - 步骤顺序是否合理

6. **审查验证清单**:
   - 每个步骤是否有对应验证
   - 验证标准是否可量化
   - 是否有遗漏的验证项

7. **团队评审**:
   - 技术负责人确认架构可行性
   - 前端团队确认实现步骤
   - 产品经理确认回跳路径

---

## 🛠️ 常见调整

1. **架构图不清晰**:
   - 追问:「请画出更详细的数据流向,包括每一步的输入输出」
   - 追问:「用序列图表示用户点击『预订』后的完整流程」

2. **职责边界模糊**:
   - 追问:「会话壳和 GenUI 的边界在哪?谁负责渲染工具调用卡片?」
   - 追问:「事件协议和 GenUI 有什么区别?」

3. **数据流向不完整**:
   - 追问:「Agent 返回 GenUI JSON 后,如何传给 MessageProcessor?」
   - 追问:「用户点击 GenUI 中的按钮,action 如何回传 Agent?」

4. **实现步骤太抽象**:
   - 追问:「步骤 2『实现消息解析』包含哪些子步骤?」
   - 追问:「如何判断 Agent 回复是文本还是 GenUI JSON?」

5. **验证清单不可量化**:
   - 追问:「如何验证『GenUI 能正常渲染』?需要测试哪些场景?」
   - 追问:「性能要求是什么?渲染耗时多少算通过?」

---

## 🔗 相关

- 工作流:[workflows/agent-conversation-ui-selection.md](../../workflows/agent-conversation-ui-selection.md)
- 审计对话方案:[audit-conversation-approach.md](audit-conversation-approach.md)
- A2UI 接入:[workflows/a2ui-flutter-generative-ui.md](../../workflows/a2ui-flutter-generative-ui.md)
- 官方文档:
  - Flutter AI Toolkit:https://docs.flutter.dev/ai/ai-toolkit
  - A2UI:https://a2ui.org
  - stream_chat_flutter_ai:https://pub.dev/packages/stream_chat_flutter_ai

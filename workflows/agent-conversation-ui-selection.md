# Flutter 客户端对话功能技术方案选型工作流

**先分层再选型:会话壳、事件协议、生成式 UI、确定性页面的组合决策**

> 作者:Loong (SSLoong) | 日期:2026-12-07

本文对齐 **Flutter AI Toolkit 1.2.0**、**A2UI 1.0**(a2ui_flutter 0.6.0)、**stream_chat_flutter_ai 0.3.0**、**CopilotKit Flutter 0.1.0** 及官方文档核对日期 **2026-12-09**。

---

## 📋 背景

Flutter 客户端要实现对话功能时,面对的不是「四选一」的单选题,而是「四个层次该如何组合」的架构决策:

1. **会话壳(Conversation Shell)**:历史消息、流式文本、输入框、中断/停止、附件、持久化
2. **Agent 事件协议**:文本增量、工具调用、人机确认事件(如 AG-UI)
3. **生成式 UI 协议**:Agent 生成交互界面(如 A2UI 1.0)
4. **确定性页面**:登录、支付、详情、设置等固定结构页面

**常见误区**:

- ❌ 把会话壳、事件协议、GenUI 混为一谈
- ❌ 把「默认需人确认」当成「Agent 做不了」
- ❌ 在聊天气泡里完成登录、支付、正式下单
- ❌ 把第三方框架(如 Stream)说成「Flutter 官方方案」
- ❌ 重复造一套 A2UI 渲染教程

**本文定位**:

- ✅ 这是**选型/对比**工作流,不是 A2UI 接入教程
- ✅ 与已有 `a2ui-flutter-generative-ui.md` 的区分:那份讲「如何渲染」,本篇讲「何时选、和谁组合、边界在哪」
- ✅ 通用 Flutter kit 定位,用「旅行/行程类 App」作贯穿示例,不绑定具体公司

---

## 🎯 目标

- ✅ 理解四个层次(会话壳、事件协议、GenUI、确定性页面)的定位与边界
- ✅ 判断该自研会话层、用对话框架,还是加 A2UI/事件协议
- ✅ 决策登录/支付/下单等高风险操作的闭环路径
- ✅ 画出分层方案,明确各层职责
- ✅ 选择最小可行组合,避免过度设计

---

## 📐 核心理念:先分层,再选型

### 四个层次的定位

```
┌─────────────────────────────────────────────────────────┐
│ 1. 会话壳(Conversation Shell)                             │
│    历史消息列表、输入框、流式文本、中断、附件、持久化          │
│    └─ 自研 / Flutter AI Toolkit / Stream / 其它框架       │
└─────────────────────────────────────────────────────────┘
              │ 传递用户输入与 Agent 回复
              ↓
┌─────────────────────────────────────────────────────────┐
│ 2. Agent 事件协议(可选)                                    │
│    文本增量、工具调用、人机确认事件                          │
│    └─ AG-UI / 自定义事件流 / 无(只用纯文本)                │
└─────────────────────────────────────────────────────────┘
              │ 决定如何渲染回复
              ↓
┌─────────────────────────────────────────────────────────┐
│ 3. 生成式 UI 表面(GenUI Surface,可选)                      │
│    Agent 生成可交互界面(对比、筛选、编辑草案)                 │
│    └─ A2UI 1.0 / 无(用文本或固定卡片)                      │
└─────────────────────────────────────────────────────────┘
              │ 高风险操作回跳
              ↓
┌─────────────────────────────────────────────────────────┐
│ 4. 确定性页面(Definitive UI)                              │
│    登录、支付、下单、详情、设置                              │
│    └─ 传统 Flutter Widget(StatefulWidget / MaterialApp)   │
└─────────────────────────────────────────────────────────┘
```

**关键判断**:

- **会话壳**解决「聊天窗口长什么样」,不管 Agent 能力
- **事件协议**解决「Agent 告诉客户端发生了什么」,不管如何渲染
- **GenUI** 解决「Agent 生成随上下文变化的交互界面」,不管聊天历史
- **确定性页面**解决「固定结构、已知流程、高风险操作」,不管是否对话

---

## 🧩 各方案定位与官方依据

### 1. 自研会话层

**解决什么**:

- 完全控制聊天 UI:历史消息、流式文本、输入框、附件、语音
- 自定义中断/重试、会话同步、离线持久化
- 与已有 IM/客服系统深度集成

**不解决什么**:

- 不管 Agent 后端用什么模型/协议
- 不管如何渲染工具卡片、GenUI surface
- 不管登录支付闭环(需自己实现)

**成本**:

- 需自建流式传输(WebSocket / SSE / HTTP streaming)
- 需处理中断、错误重试、历史序列化
- 需实现工具调用卡片(若需要)与可访问性

**适合场景**:

- 已有自研 IM 系统
- 对品牌化、动画、交互有极高要求
- 需要与复杂业务流程深度集成

---

### 2. Flutter AI Toolkit(官方框架)

**官方文档**:https://docs.flutter.dev/ai/ai-toolkit (核对日期 2026-12-09)

**定位**:

- **Flutter 官方提供**的聊天 UI 框架(当前版本 1.2.0)
- `LlmChatView` + 抽象 `LlmProvider`
- 开箱支持 Firebase AI Logic

**能力**:

- ✅ 多轮对话与流式响应
- ✅ 富文本、附件(图片/文件/URL)、语音输入
- ✅ Function calling(工具调用)
- ✅ 自定义响应组件(`ResponseBuilder`)
- ✅ 历史序列化/反序列化
- ✅ 可换 `LlmProvider`(自定义后端)
- ✅ Material 与 Cupertino 适配(1.2.0 迁移到 package:material_ui / package:cupertino_ui)
- ✅ Markdown 图片渲染(1.1.0 起默认禁用,需通过 `LlmMessageStyle.imageBuilder` 显式开启)

**不解决什么**:

- ❌ 不是 A2UI 协议实现(需要 GenUI 时单独接入 `a2ui_flutter`)
- ❌ 不替你规定登录支付闭环(需自己实现回跳)
- ❌ 不是 Agent 事件协议(AG-UI 等需单独处理)

**官方建议**:

> 生产环境应把模型请求放到后端,而不是在客户端直连并公开 `firebase_options`

**示例**:

```dart
LlmChatView(
  provider: FirebaseProvider(
    model: FirebaseAI.googleAI().generativeModel(model: 'gemini-2.5-flash'),
  ),
  enableAttachments: true,
  enableVoiceNotes: true,
  welcomeMessage: '您好,我是旅行助手',
  suggestions: ['推荐景点', '查看行程', '天气如何'],
)
```

**适合场景**:

- 快速搭建聊天界面,不想自建会话壳
- 使用 Firebase 或可自定义 `LlmProvider`
- 需要官方维护的 Material/Cupertino UI

---

### 3. Stream `stream_chat_flutter_ai`(第三方框架)

**官方文档**:https://pub.dev/packages/stream_chat_flutter_ai (核对日期 2026-12-07,版本 0.3.0)

**重要说明**:

- ⚠️ 这是 **Stream 公司**的官方 Flutter AI 组件
- ⚠️ **不是 Flutter 团队官方包**
- ✅ 包文档称可不依赖 Stream 后端(组件吃字符串/回调/controller)

**能力**(以 pub.dev 核对为准):

- ✅ 流式 Markdown 渲染(`StreamingMessageView`)
- ✅ 思考/工具调用视图(`AIMessagePartsView` / `AIToolCallView`)
- ✅ 工具审批与授权视图(`AIToolApprovalView` / `AIToolAuthorizationView`)
- ✅ 完整 Composer(附件、语音、停止按钮)
- ✅ 图表渲染(`ChartView`)
- ✅ 代码块高亮(`CodeBlockView`)
- ✅ 客户端工具调用(`AIClientToolRunner`)

**不解决什么**:

- ❌ 不是 A2UI 协议实现
- ❌ 不管登录支付闭环
- ❌ 依赖 Stream 设计体系(`stream_core_flutter`)

**是否绑定 Stream 服务**:

- 包文档称「无需依赖 `stream_chat`,可独立使用」
- 但需要 `stream_core_flutter`(Stream 设计系统)
- 实际绑定程度需在选型时再核对官方文档

**适合场景**:

- 已使用 Stream Chat 或愿意采纳 Stream 设计体系
- 需要开箱即用的工具调用/审批 UI
- 需要代码高亮、图表等富组件

**注意**:

- 若选用,必须在文档中标明「Stream 官方包,非 Flutter 团队官方」
- 再次核对是否真的可不依赖 Stream 后端

---

### 4. A2UI 1.0 + `a2ui_flutter`(生成式 UI 协议)

**官方文档**:
- https://flutter.dev/blog/a2ui-launch (2026-11-17)
- https://a2ui.org/specification/v1.0-a2ui/
- https://pub.dev/packages/a2ui_flutter (核对日期 2026-12-09,版本 0.6.0)

**定位**:

- **生成式 UI(GenUI)协议**,不是聊天框架
- Agent 描述 UI(JSON),客户端用已注册 catalog 原生渲染
- 官方要点:**GenUI 不替代确定性页面**

**能力**:

- ✅ Agent 生成随上下文变化的交互界面
- ✅ 声明式组件树(`createSurface` / `updateComponents`)
- ✅ 数据绑定(`@path`)与动作回传(`action`)
- ✅ 多 catalog 混用(v1.0)
- ✅ 护栏校验(`allowedParents` / `allowedChildren`)
- ✅ `callAgentFunction`(已渲染控件调 agent 后端确定性函数)

**不解决什么**:

- ❌ 不管聊天历史、输入框、流式文本(需自备会话壳)
- ❌ 不管传输层(HTTP / WebSocket 自己选)
- ❌ 不管登录支付闭环(需自己实现回跳)

**官方建议**:

> 生成式 UI 适合「界面必须随开放式上下文推理而变化」的场景。标准表单、列表、Tab 仍是快速、可预测的首选。

**使用方式**:

- 聊天应用里可用一个 `MessageProcessor` 管整段会话
- 或每个 turn 一个 processor
- 需自备会话壳(如 Flutter AI Toolkit 或自研)

**接入细节**:

- 见已有工作流 `workflows/a2ui-flutter-generative-ui.md`
- 本文只讲选型与组合,不重复接入步骤

**适合场景**:

- 回复必须是随上下文变化的交互界面(对比、筛选、改行程)
- Agent 需要展示复杂的结构化数据(表格、图表、多列布局)
- 跨端统一(Flutter + Web + 原生共用 A2UI 协议)

---

### 5. 生成式 UI 协议与 Flutter 渲染器:A2UI 与 OpenUI

**关键区分**:

**协议(Protocol)vs 渲染器(Renderer)**:
- **协议层**:定义 Agent 与客户端之间传递的 UI 描述格式
  - **A2UI 1.0**:JSON 消息(`createSurface` / `updateComponents`)
  - **OpenUI Lang 1.0**:声明式语言(类似 JSX/DSL)
- **渲染器层**:将协议解析为实际 Flutter Widget
  - **官方 a2ui_flutter 0.6.0**:渲染 A2UI JSON
  - **Stream 的 stream_chat_flutter_ai_a2ui 0.3.0**:在 Stream 会话壳内渲染 A2UI,绑定 Stream 设计体系
  - **Stream 的 stream_chat_flutter_ai_openui 0.3.0**:在 Stream 会话壳内渲染 OpenUI Lang

#### 已停用的前身包 `genui`

**重要说明**(核对日期 2026-12-11):

- **`genui` 包已由 `a2ui_flutter`、`a2ui_core`、`a2ui_agent` 三个包替代**。
- 官方 README 明确写道:"Together they replace the `genui` package."(来源:https://pub.dev/packages/a2ui_flutter 0.6.0)
- pub.dev 已将该包标记为 **discontinued**,并标注 **replaced by: `a2ui_flutter`**(API:`isDiscontinued: true`,`replacedBy: a2ui_flutter`;核对日期 2026-12-12)。上述「三个包共同替代」的 README 说法与 pub.dev 的 discontinued/`replaced by` 标记并列保留。
- **三个替代包的职责**:
  - `a2ui_core`:处理 A2UI 消息与 surface 状态
  - `a2ui_flutter`:渲染 surface 为 Flutter widget
  - `a2ui_agent`:提示模型写 A2UI 并解析回复(应用内或 Dart 服务端调模型时)
- **`genui` 的 `Conversation` 门面不是本文所说的「会话壳」选型项**:它是管理 Agent 交互循环的封装,已被新架构替代。
- **新选型不要把 `genui` 列为候选渲染器或候选会话壳**。

**版本边界**:
- `genui` 0.10.4(2026-09-29 发布)依赖 `a2ui_core: ^0.1.0`
- `a2ui_flutter` 0.6.0 依赖 `a2ui_core: ^0.10.0`
- 两者的 `a2ui_core` 版本不兼容

**存量项目迁移**:
- 若存量项目仍依赖 `genui`,迁移以官方说明为准。
- 详见 `workflows/a2ui-flutter-generative-ui.md` 的相关说明,不要在此重复迁移步骤。
- **迁移只在官方有迁移指南时执行,否则以官网说明为准**。

**重要提示**:
- ⚠️ 选择协议 ≠ 选择渲染器:同一协议可有多个渲染器实现
- ⚠️ Stream 的两个渲染器包都是 **Stream 公司的第三方包**,不是 Flutter 团队官方包
- ⚠️ 两者都依赖 Stream 设计体系,会绑定 Stream 会话壳的视觉风格

**Stream 的两个生成式 UI 渲染器**:

1. **stream_chat_flutter_ai_a2ui 0.3.0**:
   - pub.dev:https://pub.dev/packages/stream_chat_flutter_ai_a2ui
   - 渲染 Agent 回复里的 A2UI 1.0 UI
   - 通过 `AIUIHost` 的 `renderers` 参数挂载 `A2UIRenderer`
   - 用 Stream 设计体系绘制
   - pubspec 约束:`a2ui_core: ">=0.5.0 <0.8.0"`(注释写"Kept below 0.8.0")

2. **stream_chat_flutter_ai_openui 0.3.0**:
   - pub.dev:https://pub.dev/packages/stream_chat_flutter_ai_openui
   - 渲染 Agent 回复里用 OpenUI Lang 1.0 写的 UI
   - 程序写在 `openui-lang` 围栏代码块里
   - 通过 `AIUIHost` 的 `renderers` 参数挂载 `OpenUIRenderer`
   - README 称其对照的 OpenUI Lang 1.0 conformance suites 原样 vendored 在 `stream_chat_flutter_ai_openui_conformance`

**版本冲突边界**:

⚠️ **不要同时接两套 A2UI 渲染器**:
- 官方 `a2ui_flutter` 0.6.0 要求 `a2ui_core: ^0.10.0`
- Stream 的 `stream_chat_flutter_ai_a2ui` 0.3.0 约束 `a2ui_core: ">=0.5.0 <0.8.0"`
- 两者的 `a2ui_core` 版本区间不重叠(`^0.10.0` vs `>=0.5.0 <0.8.0`),同一 App 里同时依赖两者预计无法解析
- **建议**:在选型时用 `flutter pub get` 实际验证是否冲突;若冲突,需在官方 a2ui_flutter 适配器与 Stream 渲染器之间二选一

**OpenUI 生态**:

- **OpenUI 仓库**:https://github.com/thesysdev/openui (MIT)
- **一方运行时**:React、Vue、Svelte、Angular、SwiftUI、Jetpack Compose(README 列出)
- **Flutter 侧**:没有 OpenUI 官方 Flutter 包,当前依赖第三方 Stream 的 `stream_chat_flutter_ai_openui`
- ⚠️ OpenUI 仓库里有实验性的 `@openuidev/a2ui`(A2UI v1.0 信封不变,组件列表改用 OpenUI Lang 语句),是 TypeScript,不要写成 Flutter 可用

**决策表:生成式 UI 渲染器选型**

| 需求 | 推荐渲染器 | 归属与注意 |
|------|----------|-----------|
| 官方 A2UI 适配器(不绑定 Stream) | a2ui_flutter 0.6.0 | Flutter 官方 / 需自备会话壳 / **不要用已停用的 `genui`** |
| 已用 Stream 会话壳 + 渲染 A2UI | stream_chat_flutter_ai_a2ui 0.3.0 | Stream 第三方包 / 绑定 Stream 设计体系 / a2ui_core 版本区间需验证 |
| Agent 输出 OpenUI Lang | stream_chat_flutter_ai_openui 0.3.0 | Stream 第三方包 / 绑定 Stream 设计体系 / OpenUI 没有官方 Flutter 运行时 |
| 需要跨端(SwiftUI、Compose)一方运行时 | OpenUI Lang + 各端官方运行时(Flutter 除外) | Flutter 侧依赖 Stream 第三方包,其它端有 OpenUI 官方运行时 |

**注意**:候选方案里出现 `package:genui` 时,应改为 `a2ui_flutter`(官方替代包)。`genui` 的 `Conversation` 门面不是会话壳选型项。

**适合场景**:

- **用官方 a2ui_flutter**:需要官方维护、不绑定 Stream 设计体系、自备会话壳
- **用 Stream A2UI 渲染器**:已采用 Stream 会话壳(`stream_chat_flutter_ai`)、愿意绑定 Stream 设计体系
- **用 Stream OpenUI 渲染器**:Agent 后端输出 OpenUI Lang、已采用 Stream 会话壳、跨端其它端用 OpenUI 官方运行时
- **不用 Stream 渲染器**:不愿绑定 Stream 设计体系、a2ui_core 版本冲突无法解决

**注意**:

- 若选用 Stream 渲染器,必须标明「Stream 公司的第三方包,非 Flutter 团队官方」
- 选型前先用 `flutter pub get` 验证 a2ui_core 版本是否冲突
- OpenUI 在 Flutter 侧的成熟度取决于 Stream 包的维护,不等同于其它端官方运行时的成熟度

---

### 6. AG-UI(Agent 事件协议,可选)

**官方文档**:https://docs.ag-ui.com/ (若写入,以当前文档为准)

**定位**:

- **Agent 与客户端之间的事件协议**
- 传递:文本增量、工具调用、人机确认事件、错误
- 不是 Flutter 官方聊天组件,也不是 A2UI

**与 A2UI 的区别**:

- **AG-UI**:事件流(事件模型)
- **A2UI**:UI 描述(组件树)
- 两者可组合:AG-UI 传事件,A2UI 渲染界面
- **CopilotKit Flutter** 是基于 AG-UI 的 Flutter 客户端 SDK 例子,但 AG-UI 本身仍是事件协议,不是 UI 框架

**Dart SDK(`ag_ui`,核对日期 2026-12-12)**:

- **AG-UI 文档所列 Dart SDK**:官方文档 https://docs.ag-ui.com/sdk/dart/overview 把它作为「Dart SDK」介绍;位于官方仓库 `ag-ui-protocol/ag-ui` 的 `sdks/community/dart`,发布者 `community.ag-ui.com`。**不是 Flutter 官方包**。
- **pub.dev**:https://pub.dev/packages/ag_ui ,最新 **0.3.0**(2026-06-24 发布;此前只有 0.1.0,2025-09-21)。纯 Dart 包,依赖 `http`、`meta`,无 Flutter UI 依赖。
- **做什么**:类型化事件、SSE 流式、二进制协议、客户端连接 AG-UI 兼容的 Agent 服务。解决的是「Dart/Flutter 客户端如何接收 AG-UI 事件流」,属于**事件协议层**。
- **不是什么**:不是聊天窗口 UI,不是会话壳,也不是 A2UI。用了 `ag_ui` 仍需要会话壳(自研 / Flutter AI Toolkit / Stream 等)来显示消息。**不要把 `ag_ui` 列为会话壳候选,也不要把它和 A2UI 混为一谈**。
- **安装版本**:以 pub.dev 当前版本为准。官方文档安装示例写 `ag_ui: ^1.0.0`,但 pub.dev 与仓库 `sdks/community/dart/pubspec.yaml` 当前都是 **0.3.0**,README 安装写 `ag_ui: ^0.3.0`——**不要照抄文档示例里的 `^1.0.0`**。
- **人机确认**:AG-UI 事件里可以有确认类事件,但登录、支付、正式下单仍必须回正式 App 的正式页面由人确认。不要写成「Agent 不能自主执行」。

**第三方包**(非官方 SDK):

- 若提及 `agentivity_ag_ui`(发布者 `agentivity.io`),必须标明**第三方 Flutter 包**;它自带 chat panel、HIL forms 等 UI,与纯协议客户端 `ag_ui` 不是同一层。
- 除非官方文档确认了归属,否则不要写成官方 SDK。

**适合场景**:

- 需要细粒度控制 Agent 事件(区分文本/工具/确认)
- 已有 Agent 后端使用 AG-UI 协议
- 需要与 GenUI 协议分离事件传递

**注意**:

- 本文不深入 AG-UI 实现细节
- 若选型需要,链接官方文档并标明定位

---

### 7. CopilotKit Flutter SDK(Very Good Ventures,基于 AG-UI 的 Agent 客户端)

**官方文档**:
- https://pub.dev/packages/copilotkit_flutter (版本 0.1.0,核对日期 2026-12-08)
- https://pub.dev/packages/copilotkit (纯 Dart 核心 0.1.0)
- https://github.com/VGVentures/copilotkit_flutter_sdk

**重要说明**:

- ⚠️ 这是 **Very Good Ventures 开发的 CopilotKit Flutter SDK**
- ⚠️ **不是 Flutter 团队官方包**
- ⚠️ **不是 CopilotKit 官方仓库本身**
- ✅ MIT license,版本 0.1.0 属于早期版本

**定位**:

- **基于 AG-UI 的 Flutter 客户端 SDK**
- Flutter 应用通过它与 Copilot Runtime 上的 Agent 以 AG-UI 通信
- 流式回复、前端工具在 App 内执行并在聊天中渲染 Flutter 组件、共享状态

**架构**:

- `packages/copilotkit`:纯 Dart 核心(客户端、agents、tools、AG-UI 传输),无 Flutter 依赖
- `packages/copilotkit_flutter`:Flutter 层(CopilotKit、CopilotAgentScope、AgentStateBuilder、CopilotTool、CopilotHumanInTheLoop、ToolRenderer、ToolCallWidget、CopilotChatProvider、CopilotChatBloc 等),并 re-export 核心

**能力**:

- ✅ 连接 Copilot Runtime 运行 Agent
- ✅ 流式回复与消息快照
- ✅ 前端工具(`CopilotTool`)与客户端工具执行
- ✅ 人机确认 UI(`CopilotHumanInTheLoop`):注册 `HumanInTheLoopTool`,在聊天里渲染 Approve / Reject 审批卡片
- ✅ 共享状态(Agent 与客户端共享)
- ✅ 组件注册(`CopilotComponent`):Agent 在聊天中展示 Flutter 组件
- ✅ 支持 Flutter web(含 WebAssembly),浏览器跨域需运行时处理 CORS
- ✅ Automatic Learning 轨迹捕获(实验性,需 CopilotKit Intelligence 早期访问)

**不解决什么**:

- ❌ **没有现成的整页聊天窗口组件**:提供会话状态(`CopilotChatBloc`)和工具卡片/人机确认组件,聊天窗口 UI 需自行搭建;以当前 API 文档为准
- ❌ 不管登录支付闭环(需自己实现回跳)
- ❌ 不是 A2UI 协议实现

**运行时依赖**:

- 需要本地 Copilot Runtime(Node.js 20+)
- 需要模型提供方 API key(OpenAI 默认,另有 Google Gemini、Anthropic、MiniMax)
- 密钥放在服务端/运行时侧

**人机确认边界**:

- `CopilotHumanInTheLoop` 注册 `HumanInTheLoopTool`,在聊天里渲染审批卡片(Approve / Reject)
- 这是**产品侧的人机确认 UI**,不等于登录、支付、正式下单可以在聊天里完成
- 高风险操作仍需回正式 App 页面

**计费**:

- 客户端框架本身的能力 ≠ 模型/运行时的计费
- CopilotKit Intelligence 的 learning(early access)是另一托管能力,需单独核对

**适合场景**:

- 后端/运行时已经是 Copilot Runtime 或需要 AG-UI 事件 + 前端工具 + 共享状态
- 愿意自行搭建聊天窗口 UI,只需要会话状态与工具渲染
- 需要在聊天中展示审批/确认卡片

**注意**:

- 版本 0.1.0 属于早期版本,选型时需标注成熟度风险
- 若选用,必须标明「Very Good Ventures 开发、早期版本 0.1.0、基于 AG-UI、需 Copilot Runtime」
- 再次核对官方文档确认聊天窗口组件的可用性

---

### 8. MCP 与 MCP Apps:工具协议与外部宿主 HTML,不是 Flutter 会话壳

**官方文档**:
- MCP 核心协议:https://modelcontextprotocol.io/
- MCP Apps 扩展:https://modelcontextprotocol.io/extensions/apps/overview
- MCP Apps 博客:https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/ (2026-01-26,核对日期 2026-12-10)

**关键定位**:

- **MCP(Model Context Protocol)**:Agent ↔ Tools & Data 的工具协议
- **MCP Apps**:MCP 的官方扩展,让服务器返回交互式 HTML 界面,在 MCP 宿主(如 Claude Desktop)的对话里渲染
- ⚠️ **不是 Flutter 聊天框架**,也不是 A2UI 渲染器
- ⚠️ 解决的是「界面出现在别人的 MCP 宿主里」或「在自己的 A2UI web surface 里嵌第三方 HTML」

**三层协议边界(来自 AG-UI 官方文档 https://docs.ag-ui.com/)**:

AG-UI 官方概述把协议分成三层:
- **Agent ↔ User Interaction**:AG-UI
- **Agent ↔ Tools & Data**:MCP
- **Agent ↔ Agent**:A2A

同一页明确写:
- **A2UI** 是 generative UI specification,让 agent 交付 UI widgets
- **AG-UI** 是 Agent↔User Interaction protocol,连接 agentic frontend 与 agentic backend
- 两者可组合

**A2UI 与 MCP 的关系(来自 A2UI 官方文档 https://a2ui.org/concepts/overview/)**:

- A2UI 是生成式 UI 描述,客户端用自己的原生组件渲染 surface
- 传输可以是 AG-UI、A2A、MCP 或 WebSockets
- 因此「MCP 当传输」≠「MCP Apps 当界面」

**MCP Apps 是什么**:

- MCP 的第一个官方扩展(2026-01-26 博客)
- 让服务器返回交互式 HTML 界面,在 MCP 宿主的对话里渲染
- Web 宿主通常放在沙箱 iframe
- 工具描述用 `_meta.ui.resourceUri` 指向 `ui://` 资源

**支持的客户端宿主(2026-01-26 博客)**:

- Claude(web 与 desktop)
- Goose
- Visual Studio Code Insiders
- ChatGPT

**先行项目**:

- MCP-UI
- OpenAI Apps SDK
- ⚠️ 不要把 MCP-UI 写成 Flutter 官方包

**A2UI 官方的四种 MCP 集成(https://a2ui.org/guides/mcp-overview/)**:

按「谁拥有外层宿主」和「MCP 服务器返回什么」选:

1. **从 A2UI 输入/按钮调用无界面 MCP 工具**:
   - 外层宿主:自己的 A2UI web app
   - 服务器输出:JSON 或纯文本

2. **工具返回可复用 A2UI 布局**:
   - 外层宿主:自己的 A2UI web app
   - 输出:`a2ui://` 模板(application/a2ui+json)

3. **在 A2UI surface 里嵌入第三方交互 HTML**:
   - 外层宿主:自己的 A2UI web app
   - 输出:`ui://` HTML(text/html;profile=mcp-app)
   - 指南:https://a2ui.org/guides/mcp-apps-in-a2ui/
   - 该页的接入步骤写的是 Lit、React 或 Angular,组件是 `McpApp`,包是 `@a2ui/catalog-mcp`

4. **在 Claude Desktop、Cursor 或 VS Code 里显示 A2UI**:
   - 外层宿主:外部 MCP Apps 宿主
   - 输出:内含 A2UI 渲染器的 `ui://` HTML bundle
   - 指南:https://a2ui.org/guides/a2ui-in-mcp-apps/

**Flutter 侧边界**:

- **a2ui_flutter 当前版本 0.6.0**
- basic catalog 列出的组件(https://pub.dev/packages/a2ui_flutter):
  - Layout: Row, Column, List, Card, Tabs, Modal, Divider
  - Content: Text, Image, Icon, Video, AudioPlayer
  - Input: Button, TextField, CheckBox, ChoicePicker, Slider, DateTimeInput
- ⚠️ **该 pub 页没有 `McpApp`、`WebView`、`iframe`**
- ⚠️ **不要写 a2ui_flutter 已支持嵌入 MCP Apps**
- 若提到社区包 `flutter_genui_mcp`(pub.dev,发布者 tealkit.dev),必须标明第三方、非 Flutter 团队官方,且不要把它写成 MCP Apps 官方扩展
- 更稳妥做法:**不推荐它,只写「Flutter 侧是否能嵌 MCP Apps,以 a2ui_flutter 官方文档为准;当前 0.6.0 basic catalog 未列出 McpApp」**

**选型结论(技术负责人可执行)**:

✅ **自己的 Flutter 旅行 App 要做对话**:
- 继续用已有分层:会话壳(自研 / Flutter AI Toolkit / Stream)+ 可选事件协议(AG-UI)+ 可选原生 GenUI(A2UI)+ 确定性页面
- MCP Apps 解决的是「界面出现在别人的 MCP 宿主里」或「在自己的 A2UI web surface 里嵌第三方 HTML」
- **它不是 Flutter 客户端会话壳的替代选项**

✅ **产品要出现在 Claude / ChatGPT / VS Code**:
- 这是分发到外部宿主的问题,单独决策
- **不要因此替换 App 内会话壳**

✅ **登录、支付、正式下单**:
- 必须回正式 App 的正式页面,由人确认
- **不要写「Agent 做不了」** — 区分:模型能力、Agent 能力、默认权限与审批(产品策略)、计费

**不适用场景**:

- ❌ 需要 Flutter 客户端聊天窗口 → MCP Apps 不解决这个(用会话壳)
- ❌ 需要在 Flutter App 内渲染 Agent 生成的交互界面 → 用 A2UI,不用 MCP Apps
- ❌ 需要调用后端工具 → MCP 协议本身可以,但不需要 MCP Apps 扩展

**适合场景**:

- ✅ 把你的 Agent 工具分发到 Claude Desktop、ChatGPT、VS Code
- ✅ 在自己的 A2UI web surface 里嵌入第三方 MCP Apps HTML(需 Web 技术栈)
- ✅ 开发 MCP 服务器,返回交互式界面给外部宿主

**注意**:

- MCP、MCP Apps、AG-UI、A2UI 是**不同层次**的协议,不要混为一谈
- Flutter 侧当前(a2ui_flutter 0.6.0)不支持嵌入 MCP Apps,以官方文档为准
- 若未来官方支持,以 pub.dev 更新为准

---

## 🗂️ 决策表:何时用什么

### 场景适用度

| 需求 | 自研会话层 | Flutter AI Toolkit | Stream AI 组件 | CopilotKit Flutter | A2UI GenUI | MCP Apps | 确定性页面 | 说明 |
|------|-----------|-------------------|---------------|-------------------|-----------|----------|-----------|------|
| 尽快有一个能用的多轮流式聊天窗口 | ⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐ | ⭐ | ⭐ | ⭐ | 官方框架开箱即用 |
| 深度品牌化、复杂中断/重试/会话同步 | ⭐⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐ | ⭐⭐ | ⭐ | ⭐ | ⭐ | 自研最大控制 |
| 已有自研 IM 系统 | ⭐⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐ | ⭐⭐ | ⭐ | ⭐ | ⭐ | 集成已有系统 |
| 展示推理过程、工具调用卡片、工具审批 UI | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐ | ⭐ | ⭐ | Stream 开箱最全 |
| 后端已是 Copilot Runtime,需 AG-UI + 前端工具 | ⭐⭐ | ⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐ | ⭐ | ⭐ | CopilotKit 专长 |
| 回复必须是随上下文变化的交互界面(对比、筛选) | ⭐⭐ | ⭐⭐ | ⭐⭐ | 需核对 | ⭐⭐⭐⭐⭐ | ⭐ | ⭐ | GenUI 专长 |
| 固定详情页、设置、列表 | ⭐ | ⭐ | ⭐ | ⭐ | ⭐ | ⭐ | ⭐⭐⭐⭐⭐ | 确定性 UI 首选 |
| 登录/支付/正式下单 | ⭐ | ⭐ | ⭐ | ⭐ | ⭐ | ⭐ | ⭐⭐⭐⭐⭐ | **必须回正式 App** |
| 跨端(Flutter + Web + 原生)同一套 Agent UI | ⭐⭐ | ⭐⭐ | ⭐⭐ | 需核对 | ⭐⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐ | A2UI 跨端统一 |
| 不信任的第三方 Agent | ⭐⭐ | ⭐⭐ | ⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐⭐ | GenUI 白名单+沙箱 |
| 分发到 Claude / ChatGPT / VS Code 宿主 | ⭐ | ⭐ | ⭐ | ⭐ | ⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐ | MCP Apps 专长 |

### 技术决策树

```
你的产品需求:
├─ 只要一个基础聊天窗口,无特殊品牌化?
│  └─ 是 → Flutter AI Toolkit(官方框架)
│
├─ 已有自研 IM/客服系统,或对品牌化/中断重试有极高要求?
│  └─ 是 → 自研会话层
│
├─ 需要开箱即用的工具审批/授权 UI?
│  └─ 是 → Stream `stream_chat_flutter_ai`(第三方,需核对绑定)
│
├─ 后端/运行时已是 Copilot Runtime 或需要 AG-UI 事件 + 前端工具 + 共享状态?
│  └─ 是 → 评估 CopilotKit Flutter(Very Good Ventures,早期版本 0.1.0)
│
├─ Agent 回复必须是随上下文变化的交互界面?
│  ├─ 是 → 会话壳 + A2UI GenUI surface
│  └─ 否 → 会话壳 + 文本/固定卡片
│
└─ 登录、支付、下单?
   └─ **必须**回正式 App 确定性页面,不要在聊天里完成
```

---

## 🏗️ 组合推荐:默认路径

### 推荐组合(通用旅行类 App 示例)

```
┌─────────────────────────────────────────────────────────┐
│ 层次 1:会话壳                                              │
│ ├─ 自研或 Flutter AI Toolkit                              │
│ ├─ 负责:历史消息、输入框、流式文本、附件                      │
│ └─ 示例:用户问「推荐三家海边酒店」                            │
└─────────────────────────────────────────────────────────┘
              │
              ↓
┌─────────────────────────────────────────────────────────┐
│ 层次 2:Agent 回复渲染                                       │
│ ├─ 文本回复 → 直接显示                                       │
│ ├─ 工具调用 → 自定义卡片或 Stream 组件                        │
│ └─ 需要交互界面(对比三家酒店)→ 嵌入 A2UI surface              │
└─────────────────────────────────────────────────────────┘
              │
              ↓
┌─────────────────────────────────────────────────────────┐
│ 层次 3:GenUI surface(可选,按需嵌入)                          │
│ ├─ A2UI 1.0 渲染「对比三家酒店」卡片                           │
│ ├─ 用户点击「查看详情」                                        │
│ └─ 或点击「筛选条件」调整                                      │
└─────────────────────────────────────────────────────────┘
              │ 高风险操作回跳
              ↓
┌─────────────────────────────────────────────────────────┐
│ 层次 4:确定性页面                                            │
│ ├─ 酒店详情页(固定结构)                                        │
│ ├─ 预订页面(填写信息)                                          │
│ ├─ 支付页面(必须人确认)                                        │
│ └─ 登录页面(必须人确认)                                        │
└─────────────────────────────────────────────────────────┘
```

### 旅行类 App 具体场景

| 场景 | 路径 | 说明 |
|------|------|------|
| 「推荐三家海边酒店」 | 会话壳 → 文本回复 or GenUI 对比卡片 | 若只返回文字推荐,用文本;若返回可交互对比表,用 A2UI |
| 「这三家酒店有什么区别」 | 会话壳 → A2UI GenUI surface | Agent 生成对比表(价格/评分/设施),用户可点击筛选 |
| 「查看香格里拉酒店详情」 | 会话壳 → 确定性详情页 | 结构固定,用传统 Flutter Widget,不用 GenUI |
| 「查看故宫景区详情」 | 会话壳 → 确定性详情页 | 结构固定(介绍/开放时间/门票/交通),用确定性 UI |
| 「帮我改行程,把明天的景点换成室内」 | 会话壳 → A2UI 可编辑草案 or 确定性编辑页 | Agent 可生成草案,用户确认;或直接跳转编辑页 |
| 「预订这家酒店」 | 会话壳 → 确定性预订页 → 确定性支付页 | **必须回正式 App**,不要在聊天气泡里完成支付 |
| 「我要登录」 | 会话壳 → 确定性登录页 | **必须回正式 App**,不要在聊天里输入密码 |
| 「查看我的订单」 | 会话壳 → 确定性订单列表页 | 固定结构,不用 GenUI |
| 「把助手分发到 Claude / ChatGPT」 | MCP 服务器 + MCP Apps(若需交互界面) | 外部宿主分发,不替换 App 内会话壳 |

### 权限与审批边界

**关键区分**:

- **模型能力**:能否流式生成、函数调用、多模态 ← 技术能力
- **Agent 能力**:能否调工具、改数据、推进流程 ← 架构设计
- **默认权限与审批**:哪些工具默认需人确认 ← **产品策略,不是能力缺陷**
- **生成式 UI 能力**:表单、按钮、查询/变更仍是产品策略问题 ← 技术上可实现,但登录/支付/正式下单必须回正式 App 由人确认
- **渲染层默认安全策略**:如 Flutter AI Toolkit 1.1.0 起默认不渲染 Markdown 图片(防止不可信 LLM 输出触发自动外网请求或读取本地文件,需通过 `LlmMessageStyle.imageBuilder` 显式开启)← **默认行为不等于能力缺失**
- **计费**:配额/账单 ← 商业模式,与能力无关

**示例**:

| 操作 | Agent 技术上能做吗 | 默认策略 | 原因 |
|------|-----------------|---------|------|
| 查询天气 | ✅ 能(调 API) | 自动执行 | 低风险,只读 |
| 推荐酒店 | ✅ 能(调搜索 API) | 自动执行 | 低风险,只读 |
| 修改行程草案 | ✅ 能(写草稿) | 自动执行,最终需人确认 | 中风险,可撤销 |
| GenUI 表单/按钮/查询 | ✅ 能(A2UI 渲染) | 低/中风险可用,高风险回正式 App | 技术可实现,策略决定边界 |
| 预订酒店 | ✅ 能(调预订 API) | **必须人确认,回正式 App** | 高风险,不可逆 |
| 发起支付 | ✅ 能(调支付 API) | **必须人确认,回正式 App** | 高风险,涉及资金 |
| 登录授权 | ✅ 能(OAuth 流程) | **必须人确认,回正式 App** | 高风险,账户安全 |
| Markdown 图片渲染 | ✅ 能(imageBuilder 开启) | 默认禁用,需显式开启 | 防止不可信输出触发外网请求 |

**写法**:

- ✅ 「Agent 技术上能调用预订 API,但产品边界要求确认必须回正式 App 的正式页面由人完成」
- ✅ 「支付、登录、下单**必须由人确认**,回跳正式页面」
- ❌ 不要写「Agent 做不了支付」(技术上能,策略上不让)
- ❌ 不要写「可配置为在对话里自动执行」(产品边界不允许在会话内完成正式下单)

### 许可证与计费边界（选型时单独核对）

**第四个维度**:许可证与计费独立于模型能力、Agent 能力、默认权限与审批。许可证限制不等于「Agent 不能自主执行」。登录、支付、正式下单仍必须回正式 App 由人确认。

| 方案 | 客户端包许可证 | 是否绑定厂商服务/托管 | 计费落在哪一层 | 来源 |
|------|--------------|---------------------|--------------|------|
| 自研会话层 | 取决于自研代码 | 不绑定特定厂商会话壳 | 模型调用计费取决于所选模型/后端 | 选型结论,非单一包 |
| Flutter AI Toolkit(`flutter_ai_toolkit` 1.2.0) | BSD-3-Clause | 默认对接 Firebase AI Logic / Gemini;可换 LLM provider | Firebase AI Logic 本身免费;是否需 Blaze 取决于所选 Gemini API 提供方与功能;Gemini Developer API 有 free tier 与 paid tiers。若从客户端直接调 Gemini API,勿把 `firebase_options.dart` 提交到公开仓库(否则可能被他人消耗配额并产生计费) | [pub.dev license](https://pub.dev/packages/flutter_ai_toolkit/license);[AI Toolkit 文档](https://docs.flutter.dev/ai/ai-toolkit);[Firebase AI Logic pricing](https://firebase.google.com/docs/ai-logic/pricing) |
| Stream `stream_chat_flutter_ai` 0.3.0 | SOURCE CODE LICENSE AGREEMENT(专有许可,非 MIT/BSD/Apache)。许可证正文要求使用者是 Stream 的现有客户,且不是竞争对手;并限制把源码用于竞争性产品等。依赖 `stream_core_flutter`、渲染器包 `stream_chat_flutter_ai_a2ui` / `stream_chat_flutter_ai_openui` 的许可证页同为 SOURCE CODE LICENSE AGREEMENT(`openui` 包另注明 OpenUI 本身是 MIT,派生部分见 THIRD_PARTY_NOTICES) | 包文档称组件可不依赖 Stream 后端;许可证条款与后端依赖是两件事,商用前请法务/负责人核对许可证原文 | 若接入 Stream Chat / Stream 其它托管服务,计费在 Stream 服务层;勿把专有许可写成「Agent 能力不足」 | [包页 License 段](https://pub.dev/packages/stream_chat_flutter_ai);[license 正文](https://pub.dev/packages/stream_chat_flutter_ai/license);[stream_core_flutter/license](https://pub.dev/packages/stream_core_flutter/license);[a2ui/license](https://pub.dev/packages/stream_chat_flutter_ai_a2ui/license);[openui 包页](https://pub.dev/packages/stream_chat_flutter_ai_openui) |
| CopilotKit Flutter(`copilotkit_flutter` / `copilotkit` 0.1.0) | MIT | 客户端 SDK 连接 Copilot Runtime;托管平台(CopilotKit Intelligence)是另一层 | 区分客户端 SDK 许可证与托管平台计费。[pricing](https://www.copilotkit.ai/pricing) 与 [plans 文档](https://docs.copilotkit.ai/intelligence/plans) 对 Automatic Learning 等描述不一致,以签约/当前文档为准,需单独核对。不要把托管平台计费写成 Flutter SDK 的能力差异 | [copilotkit_flutter/license](https://pub.dev/packages/copilotkit_flutter/license);[copilotkit/license](https://pub.dev/packages/copilotkit/license);[pricing](https://www.copilotkit.ai/pricing);[plans](https://docs.copilotkit.ai/intelligence/plans) |
| `a2ui_flutter` 0.6.0 | Apache-2.0(主许可证);pub.dev 另标 MIT(许可证正文含 `eval/bin/transcrypt` 的 MIT 段) | 协议/渲染器层,不绑定特定会话托管 | 无独立厂商会话托管计费;模型与后端计费另算 | [pub.dev license](https://pub.dev/packages/a2ui_flutter/license) |
| `ag_ui` 0.3.0 | MIT | 事件协议客户端,非会话壳/托管 | 无独立会话托管计费;模型与后端计费另算 | [pub.dev license](https://pub.dev/packages/ag_ui/license) |
| OpenUI | MIT | 协议侧;Flutter 侧无官方运行时,当前依赖 Stream 第三方渲染器 | 协议本身无托管计费;若用 Stream 渲染器,另核 Stream 许可证与服务计费 | [OpenUI 仓库](https://github.com/thesysdev/openui)(与本文既有表述一致) |

**写法**:

- ✅ 「许可证与计费是选型时单独核对的维度,不等于模型/Agent 做不了某事」
- ✅ 「Stream 许可证正文要求现有客户身份;包文档称可不依赖 Stream 后端——两者分开写,商用前核对原文」
- ✅ 「CopilotKit 客户端 SDK 是 MIT;托管平台计费另核,且两处官方页面描述不一致时以签约/当前文档为准」
- ❌ 不要写具体单价
- ❌ 不要对专有许可下「不能用」等法律结论
- ❌ 不要把许可证或计费差异写成能力差异

---

### 停止生成与取消订阅边界(选型时单独核对)

会话壳定义里常写「中断/停止」,选型时要单独核对:**点停止后客户端停了什么**,以及**后端是否真的停止生成**。这与 MCP Apps 分发、GenUI 适用性、AG-UI 事件协议、许可证与计费是不同维度的问题。

**先区分三件容易混淆的事**:

1. **用户点「停止」**:停止当前这一轮回复的生成/显示。
2. **AG-UI / 工具审批里的 interrupt**:Agent 停下来等人给输入或批准,之后恢复,不是用户主动取消。
3. **登录、支付、正式下单**:必须回正式 App 的正式页面由人确认。这是产品策略与默认权限/审批,不要写成「Agent 不能自主执行」。

也不要把「客户端停止显示」写成「模型或后端一定停止计费/停止生成」。

**对照表**(核对日期 2026-12-14;未核对到的写「以官方文档为准 / 需自行实现」):

| 方案 | 停止入口 | 停止后客户端做什么 | 是否通知后端/中止连接 | 依据链接 |
|------|---------|------------------|---------------------|---------|
| 自研会话层 | 自行实现停止按钮 | 取消流订阅;保留已显示内容由自己定 | 是否通知后端由自己实现 | 需自行实现 |
| Flutter AI Toolkit(`flutter_ai_toolkit` 1.2.0) | `LlmChatView` 的 `onCancelCallback` / `cancelMessage` | `_onCancelMessage` 调用 `_pendingPromptResponse?.cancel()`;`cancel()` 取消的是对响应流的 `StreamSubscription` | 工具包文档没有说明会向后端发送停止请求;后端是否停止生成取决于 provider/后端实现,需自行核对。**不要写「AI Toolkit 会让模型停止」** | [llm_response.dart](https://github.com/flutter/ai/blob/main/lib/src/views/llm_chat_view/llm_response.dart);[onCancelCallback](https://pub.dev/documentation/flutter_ai_toolkit/latest/flutter_ai_toolkit/LlmChatView/onCancelCallback.html)(默认弹出带取消文案的 snackbar) |
| Stream `stream_chat_flutter_ai` 0.3.0(第三方,非 Flutter 团队官方) | `ChatComposer` 发送按钮在流式输出时变成停止按钮;`onStopPressed` | 停止动作交给宿主/后端回调;文档写「Stopping keeps what the reply had written so far; stopping before it starts keeps the person's message.」;`StreamingMessageView` 打字机可能落后于后端,建议用 `onFinished` 判断文字是否完全显示后再把停止按钮换回发送 | 示例 `() => myBackend.stopGenerating()`;`AIConversationTransport` 要求实现 `stop` 来停止 agent;若接入 Stream Chat,示例用 `channel.stopAIResponse()` | https://pub.dev/packages/stream_chat_flutter_ai |
| AG-UI Dart SDK `ag_ui` 0.3.0(事件协议客户端,不是会话壳) | `runAgent` 等接受 `cancelToken`;`cancelRun(runId)` | `CancelToken.cancel()` 停止向你的流投递事件;`cancelRun` 取消对应请求 token 并关闭活动流 | **不会中止底层 HTTP socket**,连接要等服务端关闭或系统空闲超时才释放;若需要真正中止连接,需为每次请求提供自定义 `IOClient` | https://pub.dev/packages/ag_ui ;[cancelRun](https://pub.dev/documentation/ag_ui/latest/ag_ui/AgUiClient/cancelRun.html) |
| CopilotKit Flutter / `copilotkit` 0.1.0 | 运行与停止分别 POST 到 `agent/.../run` 与 `agent/.../stop/...` | Web 上 stopping a run aborts the request;等待人工回答的工具调用期间,Stopping the agent answers the call as cancelled,所以 stop 会结束该轮 | Web 上会 abort request。**移动端连接中止行为以官方文档为准**,不要推断与 Web 完全相同 | https://pub.dev/packages/copilotkit |
| A2UI / `a2ui_flutter` | 不适用 | 渲染层,停止生成不属于它的职责 | 不适用 | 本文不重复 A2UI 接入步骤;见 `a2ui-flutter-generative-ui.md` |

**选型结论**(技术负责人可执行):

1. 选会话壳时,把「停止按钮是否存在」和「停止后后端是否真的停止生成」分开验收。
2. 用 `ag_ui` 自己接事件流时,取消投递不等于断开连接;需要停止后端时要单独设计。
3. 旅行场景示例:用户在行程草案生成中点停止,应保留已生成的草案文本并允许继续编辑;正式提交、登录、支付仍回正式页面由人确认。

---

### 会话历史持久化与恢复边界(选型时单独核对)

会话壳定义里常写「历史消息、持久化」,选型时要单独核对:**历史存在哪里**、**有没有序列化接口**、**谁负责落盘或跨设备同步**。这与 MCP Apps 分发、GenUI 适用性、AG-UI 事件协议、许可证与计费、停止生成是不同维度的问题。

**先区分几件容易混淆的事**:

1. **「提供历史序列化/反序列化接口」≠「框架自动把历史保存到本地」≠「跨设备同步」**。有 `toJson`/`fromJson` 只说明你能自己存;不等于 SDK 替你写磁盘,也不等于换手机还能续上。
2. **客户端显示的历史 ≠ 模型/后端持有的上下文**。谁负责把历史回传给模型(例如 `sendMessageStream` 自带 history、还是每次 `runAgent` 自己带 `messages`),要单独设计;不要默认「界面上能看到就等于模型记得」。
3. **A2UI 是渲染层,不管聊天历史**;surface 状态与会话消息不是一回事。
4. **登录、支付、正式下单仍必须回正式 App 的正式页面由人确认**。不要把任何持久化差异写成「Agent 不能自主执行」。

**对照表**(核对日期 2026-12-15;未核对到的写「官方文档未说明 / 需自行实现」):

| 方案 | 历史由谁持有(内存/宿主/后端) | 是否提供序列化接口 | 是否自带本地落盘 | 跨会话/跨设备恢复怎么做 | 依据链接 |
|------|---------------------------|------------------|----------------|----------------------|---------|
| 自研会话层 | 由自己决定(内存 / 本地 / 后端) | 自行设计 | 自行实现 | 自行实现(含跨设备同步策略) | 需自行实现 |
| Flutter AI Toolkit(`flutter_ai_toolkit` 1.2.0) | `LlmProvider.history`(内存中的 `ChatMessage` 列表);`sendMessageStream` 会在响应完成时写入 history | ✅ `ChatMessage.toJson` / `ChatMessage.fromJson`;读写后赋回 `_provider.history` | ❌ **不**自动落盘;官方 feature-integration 与 history 示例由**宿主自行写文件**;示例注明依赖文件系统,在不支持落盘的环境(如浏览器)不可用 | 同设备跨启动:宿主用 `toJson`/`fromJson` 自行保存再恢复。**跨设备同步官方文档未说明**,需自行实现 | [feature-integration · Chat serialization](https://docs.flutter.dev/ai/ai-toolkit/feature-integration);[ChatMessage](https://pub.dev/documentation/flutter_ai_toolkit/latest/flutter_ai_toolkit/ChatMessage-class.html);[LlmProvider.history](https://pub.dev/documentation/flutter_ai_toolkit/latest/flutter_ai_toolkit/LlmProvider-class.html);[history 示例](https://github.com/flutter/ai/blob/main/example/lib/history/history.dart) |
| Stream `stream_chat_flutter_ai` 0.3.0(Stream 公司第三方,非 Flutter 团队官方) | `AIConversation.messages` 为会话壳内存态;接 Stream Chat 时由 `ChannelTransport` 跟随 channel 的消息流 | `stream_chat_flutter_ai` 包页/文档**未**提供类似 AI Toolkit 的统一消息 `toJson`/`fromJson` 落盘 API;历史进出靠 `AIConversationTransport` 的 feed(`updateMessages` / `loadOlderMessages`) | ❌ AI 组件包本身**不**自带本地落盘。若接 Stream Chat,本地离线是**另一包** `stream_chat_persistence`(Stream Chat SDK),不是本包内置能力 | 接 Stream Chat:历史在 channel/后端,`loadOlderMessages` 拉更早消息;跨设备取决于 Stream Chat 后端与用户登录态。不接 Stream Chat:由宿主/自有后端负责持久化与恢复 | https://pub.dev/packages/stream_chat_flutter_ai ;[Conversation state](https://getstream.io/chat/docs/sdk/flutter/ai-components/conversation-state/);Stream Chat 离线另见 https://getstream.io/chat/docs/flutter-dart/flutter-offline/ (属 Stream Chat,非本包) |
| AG-UI Dart SDK `ag_ui` 0.3.0(事件协议客户端,不是会话壳) | 每次 `SimpleRunAgentInput.messages` 由调用方传入;运行中可收 `MessagesSnapshotEvent` 等事件。SDK **不是**会话壳,不替你持有长期聊天列表 | ✅ 消息模型有 `toJson` / `fromJson`(如 `UserMessage`);用于协议编解码,不是「自动持久化会话」 | ❌ 官方文档未说明本地落盘 | 跨会话/跨设备由宿主或后端保存消息后再塞进下一次 `runAgent` 输入。**不要把协议层 `toJson` 写成自动同步** | https://pub.dev/packages/ag_ui ;[UserMessage](https://pub.dev/documentation/ag_ui/latest/ag_ui/UserMessage-class.html);https://docs.ag-ui.com/sdk/dart/overview |
| CopilotKit Flutter / `copilotkit` 0.1.0(Very Good Ventures,非 Flutter 团队官方) | `CopilotAgentState.messages`(客户端内存);thread 由 Runtime 侧持有(是否持久取决于 Runtime 配置) | 有 `CopilotAgent.setMessages` / `addMessage` 可回填。**`Message` / `UserMessage` 官方 API 文档未列出统一的 `toJson`/`fromJson`**。`ThreadRecord.fromJson` 只覆盖线程元数据,不是完整消息历史 | ❌ 客户端包文档未说明自带本地落盘 | `connectAgent` 从 Runtime 为该 agent 当前 thread 保存的历史恢复;`switchAgentThread` 切换 thread;`ThreadsClient` 列/改线程元数据;`watchThreads` 可跨设备跟线程元数据变化。**消息本身能否跨设备恢复,取决于 Copilot Runtime 是否持久化 thread**(官方 Web 文档:无持久 store 时默认 in-memory runner 重启/换实例会丢)。不要把「有 `setMessages`」写成「自动本地持久化」 | https://pub.dev/packages/copilotkit ;[CopilotKitClient.connectAgent](https://pub.dev/documentation/copilotkit/latest/copilotkit/CopilotKitClient/connectAgent.html);[CopilotAgent.setMessages](https://pub.dev/documentation/copilotkit/latest/copilotkit/CopilotAgent/setMessages.html);[ThreadsClient](https://pub.dev/documentation/copilotkit/latest/copilotkit/ThreadsClient-class.html);线程生命周期(Web 文档,核对 Runtime 行为):https://docs.copilotkit.ai/threads-lifecycle |
| A2UI / `a2ui_flutter` 0.6.0 | 不适用(渲染 surface,不管聊天历史) | 不适用 | 不适用 | 不适用 | 本文不重复 A2UI 接入步骤;见 `a2ui-flutter-generative-ui.md` |

**选型结论**(技术负责人可执行):

1. 选会话壳时,把「能不能序列化」「会不会自动落盘」「跨设备谁同步」分开写进验收清单;有序列化接口 ≠ 自动持久化 ≠ 自动同步。
2. 旅行场景:用户隔天重新打开「海边酒店」会话,或换设备继续改行程草案——若选 AI Toolkit,需自建本地/后端存储并用 `ChatMessage.toJson`/`fromJson` 恢复,且跨设备需自研同步;若选 Stream 且消息进 channel,跨设备可跟 Stream Chat 后端与登录态走,但 AI 组件包本身不负责落盘;若选 CopilotKit,优先核对 Runtime 是否持久化 thread,再用 `connectAgent` / `switchAgentThread` 恢复,不要假设客户端会写本地库。
3. 正式提交行程、登录、支付仍回正式 App 页面由人确认;持久化只解决「对话与草案能不能续上」,不改变高风险操作回跳边界。

---

## 🚀 完整流程

下面用「旅行 App 要加 AI 对话功能,需要对话、推荐、对比、详情、预订」贯穿全流程。

### Step 0:明确需求与边界(人工决策)

**人工操作**:

列出产品需求:

1. **对话功能**:
   - 用户问「推荐海边酒店」、「天气如何」、「改行程」
   - Agent 回复:文字推荐、天气卡片、行程草案

2. **交互功能**:
   - 对比三家酒店(价格/评分/设施)
   - 筛选条件(价格区间/星级/设施)
   - 编辑行程草案

3. **确定性功能**:
   - 酒店详情页(图片/评论/设施/地图)
   - 景区详情页
   - 预订页面(填写信息)
   - 支付页面(确认金额/支付方式)
   - 登录页面(手机号/验证码/密码)
   - 订单列表

4. **高风险操作**:
   - 登录授权
   - 预订确认
   - 支付
   - 正式下单

**边界判断**:

```markdown
| 功能 | 对话里能做吗 | 还是回正式页面 | 判断依据 |
|------|------------|-------------|---------|
| 推荐酒店 | ✅ 能 | 对话里展示 | 低风险,只读 |
| 对比三家酒店 | ✅ 能 | 对话里展示(GenUI) | 低风险,交互展示 |
| 查看详情 | ⚠️ 可选 | 建议跳转详情页 | 结构固定,确定性 UI 更快 |
| 修改行程草案 | ✅ 能 | 对话里展示(GenUI) | 中风险,可撤销 |
| 预订酒店 | ❌ 不建议 | **必须回预订页** | 高风险,需完整信息 |
| 支付 | ❌ 绝不 | **必须回支付页** | 高风险,不可逆 |
| 登录 | ❌ 绝不 | **必须回登录页** | 高风险,账户安全 |
```

**检查清单**:

- [ ] 列出了所有需要对话的场景
- [ ] 明确了哪些操作必须回正式页面
- [ ] 团队达成共识(产品、技术、安全)

---

### Step 1:审计现有产品需求(人工 + AI)

**AI 提示词**(使用 `prompts/conversation/audit-conversation-approach.md`):

```markdown
请审计我的产品需求,判断该自研会话层、用对话框架,还是加 A2UI/事件协议。

**产品描述**:旅行 App,用户可与 AI 助手对话,询问推荐、查天气、改行程、预订酒店。

**具体需求**:
1. 对话:推荐海边酒店、查天气、改行程
2. 交互:对比三家酒店(价格/评分/设施)、筛选、编辑行程
3. 确定性:酒店详情、预订、支付、登录
4. 高风险:登录、预订、支付必须回正式页面

**现有技术栈**:Flutter 3.50、已有登录/支付/详情页

**要求**:
1. 判断该用哪种会话壳(自研/Flutter AI Toolkit/Stream)
2. 判断哪些场景需要 A2UI GenUI
3. 判断哪些必须回正式页面
4. 画出分层方案
5. 给出决策依据与风险评估
```

**AI 输出示例**:

```markdown
## 审计结果

### 会话壳选择:Flutter AI Toolkit

**理由**:
- 快速搭建,官方维护
- 支持流式、附件、历史序列化
- 无特殊品牌化要求
- 可自定义 `LlmProvider` 连接已有后端

### GenUI 场景

| 场景 | 是否需要 GenUI | 理由 |
|------|--------------|------|
| 推荐酒店(文字) | ❌ 不需要 | 纯文本,会话壳足够 |
| 对比三家酒店 | ✅ 需要 | 交互对比表,随推荐变化 |
| 筛选条件 | ✅ 需要 | 动态筛选器,随用户调整 |
| 编辑行程草案 | ⚠️ 可选 | 可用 GenUI 或确定性编辑页 |
| 酒店详情 | ❌ 不需要 | 结构固定,确定性 UI 更快 |

### 必须回正式页面

| 操作 | 必须回正式页面 | 理由 |
|------|-------------|------|
| 登录 | ✅ 必须 | 账户安全,不要在聊天里输入密码 |
| 预订 | ✅ 必须 | 需完整信息填写(姓名/电话/证件) |
| 支付 | ✅ 必须 | 不可逆交易,必须人确认 |
| 详情 | ⚠️ 建议 | 结构固定,跳转更快 |

### 分层方案

```
Flutter AI Toolkit(会话壳)
  │
  ├─ 文本回复 → 直接显示
  ├─ 工具调用 → 自定义卡片
  ├─ 对比/筛选 → A2UI GenUI surface(嵌入消息中)
  │
  └─ 高风险操作 → 回跳正式页面
       ├─ 登录页
       ├─ 预订页
       ├─ 支付页
       └─ 详情页
```

### 风险评估

| 风险 | 等级 | 缓解措施 |
|------|------|---------|
| GenUI 组件过重 | 中 | 限制组件树深度,监控渲染耗时 |
| 用户在聊天里支付 | 高 | 产品设计强制回跳,不提供支付入口 |
| Agent 伪造登录界面 | 中 | A2UI 白名单组件,不注册敏感输入框 |
```

**人工审查**:

- 确认会话壳选择是否合理
- 确认 GenUI 场景边界
- 确认高风险操作回跳路径

---

### Step 2:起草分层架构(人工 + AI)

**AI 提示词**(使用 `prompts/conversation/draft-conversation-architecture.md`):

```markdown
请为我起草分层方案,明确各层职责。

**决策结果**(来自 Step 1):
- 会话壳:Flutter AI Toolkit
- GenUI 场景:对比三家酒店、筛选条件
- 回正式页面:登录、预订、支付、详情

**要求**:
1. 画出架构图(文字 ASCII 图)
2. 明确各层职责
3. 给出数据流向
4. 给出必做回跳点清单
5. 给出实现步骤(不要完整代码,只要关键步骤)
```

**AI 输出示例**:

```markdown
## 分层架构

```
┌──────────────────────────────────────────────────────────┐
│ Flutter AI Toolkit(LlmChatView)                           │
│ ├─ 负责:历史消息、输入框、流式文本、附件                      │
│ └─ 自定义 LlmProvider 连接已有后端                          │
└──────────────────────────────────────────────────────────┘
              │ 用户输入 & Agent 回复
              ↓
┌──────────────────────────────────────────────────────────┐
│ 自定义 ResponseBuilder                                     │
│ ├─ 文本回复 → 显示文本                                       │
│ ├─ 工具调用 → 显示自定义卡片                                 │
│ ├─ GenUI 标记 → 渲染 A2uiSurface(嵌入消息中)                │
│ └─ 回跳标记 → Navigator.push 到确定性页面                    │
└──────────────────────────────────────────────────────────┘
              │ 条件分支
              ↓
┌──────────────────────────────────────────────────────────┐
│ A2UI GenUI Surface(嵌入消息中)                              │
│ ├─ 对比三家酒店卡片                                           │
│ ├─ 筛选条件(价格/星级/设施)                                   │
│ └─ 用户点击 → 回传 action 给 Agent 或跳转详情页               │
└──────────────────────────────────────────────────────────┘
              │ 高风险操作
              ↓
┌──────────────────────────────────────────────────────────┐
│ 确定性页面(Navigator.push)                                 │
│ ├─ 酒店详情页(StatefulWidget)                              │
│ ├─ 预订页面(Form + 信息填写)                                │
│ ├─ 支付页面(支付方式选择 + 确认)                              │
│ └─ 登录页面(手机号 + 验证码/密码)                             │
└──────────────────────────────────────────────────────────┘
```

## 数据流向

1. **用户输入 → 后端**:
   - `LlmProvider.sendMessageStream(prompt)` → WebSocket/HTTP → 后端

2. **后端 → Agent → 回复**:
   - 后端调 Agent,Agent 返回:
     - 文本 → 直接显示
     - 工具调用 → 自定义卡片
     - GenUI JSON → `MessageProcessor.processMessages(json)` → `A2uiSurface`

3. **用户交互 → 回传**:
   - GenUI action → `outboundListener` → 发送给 Agent
   - 点击「查看详情」→ `Navigator.push(HotelDetailPage(hotelId))`

4. **高风险操作 → 回跳**:
   - 点击「预订」→ `Navigator.push(BookingPage(hotelId))`
   - 点击「登录」→ `Navigator.push(LoginPage())`
   - 预订完成 → 支付页 → 支付完成 → 返回聊天(显示订单号)

## 必做回跳点清单

- [ ] 登录授权(不要在聊天里输入密码)
- [ ] 预订确认(需填写完整信息:姓名/电话/证件)
- [ ] 支付(不要在聊天气泡/GenUI surface 里完成)
- [ ] 正式下单(不可逆交易)

## 实现步骤

1. **搭建 Flutter AI Toolkit**:
   - 安装 `flutter_ai_toolkit`
   - 实现自定义 `LlmProvider` 连接已有后端
   - 配置 `LlmChatView`

2. **实现自定义 ResponseBuilder**:
   - 解析 Agent 回复 JSON
   - 识别:文本 / 工具调用 / GenUI 标记 / 回跳标记
   - 渲染对应 Widget

3. **接入 A2UI(按需)**:
   - 安装 `a2ui_flutter` / `a2ui_core`
   - 创建 `MessageProcessor` + `basicCatalog()`
   - 在 `ResponseBuilder` 中嵌入 `A2uiSurface`
   - 监听 `onAction` 回传 Agent

4. **实现回跳逻辑**:
   - Agent 回复包含 `{"action": "navigate", "page": "hotel_detail", "hotelId": "123"}`
   - `ResponseBuilder` 解析并调用 `Navigator.push`

5. **测试高风险路径**:
   - 模拟用户点击「预订」→ 跳转预订页
   - 模拟用户点击「登录」→ 跳转登录页
   - 确认支付页不在聊天里

## 风险缓解

| 风险 | 缓解措施 |
|------|---------|
| GenUI 组件过重 | 遵守协议的深度上限(a2ui_core 当前为全局深度上限 50),监控渲染耗时 |
| 用户误在聊天里支付 | 产品设计不提供支付入口,只提供回跳 |
| Agent 伪造登录界面 | A2UI 不注册 `TextField`(密码输入) |
```

**人工审查**:

- 确认架构图清晰
- 确认数据流向合理
- 确认必做回跳点无遗漏

---

### Step 3:选择最小可行组合(人工决策)

**目标**:不要一次性实现所有功能,先跑通最小路径。

**最小可行组合(MVP)**:

1. **阶段 1:基础对话**:
   - Flutter AI Toolkit + 自定义 `LlmProvider`
   - 只支持文本回复
   - 验证:用户能问问题,Agent 能回复文本

2. **阶段 2:自定义卡片**:
   - 在 `ResponseBuilder` 中渲染工具调用卡片(如天气卡片)
   - 验证:Agent 调工具,客户端显示卡片

3. **阶段 3:GenUI surface**:
   - 接入 A2UI,渲染「对比三家酒店」卡片
   - 验证:Agent 返回 GenUI JSON,客户端渲染交互界面

4. **阶段 4:回跳确定性页面**:
   - 实现「查看详情」→ 跳转详情页
   - 实现「预订」→ 跳转预订页 → 支付页
   - 验证:高风险操作回正式 App

**检查清单**:

- [ ] 明确了 MVP 范围
- [ ] 每个阶段都有可验证的输出
- [ ] 不要过度设计

---

### Step 4:对照官方文档核对能力与版本(人工操作)

**核对清单**:

1. **Flutter AI Toolkit**:
   - [ ] 访问 https://docs.flutter.dev/ai/ai-toolkit
   - [ ] 确认 `LlmChatView` 支持自定义 `LlmProvider`
   - [ ] 确认 `ResponseBuilder` 能渲染自定义 Widget
   - [ ] 确认历史序列化/反序列化 API

2. **A2UI 1.0**:
   - [ ] 访问 https://pub.dev/packages/a2ui_flutter
   - [ ] 确认当前版本(本文核对为 0.6.0)
   - [ ] 确认 `MessageProcessor` + `basicCatalog()` API
   - [ ] 确认 `callAgentFunction` 可用性
   - [ ] 若需 Stream 渲染器,验证 a2ui_core 版本是否冲突

3. **Stream AI 组件**(若选用):
   - [ ] 访问 https://pub.dev/packages/stream_chat_flutter_ai
   - [ ] 确认当前版本(本文核对为 0.3.0)
   - [ ] 确认是否真的可不依赖 Stream 后端
   - [ ] 确认工具审批/授权视图 API

**版本记录**:

在技术文档中记录核对的版本号与日期,避免未来混乱。

---

### Step 5:落地实现(人工 + AI)

**这一步的 AI 辅助**:

- 用已有工作流 `workflows/a2ui-flutter-generative-ui.md` 接入 A2UI
- 用本仓库提示词生成具体代码(如 `prompts/state/generate-riverpod-provider.md` 管理会话状态)
- 用 `prompts/testing/generate-widget-test.md` 生成测试

**不要**:

- ❌ 不要重复写一份 A2UI 接入教程
- ❌ 不要在本工作流里贴完整代码(链接已有工作流)
- ❌ 不要把选型文档变成实现教程

**关键步骤**(概要,详见各专项工作流):

1. 安装依赖:
   ```bash
   flutter pub add flutter_ai_toolkit a2ui_flutter a2ui_core
   ```

2. 实现自定义 `LlmProvider`(连接已有后端)

3. 配置 `LlmChatView` + 自定义 `ResponseBuilder`

4. 接入 A2UI(见已有工作流)

5. 实现回跳逻辑(`Navigator.push`)

6. 测试

---

### Step 6:验证清单与常见误区

**验证清单**:

**基础对话**:

- [ ] 用户能输入问题
- [ ] Agent 能流式回复文本
- [ ] 历史消息正确显示
- [ ] 附件(图片/文件)能上传
- [ ] 点停止后,客户端停止显示,并核对后端是否停止生成(按上表)

**GenUI surface**(若使用):

- [ ] Agent 返回 GenUI JSON 能渲染
- [ ] 用户点击/输入能回传 Agent
- [ ] 遵守协议的深度上限(a2ui_core 当前为全局深度上限 50 用于函数调用嵌套),并监控渲染耗时
- [ ] 错误被捕获(无崩溃)

**回跳确定性页面**:

- [ ] 「查看详情」跳转详情页
- [ ] 「预订」跳转预订页
- [ ] 「支付」跳转支付页
- [ ] 「登录」跳转登录页
- [ ] **绝不**在聊天里完成支付/登录

**安全**:

- [ ] 高风险操作回正式 App
- [ ] A2UI 只注册必要组件(不注册敏感输入框)
- [ ] 监控 GenUI 渲染性能

**常见误区**:

| 误区 | 正确做法 |
|------|---------|
| ❌ 把会话壳、事件协议、GenUI 混为一谈 | ✅ 分层理解:会话壳负责聊天窗口,GenUI 负责交互界面 |
| ❌ 把「默认需人确认」当成「Agent 做不了」 | ✅ 区分技术能力与产品策略 |
| ❌ 在聊天气泡里完成支付 | ✅ 支付必须回正式 App,不要在对话里完成 |
| ❌ 把 Stream 说成「Flutter 官方」 | ✅ Stream 是第三方包,不是 Flutter 团队官方 |
| ❌ 重复写一份 A2UI 接入教程 | ✅ 链接已有工作流 `a2ui-flutter-generative-ui.md` |
| ❌ 把 AG-UI 写成 A2UI | ✅ AG-UI 是事件协议,A2UI 是 UI 描述 |
| ❌ 把确定性详情页用 GenUI 渲染 | ✅ 结构固定的页面用确定性 UI 更快 |

---

## 🔧 常见问题(FAQ)

### 1. 我该用 Flutter AI Toolkit 还是自研会话层?

**决策依据**:

- **用 Flutter AI Toolkit**:
  - 快速搭建,官方维护
  - 无特殊品牌化要求
  - 可自定义 `LlmProvider` 连接已有后端

- **自研会话层**:
  - 已有自研 IM 系统
  - 对品牌化/动画/交互有极高要求
  - 需要与复杂业务流程深度集成

见本文决策表。

---

### 2. GenUI(A2UI)和会话壳(Flutter AI Toolkit)是什么关系?

**两者不冲突,是不同层次**:

- **会话壳(Flutter AI Toolkit)**:负责聊天窗口(历史消息、输入框、流式文本)
- **GenUI(A2UI)**:负责 Agent 生成的交互界面(对比、筛选、编辑)

**组合方式**:

- Flutter AI Toolkit 的 `ResponseBuilder` 中,当 Agent 返回 GenUI JSON 时,渲染 `A2uiSurface`
- 其余回复(文本/工具调用)仍用会话壳默认显示

见本文「组合推荐」。

---

### 3. 登录、支付、下单能在对话里完成吗?

**不能在对话气泡或 GenUI surface 里完成,必须回正式 App 由人确认**。

**理由**:

- **登录**:不要在聊天里输入密码,风险高
- **支付**:不可逆交易,必须在正式页面人工确认
- **下单**:同支付,不可逆

**正确做法**:

- Agent 回复:「您要预订这家酒店吗?点击这里填写信息」
- 用户点击 → `Navigator.push(BookingPage(hotelId))`
- 预订页 → 支付页 → 支付完成 → 返回聊天显示订单号

见本文「组合推荐」的高风险操作边界。

---

### 4. Stream `stream_chat_flutter_ai` 是 Flutter 官方包吗?

**不是**。

- **Stream `stream_chat_flutter_ai`**:Stream 公司的官方包
- **Flutter AI Toolkit**:Flutter 团队官方包

**说明**:

- Stream 包功能丰富(工具审批/授权 UI、代码高亮、图表)
- 但依赖 Stream 设计体系(`stream_core_flutter`)
- 包文档称可不依赖 Stream 后端,但需再核对
- 若选用,必须标明「Stream 官方包,非 Flutter 团队官方」

---

### 5. AG-UI 和 A2UI 有什么区别?

**AG-UI**:

- **Agent 事件协议**
- 传递:文本增量、工具调用、人机确认事件
- 官方文档:https://docs.ag-ui.com/

**A2UI**:

- **生成式 UI 协议**
- 传递:组件树 JSON(`createSurface` / `updateComponents`)
- 官方文档:https://a2ui.org

**区别**:

- AG-UI 解决「Agent 告诉客户端发生了什么」(事件流)
- A2UI 解决「Agent 生成什么界面」(UI 描述)
- 两者可组合:AG-UI 传事件,A2UI 渲染界面

**注意**:

- 不要把 AG-UI 写成 A2UI
- 不要把 A2UI 写成 AG-UI
- `ag_ui` 是 AG-UI 事件协议的 Dart 客户端(事件协议层),不是会话壳/聊天 UI;用了仍需会话壳显示消息
- 第三方包(如 `agentivity_ag_ui`)必须标明第三方,且不要与 `ag_ui` 混为一谈

---

### 6. 我需要 AG-UI 吗?

**看情况**:

- **需要**:
  - Agent 后端已使用 AG-UI 协议
  - 需要细粒度控制事件(区分文本/工具/确认)
  - 需要与 GenUI 协议分离事件传递

- **不需要**:
  - Agent 只返回文本或简单 JSON
  - 会话壳(如 Flutter AI Toolkit)已处理事件
  - 不想增加复杂度

**Dart 客户端边界**:若接 AG-UI,可用文档所列 Dart SDK `ag_ui`(事件协议客户端,不是会话壳)。安装版本以 pub.dev 当前版本为准,不要照抄文档示例里的 `^1.0.0`。确认类事件仍不替代正式 App 上的登录/支付/下单确认。

**本文不深入 AG-UI 实现**,若需要,参考官方文档。

---

### 7. 酒店详情页该用 GenUI 还是确定性 UI?

**推荐:确定性 UI**。

**理由**:

- 酒店详情页结构固定(图片/评论/设施/地图)
- 每次展示相同结构,只是数据不同
- 确定性 UI 更快、更可预测
- GenUI 适合「随上下文推理而变化的界面」,详情页不符合

**例外**:

- 若 Agent 要根据用户偏好「个性化调整详情页布局」(如过敏用户优先显示无过敏源设施),才考虑 GenUI
- 但这种场景少见,成本高

---

### 8. 我该一次性实现所有功能,还是分阶段?

**强烈建议分阶段**。

**推荐顺序**:

1. **阶段 1**:基础对话(文本回复)
2. **阶段 2**:自定义卡片(工具调用)
3. **阶段 3**:GenUI surface(交互界面)
4. **阶段 4**:回跳确定性页面(高风险操作)

**理由**:

- 每个阶段都有可验证的输出
- 降低风险,快速迭代
- 避免过度设计

见 Step 3。

---

### 9. 我能同时用 Flutter AI Toolkit 和 Stream AI 组件吗?

**技术上可以,但不推荐**。

**理由**:

- 两者都提供会话壳(聊天窗口)
- 功能重叠,增加复杂度
- 除非你需要 Stream 的特定组件(如工具审批 UI),且愿意混用

**推荐**:

- 选一个作为会话壳(Flutter AI Toolkit 或 Stream)
- 若需要 GenUI,两者都可搭配 A2UI

---

### 10. 本文和 `a2ui-flutter-generative-ui.md` 有什么区别?

**本文**:

- **选型/对比**工作流
- 讲「何时选、和谁组合、边界在哪」
- 覆盖:会话壳、事件协议、GenUI、确定性页面
- 不重复 A2UI 接入步骤

**`a2ui-flutter-generative-ui.md`**:

- **接入/实现**工作流
- 讲「如何渲染 A2UI」
- 包含:安装、MessageProcessor、catalog、验证
- 完整接入教程

**关系**:

- 先看本文做选型决策
- 若决定用 A2UI,再看 `a2ui-flutter-generative-ui.md` 接入
- 本文链接那份工作流,不重复其内容

---

### 11. MCP / MCP Apps 和 Flutter 客户端会话壳是什么关系?

**关键区分**:

- **MCP**:Agent ↔ Tools & Data 的工具协议
- **MCP Apps**:MCP 的官方扩展,让服务器返回交互式 HTML,在外部 MCP 宿主(如 Claude Desktop、ChatGPT)里渲染
- **不是 Flutter 聊天框架的替代选项**

**三层协议(AG-UI 官方文档)**:

- Agent ↔ User Interaction:AG-UI
- Agent ↔ Tools & Data:MCP
- Agent ↔ Agent:A2A

**Flutter App 内对话场景**:

- 继续用会话壳(自研 / Flutter AI Toolkit / Stream)+ 可选 AG-UI 事件协议 + 可选 A2UI GenUI
- MCP 可作为工具调用的传输协议(A2UI 官方 MCP 集成方式 1 和 2)
- MCP Apps 解决的是「界面出现在别人的 MCP 宿主里」或「在 A2UI web surface 里嵌第三方 HTML」

**Flutter 侧 MCP Apps 支持现状**:

- **a2ui_flutter 0.6.0 basic catalog**:没有 `McpApp`、`WebView`、`iframe`
- **不要写 a2ui_flutter 已支持嵌入 MCP Apps**
- 若提到社区包 `flutter_genui_mcp`,必须标明第三方、非官方
- 更稳妥做法:**以 a2ui_flutter 官方文档为准**

**产品分发场景**:

- 若要把助手分发到 Claude / ChatGPT / VS Code:这是外部宿主分发,单独决策
- **不要因此替换 App 内会话壳**

见本文 ### 8。

---

## 📚 最佳实践

### 1. 先确定性 UI,再 GenUI

不要为了用 GenUI 而用。先评估确定性 UI 能否满足,再考虑 GenUI。

---

### 2. 高风险操作必须回正式 App

**硬边界**:

- 登录、支付、下单 → **必须回正式 App**
- 不要在聊天气泡/GenUI surface 里完成
- 产品设计强制回跳,不提供入口

---

### 3. 分层清晰,职责单一

**会话壳**:

- 负责:聊天窗口
- 不管:Agent 能力、UI 描述

**事件协议**:

- 负责:事件传递
- 不管:如何渲染

**GenUI**:

- 负责:交互界面
- 不管:聊天历史

**确定性页面**:

- 负责:固定流程
- 不管:是否对话

---

### 4. 渐进式接入,避免过度设计

见 Step 3 最小可行组合。

---

### 5. 团队培训与共识

确保团队了解:

- 四个层次的定位与边界
- 高风险操作回跳硬要求
- GenUI 适用场景与限制
- 官方文档最新变化

---

## 🔗 相关资源

### 官方文档(已核对,2026-12-08)

**Flutter AI Toolkit**:

- 官方文档:https://docs.flutter.dev/ai/ai-toolkit
- pub.dev:https://pub.dev/packages/flutter_ai_toolkit
- 功能集成:https://docs.flutter.dev/ai/ai-toolkit/feature-integration

**A2UI 1.0**:

- 官方博客:https://flutter.dev/blog/a2ui-launch (2026-11-17)
- A2UI 协议:https://a2ui.org/specification/v1.0-a2ui/
- pub.dev:https://pub.dev/packages/a2ui_flutter (版本 0.6.0,0.6.0 要求 a2ui_core ^0.10.0)
- pub.dev:https://pub.dev/packages/a2ui_core (版本 0.10.0)
- pub.dev:https://pub.dev/packages/a2ui_agent (版本 0.6.0)
- **已停用前身包**:https://pub.dev/packages/genui (版本 0.10.4;pub.dev 已标 discontinued / replaced by a2ui_flutter,核对日期 2026-12-12;README 亦称由 a2ui_flutter、a2ui_core、a2ui_agent 共同替代)

**Stream 生成式 UI 渲染器**(第三方):

- pub.dev:https://pub.dev/packages/stream_chat_flutter_ai_a2ui (版本 0.3.0,绑定 Stream 会话壳)
- pub.dev:https://pub.dev/packages/stream_chat_flutter_ai_openui (版本 0.3.0,绑定 Stream 会话壳)

**OpenUI**:

- OpenUI 仓库:https://github.com/thesysdev/openui (MIT,无官方 Flutter 运行时)

**CopilotKit Flutter SDK**(第三方,Very Good Ventures):

- pub.dev:https://pub.dev/packages/copilotkit_flutter (版本 0.1.0)
- pub.dev:https://pub.dev/packages/copilotkit (版本 0.1.0)
- 仓库:https://github.com/VGVentures/copilotkit_flutter_sdk

**Stream AI 组件**(第三方):

- pub.dev:https://pub.dev/packages/stream_chat_flutter_ai (版本 0.3.0)
- 官方文档:https://getstream.io/chat/docs/sdk/flutter/ai-components/

**AG-UI**(若需要):

- 官方文档:https://docs.ag-ui.com/ (若写入,以当前文档为准)
- Dart SDK 文档:https://docs.ag-ui.com/sdk/dart/overview (`ag_ui`;安装版本以 pub.dev 为准,核对日期 2026-12-12)
- pub.dev:`ag_ui` https://pub.dev/packages/ag_ui (0.3.0;事件协议客户端,非会话壳)

**MCP / MCP Apps**:

- MCP 核心协议:https://modelcontextprotocol.io/
- MCP Apps 扩展:https://modelcontextprotocol.io/extensions/apps/overview
- MCP Apps 博客:https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/ (2026-01-26)
- A2UI 的 MCP 集成指南:https://a2ui.org/guides/mcp-overview/
- 在 A2UI 里嵌入 MCP Apps:https://a2ui.org/guides/mcp-apps-in-a2ui/
- 在 MCP Apps 里显示 A2UI:https://a2ui.org/guides/a2ui-in-mcp-apps/

### 许可证与计费来源(已核对,2026-12-13)

- Flutter AI Toolkit 许可证:https://pub.dev/packages/flutter_ai_toolkit/license (BSD-3-Clause)
- Flutter AI Toolkit 文档(`firebase_options.dart` 安全提醒):https://docs.flutter.dev/ai/ai-toolkit
- Firebase AI Logic pricing:https://firebase.google.com/docs/ai-logic/pricing
- Stream `stream_chat_flutter_ai` 包页 License 段:https://pub.dev/packages/stream_chat_flutter_ai
- Stream `stream_chat_flutter_ai` 许可证正文:https://pub.dev/packages/stream_chat_flutter_ai/license
- Stream `stream_core_flutter` 许可证:https://pub.dev/packages/stream_core_flutter/license
- Stream `stream_chat_flutter_ai_a2ui` 许可证:https://pub.dev/packages/stream_chat_flutter_ai_a2ui/license
- Stream `stream_chat_flutter_ai_openui` 包页(含 OpenUI MIT / THIRD_PARTY_NOTICES 说明):https://pub.dev/packages/stream_chat_flutter_ai_openui
- Stream `stream_chat_flutter_ai_openui` 许可证正文:https://pub.dev/packages/stream_chat_flutter_ai_openui/license
- CopilotKit Flutter 许可证:https://pub.dev/packages/copilotkit_flutter/license (MIT)
- CopilotKit 核心包许可证:https://pub.dev/packages/copilotkit/license (MIT)
- CopilotKit pricing:https://www.copilotkit.ai/pricing
- CopilotKit Intelligence plans:https://docs.copilotkit.ai/intelligence/plans
- `a2ui_flutter` 许可证:https://pub.dev/packages/a2ui_flutter/license (Apache-2.0, MIT)
- `ag_ui` 许可证:https://pub.dev/packages/ag_ui/license (MIT)
- OpenUI 仓库:https://github.com/thesysdev/openui (MIT)

**停止与取消来源**(已核对,2026-12-14):

- Flutter AI Toolkit `llm_response.dart`:`https://github.com/flutter/ai/blob/main/lib/src/views/llm_chat_view/llm_response.dart`
- Flutter AI Toolkit `onCancelCallback`:`https://pub.dev/documentation/flutter_ai_toolkit/latest/flutter_ai_toolkit/LlmChatView/onCancelCallback.html`
- Stream `stream_chat_flutter_ai`:`https://pub.dev/packages/stream_chat_flutter_ai`
- AG-UI Dart SDK `ag_ui`:`https://pub.dev/packages/ag_ui`
- AG-UI `cancelRun`:`https://pub.dev/documentation/ag_ui/latest/ag_ui/AgUiClient/cancelRun.html`
- CopilotKit / `copilotkit`:`https://pub.dev/packages/copilotkit`

### 会话历史与持久化来源(已核对,2026-12-15)

- Flutter AI Toolkit feature-integration(含 Chat serialization/deserialization):https://docs.flutter.dev/ai/ai-toolkit/feature-integration
- Flutter AI Toolkit `ChatMessage`:`https://pub.dev/documentation/flutter_ai_toolkit/latest/flutter_ai_toolkit/ChatMessage-class.html`
- Flutter AI Toolkit `LlmProvider.history`:`https://pub.dev/documentation/flutter_ai_toolkit/latest/flutter_ai_toolkit/LlmProvider-class.html`
- Flutter AI Toolkit history 示例:`https://github.com/flutter/ai/blob/main/example/lib/history/history.dart`
- Stream `stream_chat_flutter_ai`:`https://pub.dev/packages/stream_chat_flutter_ai`
- Stream AI Conversation state:`https://getstream.io/chat/docs/sdk/flutter/ai-components/conversation-state/`
- Stream Chat 离线持久化(属 Stream Chat SDK,非 `stream_chat_flutter_ai` 内置):`https://getstream.io/chat/docs/flutter-dart/flutter-offline/`
- AG-UI Dart SDK `ag_ui`:`https://pub.dev/packages/ag_ui`
- AG-UI `UserMessage`:`https://pub.dev/documentation/ag_ui/latest/ag_ui/UserMessage-class.html`
- AG-UI Dart overview:`https://docs.ag-ui.com/sdk/dart/overview`
- CopilotKit / `copilotkit`:`https://pub.dev/packages/copilotkit`
- CopilotKit `connectAgent`:`https://pub.dev/documentation/copilotkit/latest/copilotkit/CopilotKitClient/connectAgent.html`
- CopilotKit `setMessages`:`https://pub.dev/documentation/copilotkit/latest/copilotkit/CopilotAgent/setMessages.html`
- CopilotKit `ThreadsClient`:`https://pub.dev/documentation/copilotkit/latest/copilotkit/ThreadsClient-class.html`
- CopilotKit Thread & History Lifecycle(Web 文档,核对 Runtime 持久化行为):`https://docs.copilotkit.ai/threads-lifecycle`

---

### 本仓库相关工作流

**A2UI 接入**:

- [workflows/a2ui-flutter-generative-ui.md](a2ui-flutter-generative-ui.md) — A2UI 1.0 接入教程(本文不重复其内容)

**Flutter AI Toolkit**:

- [workflows/flutter-ai-agent-plugins.md](flutter-ai-agent-plugins.md) — 官方 AI Agent 插件(开发时工具,与本文互补)

**状态管理**:

- [workflows/riverpod-state-refactor.md](riverpod-state-refactor.md) — 若需 Riverpod 管理会话状态

**测试**:

- [workflows/widget-test-generation.md](widget-test-generation.md) — 生成会话壳 Widget 测试
- [workflows/patrol-ui-automation.md](patrol-ui-automation.md) — 端到端测试对话流程

---

### 配套提示词

- **审计对话方案**:[prompts/conversation/audit-conversation-approach.md](../prompts/conversation/audit-conversation-approach.md)
- **起草分层架构**:[prompts/conversation/draft-conversation-architecture.md](../prompts/conversation/draft-conversation-architecture.md)
- **场景方案边界映射**:[prompts/conversation/map-scenario-boundaries.md](../prompts/conversation/map-scenario-boundaries.md)
- **审计 GenUI 适用性**:[prompts/genui/audit-genui-fit.md](../prompts/genui/audit-genui-fit.md)

---

## 📝 总结

Flutter 客户端对话功能选型,核心是「先分层,再选型」:

1. **会话壳**:自研 / Flutter AI Toolkit / Stream → 负责聊天窗口
2. **事件协议**:AG-UI / 自定义 / 无 → 负责事件传递
3. **GenUI**:A2UI / 无 → 负责交互界面
4. **确定性页面**:传统 Widget → 负责固定流程与高风险操作

**硬边界**:

- 登录、支付、下单 → **必须回正式 App**
- 不要在聊天气泡/GenUI surface 里完成
- GenUI 不替代确定性 UI

**决策流程**:

1. 审计需求(Step 1)
2. 起草分层架构(Step 2)
3. 选择最小可行组合(Step 3)
4. 对照官方文档核对(Step 4)
5. 落地实现(Step 5)
6. 验证清单(Step 6)

**先审计,再分层,最后选型。确保每一步都有清晰的职责与边界。**

# A2UI 1.0 与 a2ui_flutter 生成式 UI（GenUI）接入工作流

**在 Flutter 应用里渲染 Agent 生成的交互界面，实现动态、个性化的用户体验**

> 作者：Loong (SSLoong) | 日期：2026-12-01

本文对齐 **A2UI 协议 v1.0**、**a2ui_flutter 0.5.0**、**a2ui_core 0.9.0**、**a2ui_agent 0.5.0**（pub.dev 2026-12-01 核对）以及 **Flutter 3.50.1**（2026-11-20 发布）。先访问 [pub.dev/packages/a2ui_flutter](https://pub.dev/packages/a2ui_flutter) 确认当前最新版本。

---

## 📋 背景

A2UI（Agent-to-UI）是 Flutter 官方 2026-11-17 发布的**生成式 UI（Generative UI）框架**，让 AI Agent 根据用户的开放式请求，实时生成与渲染交互界面。与传统确定性 UI（表单、列表、导航）不同，GenUI 适合**界面必须随上下文推理而变化**的场景。

官方博客发布：[flutter.dev/blog/a2ui-launch](https://flutter.dev/blog/a2ui-launch)（Andrew Brogdon, Vishal Prabhu Motwani, 2026-11-17）

**核心理念：**

- **生成式 UI 不替代确定性 UI**：标准表单、列表、Tab 仍是快速、可预测的首选。GenUI 适合需要「在开放式上下文中推理后构建界面」的场景。
- **协议与渲染分离**：Agent 通过 A2UI 协议发送 JSON 消息（描述组件树与数据绑定），Flutter 应用用 `a2ui_flutter` 包渲染成原生 Material widget。
- **安全与可控**：只渲染你注册的组件；护栏校验避免非法嵌套；不可信 Agent 视为潜在钓鱼式 UI 或过重布局。

**A2UI 1.0 相对 0.9 的五大改进**（官方博客）：

1. **双层护栏（`allowedParents` / `allowedChildren`）**：在 catalog schema 中声明允许的父子关系，LLM 知道规则，客户端校验失败返回 `UNALLOWED_PARENT` / `UNALLOWED_CHILD`，而不是崩溃。
2. **Express inference format**：紧凑的函数调用语法，减少生成 token（Solid Software 案例显示从 10s→5s；博客示例少约 46% 字符）。
3. **一个 Surface 混用多个 Catalog**：核心 UI 团队维护共享布局组件，业务团队独立发布专用 widget catalog。
4. **`callAgentFunction`**：已渲染控件可直接调 agent 后端的确定性函数（适合 slider/stepper/filter），不必再开新 LLM 轮次。
5. **Extensibility metadata**：在 surface / component / catalog / action 上携带扩展数据（如日志 token、安全上下文）。

**Agent 侧 SDK**（官方博客）：

- **Dart**：`a2ui_agent`（本包）；与 Genkit Dart 搭配时 `genkit_a2ui` 中间件**仍是 preview**，务必标明 preview，不要写成稳定默认路径。
- **Python**：`a2ui-agent-sdk`，另有 `a2ui-adk`（Google ADK）、`a2ui-a2a`（A2A 协议）。
- **TypeScript**：`@a2ui/agent`（Node.js）。

**与「官方 AI Agent 插件工作流」的区别**：

- 本工作流讲的是**在 Flutter 应用里渲染 Agent 生成的交互界面**（运行时能力）。
- `workflows/flutter-ai-agent-plugins.md` 讲的是**在 Cursor/Claude 等编辑器里安装官方 Dart/Flutter Agent 插件、MCP、Skills、Rules**（开发时工具）。
- 两者不冲突；可选地，当你用 Cursor 开发接入 A2UI 的应用时，编辑器里装官方插件能增强 AI 辅助。

---

## 🎯 目标

- ✅ 判断何时用 GenUI、何时用确定性 UI
- ✅ 选择 A2UI 包与协议版本（v1.0 推荐）
- ✅ 用 basic catalog 跑通最小可渲染 surface（手写消息演示）
- ✅ 接入自有 transport、发送 capabilities / data model metadata、处理 outbound 动作与错误
- ✅ 需要时用 `a2ui_agent` 在应用内提示模型，或连接 Dart/Python/TS agent 服务
- ✅ 自定义 catalog、多 catalog、护栏、`callAgentFunction` 的适用边界
- ✅ 安全审计：不可信 agent、校验失败、钓鱼式 UI、过重布局
- ✅ 验证清单与常见问题

---

## 🔧 适用场景与决策表

### 场景适用度

| 场景 | GenUI 适合度 | 说明 |
|------|-------------|------|
| 个性化推荐界面（依赖开放式上下文推理） | ⭐⭐⭐⭐⭐ | Agent 分析用户历史与当前请求，生成定制仪表板 |
| 客服/助手多轮对话中的交互控件 | ⭐⭐⭐⭐⭐ | 返航改签、查询预算、调整订单量等，界面随请求变 |
| 临床/医疗/企业数据探索工具 | ⭐⭐⭐⭐ | 只读数据展示，Agent 选取图表与关键指标（Solid Software GenUI Clinic 案例）|
| 表单预填、流程向导（固定步骤） | ⭐⭐ | 确定性表单更快、更可预测；除非每个用户流程都不同 |
| 通用设置页、商品列表、导航 Tab | ⭐ | 确定性 UI 是首选，GenUI 无必要 |

### 该用 GenUI 还是确定性页面？

```
你的功能需求是：
├─ 界面结构固定，每次展示相同？（如商品列表、设置页）
│  └─ 是 → 用确定性 UI（StatefulWidget、ListView、Form）
│
├─ 界面依赖开放式推理（如"给我推荐适合过敏孩子的菜单"）？
│  ├─ 是 → GenUI 候选
│  └─ 否 → 用确定性 UI
│
└─ 需要用户实时交互修改数据（非只读）？
   ├─ 是 → 评估安全：agent 能改什么？钓鱼风险？校验与权限？
   │  └─ 安全可控 → GenUI + callAgentFunction / data binding
   │  └─ 风险高或不可信 agent → 确定性 UI + 后端校验
   └─ 否（只读展示）→ GenUI 适合
```

**官方博客案例（Commis 餐饮 app）**：

- 问"菜单是否适合对贝类过敏的客人？" → Agent 确认菜单安全，提议调整，只显示无贝类的菜谱。应用无需预设"贝类过敏筛选器"，界面随请求推理而生成。
- 对比：通用商品列表、导航 Tab、登录表单 → 确定性 UI 更快且符合用户预期。

---

## 🚀 完整流程

下面用**个性化健康仪表板**贯穿：用户问"我这周运动量够吗？给点建议"，Agent 分析数据并返回卡片、图表、建议按钮。

### Step 0: 环境准备与版本确认

**人工操作**：

```bash
# 1. 确认 Flutter 版本
flutter --version
# 推荐 ≥ 3.50.1（2026-11-20）

# 2. 访问官方文档，核对包的最新版本
# https://pub.dev/packages/a2ui_flutter
# https://pub.dev/packages/a2ui_core
# https://pub.dev/packages/a2ui_agent（如应用内调模型）

# 3. 检查项目结构
ls pubspec.yaml lib/ android/ ios/
```

**检查清单**：

- [ ] Flutter ≥ 3.50.1
- [ ] 访问 pub.dev 确认包版本（2026-12-01 看到的是 a2ui_flutter 0.5.0 / a2ui_core 0.9.0 / a2ui_agent 0.5.0）
- [ ] 项目是 Material App（basic catalog 是 Material widget）

---

### Step 1: 判断场景与决策（人工 + AI 审计）

**人工操作**：

明确需求：
- 该界面是否每个用户、每次请求都可能不同？
- 是否需要 agent 推理上下文后再决定显示什么？
- 若是固定表单/列表，改用确定性 UI。

**AI 辅助**：

用本仓库提示词审计产品需求：

```markdown
请用 prompts/genui/audit-genui-fit.md 审计我的产品需求。

功能描述：[描述你的功能，如"用户问健康问题，返回个性化仪表板"]

需判断：
- 哪些流程适合 A2UI GenUI
- 哪些必须保持确定性 UI
- 风险评估（不可信 agent、校验、性能）
```

AI 会给出决策表与风险清单。**你必须人工确认**，AI 无法替你做业务决策。

---

### Step 2: 安装 A2UI 包（人工操作）

**基础安装（所有应用必需）**：

```bash
flutter pub add a2ui_flutter a2ui_core
```

- `a2ui_core`：处理 A2UI 消息、持有 surface 状态。
- `a2ui_flutter`：渲染 surface 为 Flutter widget；包含 basic catalog。

**可选：应用内调模型**（无独立 agent 服务时）：

```bash
flutter pub add a2ui_agent
```

- `a2ui_agent`：在应用或 Dart 服务端提示模型写 A2UI，并解析回复。

**更新 pubspec.yaml 后**：

```bash
flutter pub get
```

**检查清单**：

- [ ] `pubspec.yaml` 中有 `a2ui_flutter` 与 `a2ui_core`
- [ ] `flutter pub get` 无错误
- [ ] 若应用内调模型，`a2ui_agent` 已安装

---

### Step 3: 用 basic catalog 跑通最小可渲染 surface（手写消息演示）

**目标**：验证渲染流程，不接真实 agent。用两条手写 JSON 消息创建 surface 并显示"Hello, A2UI!"与一个按钮。

**AI 辅助**：

用本仓库提示词生成最小示例：

```markdown
请用 prompts/genui/integrate-a2ui-flutter.md 生成最小 A2UI Flutter 示例。

要求：
- 用 a2ui_flutter 0.5.0 / a2ui_core 0.9.0 的真实 API
- 手写两条 v1.0 消息：createSurface + updateComponents
- 渲染在 Scaffold body 中
- 不接真实 agent（先演示）
```

**AI 会生成类似以下代码**（以 pub.dev README 为准）：

```dart
import 'package:a2ui_core/a2ui_core.dart';
import 'package:a2ui_flutter/a2ui_flutter.dart';
import 'package:a2ui_flutter/basic_catalog.dart';
import 'package:flutter/material.dart';

void main() => runApp(const MaterialApp(home: HelloA2ui()));

class HelloA2ui extends StatefulWidget {
  const HelloA2ui({super.key});

  @override
  State<HelloA2ui> createState() => _HelloA2uiState();
}

class _HelloA2uiState extends State<HelloA2ui> {
  final processor = MessageProcessor<ComponentImplementation>(
    catalogs: [basicCatalog()],
  );
  SurfaceModel<ComponentImplementation>? surface;

  @override
  void initState() {
    super.initState();
    processor.model.onSurfaceCreated.subscribe(
      (created) => setState(() => surface = created),
    );
    processor.model.onAction.subscribe(
      (action) => debugPrint('Action: ${action.name}'),
    );

    // 在真实应用中，这些消息来自 agent。这里手写演示。
    processor.processMessages([
      {
        'version': '1.0',
        'createSurface': {
          'surfaceId': 'hello',
          'catalogId': BasicCatalog.v1_0Id,
        },
      },
      {
        'version': '1.0',
        'updateComponents': {
          'surfaceId': 'hello',
          'components': [
            {
              'id': 'root',
              'component': 'Column',
              'children': ['greeting', 'button'],
            },
            {'id': 'greeting', 'component': 'Text', 'text': 'Hello, A2UI!'},
            {
              'id': 'button',
              'component': 'Button',
              'child': 'label',
              'action': {
                'event': {'name': 'greet'},
              },
            },
            {'id': 'label', 'component': 'Text', 'text': 'Say hi'},
          ],
        },
      },
    ]);
  }

  @override
  void dispose() {
    processor.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    final SurfaceModel<ComponentImplementation>? surface = this.surface;
    return Scaffold(
      appBar: AppBar(title: const Text('A2UI Demo')),
      body: surface == null
          ? const Center(child: CircularProgressIndicator())
          : A2uiSurface(surface: surface),
    );
  }
}
```

**关键点**（来自 pub.dev）：

- `MessageProcessor` 处理消息，持有 catalogs。
- `basicCatalog()` 来自 `package:a2ui_flutter/basic_catalog.dart`。
- `processor.model.onSurfaceCreated` 监听 surface 创建，`surface` 传给 `A2uiSurface` 渲染。
- `updateComponents` 给扁平组件列表，`id: root` 是树顶，子节点用 id 引用。
- `processor.model.onAction` 监听动作（按钮点击等）。
- 必须 `processor.dispose()`。
- Basic catalog 是 Material widget，需放在 `MaterialApp` 下、`Material`（如 `Scaffold` body）内。
- 每个 surface widget 用 `ObjectKey(surface)`；surface 删除时移除。

**运行验证**：

```bash
flutter run
```

**检查清单**：

- [ ] 应用启动无报错
- [ ] 显示"Hello, A2UI!"与"Say hi"按钮
- [ ] 点击按钮，控制台输出 `Action: greet`
- [ ] 无 UI 崩溃或异常

---

### Step 4: 接入自有 transport、capabilities metadata、outbound 动作与错误（人工 + AI）

**目标**：连接真实 agent（通过 WebSocket / HTTP / 自定义 transport），发送 renderer capabilities，处理 agent 回传的消息、动作、错误。

**AI 辅助**：

```markdown
请根据我的 transport 实现（WebSocket / HTTP），用 prompts/genui/integrate-a2ui-flutter.md 生成完整接入代码。

要求：
- 发送 processor.getRendererCapabilities() 作为 a2uiRendererCapabilities（v1.0）
- 发送 processor.getRendererDataModel() 作为 a2uiRendererDataModel（若非 null）
- 用 outboundListener + unifiedOutbound: true 接收所有 renderer-to-agent 消息
- 监听 onSurfaceCreated / onSurfaceDeleted / onAction / onError
- 用 ValueNotifier 管理多个 surface（动态创建/删除）
- 每个 surface 用 ObjectKey(surface)
```

**AI 生成代码示例**（以 pub.dev 为准）：

```dart
late final MessageProcessor<ComponentImplementation> processor;
final surfaces = ValueNotifier<List<SurfaceModel<ComponentImplementation>>>(
  const [],
);

void sendToAgent(RendererToAgentMessage message) => send(
  RendererToAgentMessagePayload.of(message).toJson(),
  metadata: {'a2uiRendererDataModel': processor.getRendererDataModel()},
);

processor = MessageProcessor<ComponentImplementation>(
  catalogs: [basicCatalog()],
  outboundListener: sendToAgent,
  unifiedOutbound: true,
);

processor.model.onSurfaceCreated.subscribe((surface) {
  surfaces.value = [...surfaces.value, surface];
});
processor.model.onSurfaceDeleted.subscribe((id) {
  surfaces.value = [
    for (final surface in surfaces.value)
      if (surface.id != id) surface,
  ];
});

void onAgentMessages(Object? json) {
  try {
    processor.processMessages(json);
  } on A2uiError catch (error) {
    log('${error.code}: ${error.message}');
  }
}

// 在 build:
ValueListenableBuilder(
  valueListenable: surfaces,
  builder: (context, surfaces, _) => Column(
    children: [
      for (final surface in surfaces)
        A2uiSurface(key: ObjectKey(surface), surface: surface),
    ],
  ),
);

// On shutdown:
processor.dispose();
```

**关键步骤**：

1. **发送 capabilities**：在首次连接 agent 时，或每次 agent 询问时，发送：
   ```dart
   final caps = processor.getRendererCapabilities(
     CapabilitiesOptions(versions: [A2uiProtocolVersion.v1_0]),
   ).toJson();
   // 在 transport metadata 中作为 a2uiRendererCapabilities 发送
   ```

2. **发送 data model**（v1.0）：每条消息的 metadata 中包含：
   ```dart
   final dataModel = processor.getRendererDataModel();
   if (dataModel != null) {
     metadata['a2uiRendererDataModel'] = dataModel;
   }
   ```

3. **接收 agent 消息**：调用 `processor.processMessages(json)`，捕获 `A2uiError`。

4. **处理 outbound**：`unifiedOutbound: true` 时，`outboundListener` 接收：
   - `ActionMessage`：用户点击、输入等。
   - `ErrorMessage`：processMessages 校验失败。
   - `RendererFunctionResponseMessage`：回答 `callRendererFunction`。
   - `CallAgentFunctionMessage`（v1.0）：调 agent 后端函数。

5. **监听运行时错误**：`processor.model.onError`（或 `surface.onError`）报告运行时表达式与动作错误。若你转发了 `onError`，可忽略 `outboundListener` 中的 `ErrorMessage`（因 `processMessages` 错误同时发往两者）。

6. **macOS 网络**：网络图片与媒体需要 `com.apple.security.network.client` entitlement。

**检查清单**：

- [ ] Transport 能发送与接收消息（WebSocket / HTTP 连接正常）
- [ ] 首次连接发送了 `a2uiRendererCapabilities`
- [ ] Agent 返回的 `createSurface` / `updateComponents` 能渲染
- [ ] 按钮点击等动作能回传 agent
- [ ] 错误被捕获并记录（无崩溃）

---

### Step 5: 用 a2ui_agent 在应用内提示模型（可选，应用自己调模型时）

**场景**：应用无独立 agent 服务器，直接调 Gemini / OpenAI 等模型。

**AI 辅助**：

```markdown
请用 a2ui_agent 0.5.0 生成提示模型的代码。

要求：
- 用 A2uiGenerator 教模型 catalog
- 用 ResponseStream 解析流式回复
- 把解析出的消息传给 processor（Step 4 的 processor）
- 参考 pub.dev/packages/a2ui_agent 的 example
```

**AI 生成代码示例**（以 pub.dev 为准）：

```dart
final generator = A2uiGenerator(catalogs: [CatalogConfig(catalog)]);
final A2uiRequestProcessor reqProcessor = generator.createProcessor(
  rendererCapabilities,
);
final String llmOutput = await callLlm(reqProcessor.promptSnippet, userMessage);
final List<ResponsePart> parts = reqProcessor.parseResponse(llmOutput);

// 或流式解析：
final ResponseStream stream = reqProcessor.openStream();
await for (final String chunk in llmStream) {
  stream.feed(chunk).forEach(deliver);
}
stream.close().forEach(deliver);
```

**关键点**：

- `A2uiGenerator.createProcessor` 生成系统提示（教模型 catalog）。
- `ResponseStream` 把流式回复解析成 A2UI 消息。
- 解析出的消息传给 Step 4 的 `MessageProcessor` 渲染。
- 若应用既是 agent 也是 renderer，可在 `openStream` 时传 `state: RendererState.of(renderer)`，一次性检查与渲染。

**检查清单**：

- [ ] 模型回复被解析成 A2UI 消息
- [ ] 渲染器正确显示 surface
- [ ] 错误解析时不崩溃（捕获 `A2uiError`）

---

### Step 6: 自定义 catalog、多 catalog、护栏（高级，可选）

**场景**：basic catalog 组件不够，需自定义业务组件（如"星级评分"、"产品卡片"）。

**AI 辅助**：

```markdown
请为我生成一个自定义 A2UI 组件"StarRating"。

要求：
- 组件名：Rating
- props: label (string), value (number), onChanged (action)
- 用 ComponentImplementation 定义
- schema 用 CommonSchemasV1
- builder 中用 props.string / props.number / props.writable / props.action
- 创建 CatalogImplementation，id 为我的域名，protocolVersion 为 v1_0
- 与 basicCatalog() 一起注册到 MessageProcessor
```

**AI 生成代码示例**（以 pub.dev 为准）：

```dart
final rating = ComponentImplementation(
  name: 'Rating',
  schema: Schema.object(
    properties: {
      'label': CommonSchemasV1.dynamicString,
      'value': CommonSchemasV1.dynamicNumber,
      'onChanged': Schema.fromMap({r'$ref': r'common_types.json#/$defs/Action'}),
    },
    required: ['value'],
  ),
  builder: (context, node, props, buildChild) {
    final WritableBinding<Object?>? value = props.writable('value');
    return StarRating(
      label: props.string('label') ?? '',
      value: props.number('value') ?? 0,
      onChanged: value == null
          ? null
          : (stars) {
              try {
                value.set(stars);
                unawaited(props.action('onChanged')?.call());
              } on A2uiDataError catch (error) {
                log('${error.code}: ${error.message}');
              }
            },
    );
  },
);

final demoCatalog = CatalogImplementation(
  id: 'https://example.com/demo/catalog.json',
  protocolVersion: A2uiProtocolVersion.v1_0,
  components: [rating],
);

final processor = MessageProcessor<ComponentImplementation>(
  catalogs: [basicCatalog(), demoCatalog],
);
```

**多 catalog 注意事项**：

- v1.0 一个 surface 可混用多个 catalog。
- Agent 在每个组件的 `catalogId` 字段指定所属 catalog（或省略，当名字唯一时）。
- Builder 规则（pub.dev）：
  - 读值：`props.string` / `number` / `boolean` / `value`
  - 写值：`props.writable(key)?.set(...)`（可能为 null）
  - 执行动作：`props.action(key)?.call()`（只在手势回调里同步调用）
  - 校验：`props.isValid` / `validationErrors`
  - 渲染子节点：`buildChild`（包 `KeyedSubtree(key: NodeKey(child.instanceId))`）
  - 无界约束：用 `LimitedBox` 给需要边界的 widget（如 `TextField`）

**护栏（`allowedParents` / `allowedChildren`）**（v1.0 新特性）：

在 schema 中声明允许的父子关系，LLM 知道规则，客户端校验不通过返回错误而非崩溃：

```dart
{
  "MyButton": {
    "type": "object",
    "allowedParents": ["Row", "Column"],
    "allowedChildren": ["Text", "Icon"],
    "properties": { ... }
  }
}
```

**检查清单**：

- [ ] 自定义组件能渲染
- [ ] Agent 能在消息中使用自定义组件
- [ ] 多 catalog 无冲突
- [ ] 护栏生效（非法嵌套被拒绝）

---

### Step 7: callAgentFunction 与交互优化（v1.0 新特性，可选）

**场景**：已渲染的 slider / stepper 调整值时，不想等 LLM 新轮次，而是调 agent 后端确定性函数（如"重算订单价格"）。

**关键点**：

- Agent 在 catalog 中声明可调用的函数（`allowedCallers` 包含 `renderer` 或 `both`）。
- Renderer 发送 `callAgentFunction` 消息，agent 执行函数并返回 `agentFunctionResponse`。
- 适合：stepper/slider/filter 等需实时反馈的控件。
- 不适合：开放式问题，仍需 LLM 新轮次。

**AI 辅助**：

```markdown
请为我的 agent 添加 callAgentFunction 能力。

agent 函数：
- 名称：calculateOrderTotal
- 参数：items (array), discount (number)
- 返回：total (number)

要求：
- 在 catalog 中声明函数（allowedCallers: both）
- 在 agent 侧用 RendererToAgentMessageProcessor 处理 callAgentFunction
- 在 renderer 侧渲染时不阻塞（异步等待回复）
```

AI 会生成 agent 侧的 `RendererToAgentMessageProcessor` 代码与 renderer 侧的调用流程。详见 pub.dev/packages/a2ui_agent 的 Messages from the renderer 章节。

**检查清单**：

- [ ] Agent 声明了可调用函数
- [ ] Renderer 能发送 `callAgentFunction`
- [ ] Agent 返回结果，surface 更新
- [ ] 错误被正确处理（`INVALID_FUNCTION_CALL` / `EXECUTION_ERROR`）

---

### Step 8: 安全审计与校验失败处理（人工 + AI）

**关键原则**（pub.dev Security 章节）：

> **把不在你直接控制下的 agent 当不可信输入**。A2UI 消息与 UI 定义是不可信输入：恶意 agent 可能伪造合法界面（钓鱼式 UI），或发送过重布局导致性能下降。

**安全措施**：

1. **只渲染你注册的组件**：Catalog 是白名单，agent 无法注入任意 widget。
2. **校验失败不崩溃**：双层护栏（Step 6）捕获非法嵌套，返回 `UNALLOWED_PARENT` / `UNALLOWED_CHILD`。
3. **`openUrl` 需回调**（v1.0）：`basicCatalog(openUrl: launchUrl)` 传入回调（如 `url_launcher` 的 `launchUrl`），且只在 action（用户点击）时运行。v0.9 的绑定调用可在任何时候打开 URL，故只传给你信任的 agent。
4. **数据写入权限**：用 `props.writable` 判断数据路径能否写，捕获 `A2uiDataError`。
5. **限流与性能**：监控 surface 创建频率、组件树深度、渲染耗时；过重布局时拒绝或降级。
6. **审计 agent 源**：内部 agent vs 第三方 agent，不同信任等级。

**AI 辅助**：

```markdown
请用 prompts/genui/audit-genui-fit.md 审计我的 A2UI 接入。

agent 来源：[内部自建 / 第三方服务 / 用户可插件化]

需评估：
- 钓鱼式 UI 风险（如伪造支付按钮）
- 过重布局风险（无限滚动、巨大图片）
- 数据写入权限（哪些路径可写、校验规则）
- openUrl 回调策略（是否只传给可信 agent）
```

AI 会给出风险清单与缓解措施。**你必须人工审查并决策**。

**检查清单**：

- [ ] 只注册了必要的 catalog 组件
- [ ] `openUrl` 只在用户 action 时触发（v1.0）
- [ ] 校验失败被捕获（无崩溃）
- [ ] 监控了 surface 创建与渲染性能
- [ ] 团队了解不可信 agent 的风险
- [ ] 有回滚或降级方案（如 agent 不可用时回退确定性 UI）

---

### Step 9: 渲染 Markdown 与其他扩展（可选）

**场景**：Agent 返回的 `Text` 组件包含 Markdown（如 `## Summary`、`**bold**`）。

**AI 辅助**：

```markdown
请为我的 A2UI surface 添加 Markdown 渲染。

要求：
- 用 A2uiMarkdown 包裹 A2uiSurface
- 用 flutter_markdown_plus 的 MarkdownBody 渲染
- 参考 pub.dev/packages/a2ui_flutter 的 Rendering Markdown 章节
```

**AI 生成代码示例**：

```dart
A2uiMarkdown(
  builder: (context, markdown, style) => MarkdownBody(data: markdown),
  child: A2uiSurface(surface: surface),
);
```

**关键点**：

- 没有 `A2uiMarkdown` 时，Text 显示原始字符串（移除常见 Markdown 符号）。
- 一个 heading 行的 body Text（如 `## Summary`）自动采用对应标题级别样式。

**检查清单**：

- [ ] Markdown 正确渲染（标题、加粗、链接）
- [ ] 无 Markdown 语法错误导致崩溃

---

### Step 10: 测试与验证

**人工操作**：

1. **手写消息测试**：用 Step 3 的手写消息验证基础渲染。
2. **真实 agent 测试**：连接 agent，发送用户请求，检查返回的 surface。
3. **错误注入测试**：
   - 非法组件名 → 应返回错误而不崩溃
   - 非法嵌套（违反 `allowedParents`）→ 返回 `UNALLOWED_PARENT`
   - 无效数据绑定 → 捕获 `A2uiDataError`
4. **性能测试**：
   - 大组件树（100+ 组件）渲染时间
   - 多个 surface 同时渲染（如聊天历史）
   - 流式渲染延迟（从 agent 发送到 UI 显示）
5. **安全测试**：
   - 钓鱼式 UI（伪造按钮）
   - 过重布局（无限滚动、巨大图片）
   - `openUrl` 只在 action 时触发

**AI 辅助**：

```markdown
请为我的 A2UI 渲染器生成测试用例。

要求：
- Widget 测试：验证 surface 渲染正确
- 错误处理测试：非法消息、非法嵌套
- 性能测试：大组件树渲染时间
- 参考 pub.dev/packages/a2ui_flutter 的 Tests 章节
```

**检查清单**：

- [ ] 手写消息能正确渲染
- [ ] 真实 agent 返回的 surface 显示符合预期
- [ ] 错误被捕获（无崩溃）
- [ ] 性能在可接受范围（如 100 组件树 < 100ms）
- [ ] 安全测试通过（钓鱼 UI 被识别、过重布局被限流）

---

## ✅ 验证清单

整个工作流完成后，检查：

**基础功能**：

- [ ] 能渲染 basic catalog 的所有组件（Text / Button / TextField / Card / Row / Column / List / Image / Icon / Video / AudioPlayer / CheckBox / ChoicePicker / Slider / DateTimeInput / Tabs / Modal / Divider）
- [ ] Surface 创建、更新、删除正常
- [ ] 用户交互（点击、输入、滑动）能触发 action 回传 agent
- [ ] 数据绑定（`@path`）能读写 data model

**协议对齐**：

- [ ] 使用 A2UI 协议 v1.0（消息 `version: '1.0'`）
- [ ] 发送了 `a2uiRendererCapabilities`（v1.0）
- [ ] 发送了 `a2uiRendererDataModel`（v1.0，若非 null）

**安全与错误处理**：

- [ ] 校验失败不崩溃（返回错误消息）
- [ ] `openUrl` 只在 action 时触发（v1.0）
- [ ] 监控了 surface 创建与渲染性能
- [ ] 团队了解不可信 agent 的风险

**可选功能**（若你用了）：

- [ ] 自定义 catalog 能正常渲染
- [ ] 多 catalog 无冲突
- [ ] `callAgentFunction` 能调用 agent 后端函数
- [ ] Markdown 渲染正确

---

## 🔧 常见问题（FAQ）

### 1. 该用 A2UI GenUI 还是确定性 UI？

- **用 GenUI**：界面依赖开放式上下文推理，每次请求可能不同（如个性化推荐、多轮对话控件、数据探索工具）。
- **用确定性 UI**：界面结构固定，快速且可预测（如商品列表、设置页、登录表单）。

见本文「适用场景与决策表」。

### 2. a2ui_flutter 与 genui 的关系？

- `genui` 是 A2UI 的前身包名，已弃用。
- 从 A2UI 1.0 起，包名统一为 `a2ui_flutter` / `a2ui_core` / `a2ui_agent`。
- 迁移步骤：只有官方文档写了迁移指南才执行，否则以官网说明为准（不要臆造兼容层）。

### 3. basic catalog 组件不够怎么办?

见 Step 6，用 `ComponentImplementation` 定义自定义组件，注册到自己的 `CatalogImplementation`，与 `basicCatalog()` 一起传给 `MessageProcessor`。

### 4. 能否在 v0.9 与 v1.0 之间切换？

可以。一个 `MessageProcessor` 可注册 v0.9 与 v1.0 的 catalog，根据消息的 `version` 路由。详见 pub.dev/packages/a2ui_flutter 的 Protocol v0.9 章节。

### 5. 如何测量 surface 的固有尺寸（IntrinsicWidth / AlertDialog）？

**目前不支持**（pub.dev 已知限制）。给 surface 固定宽度，或改用 `Dialog` 而非 `AlertDialog`。

### 6. Video / AudioPlayer 依赖 video_player，能否去掉？

**目前不支持**（pub.dev 已知限制）。若应用不需要视频/音频，可选择不用这些组件，但 `video_player` 仍会被依赖。

### 7. macOS 上网络图片不显示怎么办？

需在 `macos/Runner/*.entitlements` 中添加 `com.apple.security.network.client` entitlement。

### 8. 如何保护应用免受恶意 agent 钓鱼式 UI？

见 Step 8：只注册必要组件、限制 `openUrl` 回调、监控性能、审计 agent 源、把不可信 agent 当不可信输入。

### 9. Express format 是什么？如何启用？

**Express** 是 A2UI 1.0 新增的紧凑推理格式（函数调用语法），比 JSON 少约 46% 字符，生成更快。

- **Agent 侧**：`a2ui_agent` 的 `ExpressFormatFactory` 或 `DirectJsonFormatFactory` 传给 `A2uiGenerator`。
- **Renderer 侧**：`MessageProcessor` 自动识别 Express 或 JSON。

见 pub.dev/packages/a2ui_agent。

### 10. genkit_a2ui 中间件能用吗？

**仍是 preview**（官方博客明确标注），不要写成稳定默认路径。用 `genkit_a2ui` 时必须标明「目前是 preview」。

---

## 📚 最佳实践

### 1. 先确定性 UI，再 GenUI

不要为了用 GenUI 而用。先评估确定性 UI 能否满足，再考虑 GenUI。

### 2. 渐进式接入

- **阶段 1**：手写消息验证渲染（Step 3）。
- **阶段 2**：接入 agent，只渲染只读数据（无交互）。
- **阶段 3**：增加用户交互（按钮、输入框）。
- **阶段 4**：自定义 catalog、`callAgentFunction`、多 catalog。

### 3. 监控与降级

- 监控 surface 创建频率、渲染耗时、错误率。
- Agent 不可用时回退确定性 UI（如显示缓存数据或静态表单）。

### 4. 只读数据优先

初期只渲染只读数据（卡片、图表、文本），等团队熟悉后再开放数据写入（`props.writable`）。

### 5. 团队培训

确保团队了解：
- GenUI 适用场景与限制
- 不可信 agent 风险
- 安全措施（白名单组件、校验、限流）
- 官方文档最新变化（持续关注 pub.dev 与 a2ui.org）

---

## 🔗 相关资源

**官方文档**（以当时页面为准，本文核对日期 2026-12-01）：

- 官方博客：[flutter.dev/blog/a2ui-launch](https://flutter.dev/blog/a2ui-launch)（2026-11-17）
- A2UI 协议：[a2ui.org](https://a2ui.org) 与 [a2ui.org/specification/v1.0-a2ui/](https://a2ui.org/specification/v1.0-a2ui/)
- pub.dev 包（确认最新版本）：
  - [pub.dev/packages/a2ui_flutter](https://pub.dev/packages/a2ui_flutter)（本文核对为 0.5.0）
  - [pub.dev/packages/a2ui_core](https://pub.dev/packages/a2ui_core)（本文核对为 0.9.0）
  - [pub.dev/packages/a2ui_agent](https://pub.dev/packages/a2ui_agent)（本文核对为 0.5.0）
- API 文档：[pub.dev/documentation/a2ui_flutter/latest/](https://pub.dev/documentation/a2ui_flutter/latest/)
- 示例与演示（若可访问）：[g.dev/ai/flutter-demos](https://g.dev/ai/flutter-demos)

**Agent SDK（其他语言）**：

- Python：[pypi.org](https://pypi.org) 搜索 `a2ui-agent-sdk` / `a2ui-adk` / `a2ui-a2a`
- TypeScript：[npmjs.com](https://www.npmjs.com) 搜索 `@a2ui/agent`

**本仓库提示词**：

- 审计 GenUI 适用性：[prompts/genui/audit-genui-fit.md](../prompts/genui/audit-genui-fit.md)
- 接入 A2UI Flutter：[prompts/genui/integrate-a2ui-flutter.md](../prompts/genui/integrate-a2ui-flutter.md)

**相关工作流**：

- 官方 AI Agent 插件（开发时工具，与本工作流互补）：[workflows/flutter-ai-agent-plugins.md](flutter-ai-agent-plugins.md)
- 多环境配置（若需配合 Flavor）：[workflows/flavor-multi-env.md](flavor-multi-env.md)

---

**持续关注官方更新 🚀**

A2UI 1.0 是首个稳定版本，后续可能有补丁版本或新特性。建议定期访问 pub.dev 与 a2ui.org 核对最新文档，以官网为准。

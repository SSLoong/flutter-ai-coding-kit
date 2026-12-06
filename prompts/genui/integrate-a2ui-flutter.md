# 提示词：接入 A2UI Flutter

**用途**：按官方 API 接入 MessageProcessor + basicCatalog + A2uiSurface，或扩展自定义 catalog

---

## 📋 适用场景

- 首次接入 A2UI 到 Flutter 应用
- 添加自定义 A2UI 组件
- 扩展 basic catalog 或创建业务 catalog
- 接入 transport、capabilities、outbound 处理

---

## 📥 输入要求

在 Cursor 中准备：

1. **pubspec.yaml**（确认已安装 `a2ui_flutter` / `a2ui_core`，可选 `a2ui_agent`）
2. **现有应用入口**（如 `main.dart`、MaterialApp）
3. **（可选）transport 实现**（WebSocket / HTTP，若接真实 agent）
4. **（可选）自定义组件需求**（若需扩展 basic catalog）

---

## 💬 提示词模板

### 场景 1：生成最小 A2UI 示例（手写消息演示）

```markdown
我需要生成一个最小的 A2UI Flutter 示例，用手写 JSON 消息演示渲染流程。

**要求**：

1. **包版本**（请先访问 pub.dev 确认最新版本）：
   - a2ui_flutter: [版本号，如 0.5.0]
   - a2ui_core: [版本号，如 0.9.0]
   - 不要编造 API，以 pub.dev 实际 API 为准

2. **协议版本**：
   - 使用 A2UI 协议 v1.0（消息 `version: '1.0'`）
   - catalogId 使用 `BasicCatalog.v1_0Id`

3. **手写消息**：
   - 第一条：`createSurface`（surfaceId: 'hello', catalogId: BasicCatalog.v1_0Id）
   - 第二条：`updateComponents`（包含 Column、Text、Button 组件）
   - 组件树：root (Column) → [greeting (Text), button (Button)]
   - Button 包含 action: { event: { name: 'greet' } }

4. **代码结构**：
   - 创建 `MessageProcessor<ComponentImplementation>`，catalogs: [basicCatalog()]
   - 监听 `processor.model.onSurfaceCreated`，存储 surface
   - 监听 `processor.model.onAction`，打印 action name
   - 在 `Scaffold` body 中渲染 `A2uiSurface(surface: surface)`
   - 必须 `processor.dispose()`

5. **完整性**：
   - 包含所有必要的 import（来自 `package:a2ui_core` / `package:a2ui_flutter` / `package:a2ui_flutter/basic_catalog.dart`）
   - 可直接运行 `flutter run`
   - 注释说明"在真实应用中，这些消息来自 agent"

请生成完整代码，不要省略任何部分。如果不确定 API 签名，请说明"以 pub.dev 官方文档为准"，并给出链接。
```

---

### 场景 2：接入真实 agent（transport + capabilities + outbound）

```markdown
我需要接入真实 agent 到 A2UI Flutter 应用。

**Transport 实现**：[WebSocket / HTTP / 其他，简要描述]

**要求**：

1. **包版本**（请先访问 pub.dev 确认最新版本）：
   - a2ui_flutter: [版本号]
   - a2ui_core: [版本号]

2. **MessageProcessor 配置**：
   - catalogs: [basicCatalog()]
   - outboundListener: 发送消息到 agent 的函数
   - unifiedOutbound: true（所有 renderer-to-agent 消息走 outboundListener）

3. **发送 capabilities**：
   - 在首次连接 agent 时，发送 `processor.getRendererCapabilities(CapabilitiesOptions(versions: [A2uiProtocolVersion.v1_0])).toJson()`
   - 在 transport metadata 中作为 `a2uiRendererCapabilities` 发送

4. **发送 data model**（v1.0）：
   - 每条消息的 metadata 中包含 `processor.getRendererDataModel()`（若非 null）
   - 作为 `a2uiRendererDataModel` 发送

5. **监听 surface 生命周期**：
   - `processor.model.onSurfaceCreated`：surface 添加到列表
   - `processor.model.onSurfaceDeleted`：surface 从列表移除
   - 用 `ValueNotifier<List<SurfaceModel<ComponentImplementation>>>` 管理多个 surface

6. **渲染多个 surface**：
   - 用 `ValueListenableBuilder` 监听 surfaces
   - 每个 surface 用 `A2uiSurface(key: ObjectKey(surface), surface: surface)`

7. **接收 agent 消息**：
   - 调用 `processor.processMessages(json)`
   - 捕获 `A2uiError`，记录错误

8. **处理 outbound**：
   - `outboundListener` 接收 ActionMessage / ErrorMessage / RendererFunctionResponseMessage / CallAgentFunctionMessage
   - 发送到 agent（WebSocket / HTTP）

9. **错误处理**：
   - 监听 `processor.model.onError`（运行时错误）
   - 若转发 `onError` 到 agent，可忽略 `outboundListener` 中的 `ErrorMessage`（因 `processMessages` 错误同时发往两者）

10. **完整性**：
    - 包含所有必要的 import
    - 可直接运行 `flutter run`
    - 注释关键步骤

请生成完整代码，不要省略任何部分。如果不确定 API 签名，请说明"以 pub.dev 官方文档为准"，并给出链接。
```

---

### 场景 3：自定义 catalog 组件

```markdown
我需要为 A2UI 添加一个自定义组件。

**组件需求**：
- 组件名：[如 Rating]
- 功能：[如"星级评分，显示 label 与 1-5 星选择器"]
- Props：
  - [如 label (string), value (number), onChanged (action)]

**要求**：

1. **包版本**（请先访问 pub.dev 确认最新版本）：
   - a2ui_flutter: [版本号]
   - a2ui_core: [版本号]

2. **ComponentImplementation 定义**：
   - name: [组件名]
   - schema: 用 `Schema.object` 定义 props
     - 动态值用 `CommonSchemasV1.dynamicString` / `dynamicNumber` / `dynamicBoolean`
     - Action 用 `Schema.fromMap({r'$ref': r'common_types.json#/$defs/Action'})`
     - 子节点引用用 `ComponentId` / `ChildList`（顶层属性）
   - builder: (context, node, props, buildChild)
     - 读值：`props.string('key')` / `number` / `boolean` / `value`
     - 写值：`props.writable('key')?.set(value)`（可能为 null）
     - 执行动作：`props.action('key')?.call()`（只在手势回调里同步调用）
     - 校验：`props.isValid` / `validationErrors`
     - 渲染子节点：`buildChild(child)`（包 `KeyedSubtree(key: NodeKey(child.instanceId), ...)`）
     - 无界约束：用 `LimitedBox` 给需要边界的 widget（如 TextField）
   - 捕获 `A2uiDataError`（写入失败）

3. **CatalogImplementation 定义**：
   - id: [你的域名，如 'https://example.com/demo/catalog.json']
   - protocolVersion: `A2uiProtocolVersion.v1_0`
   - components: [自定义组件]

4. **注册到 MessageProcessor**：
   - catalogs: [basicCatalog(), demoCatalog]

5. **（可选）护栏**：
   - 在 schema 中声明 `allowedParents` / `allowedChildren`（v1.0 新特性）
   - 示例：
     ```dart
     "allowedParents": ["Row", "Column"],
     "allowedChildren": ["Text", "Icon"]
     ```

6. **完整性**：
   - 包含所有必要的 import
   - 可直接运行 `flutter run`
   - 给出示例消息（JSON），演示如何在 agent 侧使用自定义组件

请生成完整代码，不要省略任何部分。如果不确定 API 签名，请说明"以 pub.dev 官方文档为准"，并给出链接。
```

---

### 场景 4：用 a2ui_agent 在应用内提示模型

```markdown
我需要在 Flutter 应用内提示模型生成 A2UI。

**模型**：[如 Gemini / OpenAI]

**要求**：

1. **包版本**（请先访问 pub.dev 确认最新版本）：
   - a2ui_agent: [版本号，如 0.5.0]

2. **A2uiGenerator 配置**：
   - catalogs: [CatalogConfig(catalog)]
   - createProcessor 生成系统提示（教模型 catalog）

3. **流式解析**：
   - 用 `ResponseStream stream = processor.openStream()`
   - 循环调用 `stream.feed(chunk)`，解析增量消息
   - 调用 `stream.close()` 完成解析

4. **传给 MessageProcessor**：
   - 把解析出的消息传给 Step 2 的 `MessageProcessor` 渲染
   - 或在 `openStream` 时传 `state: RendererState.of(renderer)`，一次性检查与渲染

5. **错误处理**：
   - 捕获 `A2uiError`，记录错误
   - `feed` / `close` 抛异常时，`partialResults` 包含已应用的部分

6. **完整性**：
   - 包含所有必要的 import
   - 可直接运行 `flutter run`
   - 注释关键步骤

请生成完整代码，不要省略任何部分。如果不确定 API 签名，请说明"以 pub.dev 官方文档为准"，并给出链接。
```

---

## ✅ 验证步骤

AI 生成代码后：

1. **检查 import**：
   - `package:a2ui_core/a2ui_core.dart`
   - `package:a2ui_flutter/a2ui_flutter.dart`
   - `package:a2ui_flutter/basic_catalog.dart`
   - （可选）`package:a2ui_agent/a2ui_agent.dart`

2. **运行代码**：
   ```bash
   flutter run
   ```

3. **验证功能**：
   - 场景 1：显示"Hello, A2UI!"与按钮，点击打印 action
   - 场景 2：agent 返回的 surface 能正确渲染
   - 场景 3：自定义组件能正常显示与交互
   - 场景 4：模型回复被解析成 A2UI 消息，渲染器正确显示

4. **检查错误处理**：
   - 非法消息 → 捕获 `A2uiError`，不崩溃
   - 非法嵌套 → 返回 `UNALLOWED_PARENT` / `UNALLOWED_CHILD`

---

## 🛠️ 常见调整

1. **API 签名不确定**：
   - AI 应给出"以 pub.dev 官方文档为准"，并附上链接
   - 人工访问 pub.dev 确认 API

2. **版本不匹配**：
   - 访问 pub.dev 确认最新版本
   - 更新 pubspec.yaml

3. **缺少 import**：
   - 添加缺失的 import
   - 确认 package 名称正确

4. **手写消息格式错误**：
   - 参考 pub.dev README 的示例
   - 确认 `version: '1.0'`、`catalogId: BasicCatalog.v1_0Id`

---

## 🔗 相关

- 工作流：[workflows/a2ui-flutter-generative-ui.md](../../workflows/a2ui-flutter-generative-ui.md)
- 审计 GenUI 适用性：[audit-genui-fit.md](audit-genui-fit.md)
- 官方文档：
  - [pub.dev/packages/a2ui_flutter](https://pub.dev/packages/a2ui_flutter)
  - [pub.dev/packages/a2ui_core](https://pub.dev/packages/a2ui_core)
  - [pub.dev/packages/a2ui_agent](https://pub.dev/packages/a2ui_agent)
  - [a2ui.org](https://a2ui.org)

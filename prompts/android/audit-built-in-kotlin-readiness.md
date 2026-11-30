# 审计项目 Built-in Kotlin 迁移准备状态

**审计应用与插件是否已迁移 Built-in Kotlin，判断能否启用 AGP 9 new DSL**

---

## 适用场景

- 应用开发者想升级到 AGP 9，需要判断所有依赖插件是否已支持 Built-in Kotlin
- 判断能否启用 `android.builtInKotlin=true`
- 识别阻塞项并规划迁移路径

---

## 输入要求

在 Cursor 中打开以下文件（或提供内容）：

1. **项目的 `pubspec.yaml`**（包含 dependencies）
2. **`flutter pub deps --json` 输出**（可选，更准确）
3. **当前 Flutter 版本**（`flutter --version` 输出）

---

## 提示词模板

```markdown
我想审计项目的依赖插件是否已支持 Built-in Kotlin，判断能否启用 AGP 9 new DSL。

## 当前环境

- Flutter 版本：[粘贴 `flutter --version` 输出]
- 当前 AGP 版本：[粘贴 android/build.gradle 中的 AGP 版本，如 8.3.0 或 9.3.1]
- 项目依赖：

[粘贴 pubspec.yaml 的 dependencies 部分，或 `flutter pub deps --json` 输出]

## 要求

请按以下步骤审计：

1. **列出所有带 Android 平台支持的插件**（排除纯 Dart 包）
2. **对每个插件，检查以下内容**：
   - 在 pub.dev 查找最新版本的 `pubspec.yaml`
   - 查看 `environment.flutter` 是否 `>= 3.44.0`（表示已支持 Built-in Kotlin）
   - 如果当前依赖版本低于已迁移版本，标记「需升级」
   - 如果最新版本仍未迁移（`flutter < 3.44.0`），标记「阻塞项」
3. **生成三类清单**：
   - ✅ **已迁移**（无需操作）
   - 🔄 **未迁移但有新版本**（需升级 pubspec.yaml）
   - ❌ **阻塞项**（需联系作者或 fork）
4. **给出结论**：
   - 能否立即启用 `android.builtInKotlin=true`？
   - 如果不能，给出具体阻塞项清单和建议

## 输出格式

请用以下格式返回：

```markdown
## 依赖插件迁移状态审计

### ✅ 已迁移（无需操作）
- `package_name: ^x.y.z`（pubspec: flutter >= 3.44.0）
- ...

### 🔄 未迁移但有新版本（需升级）
- `package_name: ^old_version` → `^new_version`（新版已迁移）
- 建议在 pubspec.yaml 中升级到新版本
- ...

### ❌ 阻塞项（需人工处理）
- `package_name: ^x.y.z`（作者未迁移，pub.dev 最新版仍 flutter < 3.44.0）
  - **仓库**：[GitHub 链接]（如果能找到）
  - **建议**：联系作者、fork 自行迁移、或等待更新
- ...

## 结论

- **当前状态**：[所有依赖已迁移 / 有 N 个阻塞项]
- **能否启用 android.builtInKotlin=true**：[是 / 否]
- **下一步操作**：
  1. [具体操作清单]
  2. ...
```
```

---

## 验证步骤

AI 返回结果后，人工确认：

1. **检查 AI 给出的阻塞项清单是否准确**
   - 在 pub.dev 上查看插件的最新版本
   - 确认 `pubspec.yaml` 的 `environment.flutter` 是否确实 < 3.44.0

2. **升级可用新版本**
   - 在 `pubspec.yaml` 中更新版本号
   - 运行 `flutter pub upgrade`

3. **处理阻塞项**
   - 联系插件作者，提交 issue（模板见官方文档）
   - 或自行 fork 并迁移（参考插件作者迁移路径）
   - 或等待作者更新

4. **重新审计**
   - 升级依赖后，再次运行此提示词，确认无阻塞项

---

## 常见问题

### Q: AI 说某插件已迁移，但我看 pubspec.yaml 还是 flutter >= 2.0.0？

**A**: 可能 AI 查看的是旧版本。人工到 pub.dev 确认最新版本号，并检查该版本的 `pubspec.yaml`。

### Q: 插件的 `environment.flutter` 写的是 `>= 3.44.0`，但 `android/build.gradle` 还有 `kotlin-android` plugin？

**A**: 这是插件作者未完成迁移。虽然 `pubspec.yaml` 声称支持 3.44，但配置未改。
- 提交 issue 给作者
- 或自行 fork 并迁移

### Q: 我用的是私有插件（Git 依赖），怎么审计？

**A**: AI 无法访问私有仓库。人工检查：
1. 克隆私有插件仓库
2. 查看 `android/build.gradle` 是否还 apply `kotlin-android` plugin
3. 查看 `pubspec.yaml` 的 `environment.flutter` 是否 >= 3.44.0
4. 如果未迁移，自行迁移后提交

---

## 相关资源

- 主工作流：[workflows/agp9-built-in-kotlin-migration.md](../../workflows/agp9-built-in-kotlin-migration.md)
- 迁移提示词：[prompts/android/migrate-gradle-to-built-in-kotlin.md](migrate-gradle-to-built-in-kotlin.md)
- 官方文档：[https://docs.flutter.dev/release/breaking-changes/migrate-to-built-in-kotlin/for-app-developers](https://docs.flutter.dev/release/breaking-changes/migrate-to-built-in-kotlin/for-app-developers)

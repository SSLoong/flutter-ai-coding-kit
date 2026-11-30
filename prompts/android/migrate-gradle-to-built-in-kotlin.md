# 安全迁移 Gradle 配置到 Built-in Kotlin

**迁移应用或插件的 Gradle 配置，移除 Kotlin Gradle Plugin，改用 AGP Built-in Kotlin**

---

## 适用场景

- 应用开发者迁移 `android/app/build.gradle` 到 Built-in Kotlin
- 插件作者迁移 `android/build.gradle` 到 Built-in Kotlin
- 验证迁移后的构建是否通过

---

## 输入要求

在 Cursor 中打开以下文件（或提供内容）：

1. **`android/app/build.gradle` 或 `android/app/build.gradle.kts`**（应用）
2. **或 `android/build.gradle` 或 `android/build.gradle.kts`**（插件）
3. **`android/gradle.properties`**
4. **当前 Flutter 版本**（`flutter --version` 输出）

---

## 提示词模板

```markdown
我想迁移项目的 Gradle 配置到 AGP Built-in Kotlin，移除手工 Kotlin Gradle Plugin。

## 当前环境

- Flutter 版本：[粘贴 `flutter --version` 输出]
- 项目类型：[应用 / 插件]
- AGP 版本：[粘贴 android/build.gradle 中的 AGP 版本]

## 当前配置

[粘贴 android/app/build.gradle 或 android/build.gradle 的完整内容]

## 当前 gradle.properties

[粘贴 android/gradle.properties 的内容]

## 要求

请按以下步骤生成迁移后的配置：

1. **检查当前配置**：
   - 识别 `kotlin-android` plugin 的位置（`plugins {}` 块或 `apply plugin:` 语句）
   - 识别 `kotlinOptions` 块的位置
   - 确认当前 `jvmTarget` 值

2. **生成迁移后的配置**：
   - 移除 `kotlin-android` plugin（从 `plugins {}` 块或 `apply plugin:` 语句）
   - 移除 `kotlinOptions` 块
   - 在 `android {}` 块**外部**添加 `kotlin { compilerOptions { ... } }` 块
   - 保持其他配置不变（如 `android {}`、`dependencies {}`、`flutter {}`）

3. **验证命令**：
   - 给出验证构建的命令（`flutter build apk --debug`）
   - 说明何时可以启用 `android.builtInKotlin=true`

## 输出格式

请用以下格式返回：

```markdown
## 迁移后的 build.gradle(.kts)

[完整的迁移后配置，包含完整的 plugins、android、kotlin、dependencies 块]

## gradle.properties 修改

[如果需要修改 gradle.properties，给出完整内容；否则说明「无需修改」]

## 验证步骤

1. 替换 `android/app/build.gradle`（或 `android/build.gradle`）为上面的内容
2. 运行以下命令验证：

\`\`\`bash
cd android
./gradlew clean
./gradlew assembleDebug
# 或
flutter build apk --debug
\`\`\`

3. 如果验证通过，说明迁移成功
4. [应用] 在所有依赖插件已迁移后，编辑 `android/gradle.properties`，设置 `android.builtInKotlin=true`，再次验证
5. [插件] 更新 `pubspec.yaml` 的最低版本约束：`flutter: ">=3.44.0"`、`sdk: ^3.12.0`

## 常见错误与处理

- 如果出现「Could not find org.jetbrains.kotlin.gradle.dsl.JvmTarget」：确认 AGP 版本 >= 9.0.0
- 如果出现「Library projects cannot set applicationIdSuffix」：升级 Flutter 到 3.50.1+
- 如果构建失败且提示某插件不兼容：说明该插件未迁移，回到依赖审计步骤
```
```

---

## 验证步骤

AI 返回配置后，人工确认：

1. **检查生成的配置是否正确**
   - `kotlin-android` plugin 已完全移除
   - `kotlinOptions` 块已完全移除
   - `kotlin { compilerOptions { ... } }` 块在 `android {}` **外部**
   - `jvmTarget` 值与原配置一致（通常 `JVM_17`）

2. **应用配置**
   - 替换对应的 `build.gradle` 文件
   - 保存

3. **验证构建（Built-in Kotlin 仍关闭）**
   ```bash
   flutter clean
   flutter build apk --debug
   ```
   - 如果成功，说明配置正确
   - 如果失败，检查报错信息（见常见错误）

4. **启用 Built-in Kotlin**（应用且依赖全部迁移后）
   - 编辑 `android/gradle.properties`，设置 `android.builtInKotlin=true`
   - 再次验证：
     ```bash
     flutter clean
     flutter build apk --debug
     flutter build apk --release
     ```

5. **插件额外步骤**
   - 更新 `pubspec.yaml` 最低版本约束
   - 更新 `CHANGELOG.md`
   - 发布新版本

---

## 常见问题

### Q: AI 生成的 `kotlin {}` 块放在了 `android {}` 内部？

**A**: 这是错误的。`kotlin {}` 块必须在 `android {}` **外部**，与 `plugins {}`、`android {}`、`dependencies {}` 平级。

**正确示例**：

```gradle
plugins {
    id("com.android.application")
}

android {
    // ...
}

kotlin {
    compilerOptions {
        jvmTarget = org.jetbrains.kotlin.gradle.dsl.JvmTarget.JVM_17
    }
}

dependencies {
    // ...
}
```

### Q: 我的项目用 Groovy DSL（`build.gradle`），`JvmTarget.JVM_17` 报错？

**A**: Groovy DSL 需要用不同的引用方式：

```gradle
// build.gradle（Groovy）
kotlin {
    compilerOptions {
        jvmTarget = org.jetbrains.kotlin.gradle.dsl.JvmTarget.JVM_17
    }
}
```

如果仍报错，确认 AGP 版本 >= 9.0.0。

### Q: 插件迁移后，示例应用 `example/` 还有 `kotlin-android` plugin？

**A**: 插件的 `example/` 是一个独立的 Flutter 应用，也需要按应用路径迁移：
1. 迁移 `example/android/app/build.gradle`
2. 确认所有依赖插件（包括你正在迁移的这个插件）都已支持 Built-in Kotlin
3. 启用 `example/android/gradle.properties` 的 `android.builtInKotlin=true`

### Q: 我有多个 Flavor，每个 flavor 都要改吗？

**A**: `kotlin {}` 块是全局的，只需在 `build.gradle` 中添加一次。每个 flavor 的 `productFlavors {}` 配置无需修改。

示例：

```gradle
android {
    // ...
    
    flavorDimensions += "environment"
    productFlavors {
        create("dev") {
            dimension = "environment"
            applicationIdSuffix = ".dev"
        }
        create("prod") {
            dimension = "environment"
        }
    }
}

kotlin {
    compilerOptions {
        jvmTarget = org.jetbrains.kotlin.gradle.dsl.JvmTarget.JVM_17
    }
}
```

验证每个 flavor：

```bash
flutter build apk --flavor dev --debug
flutter build apk --flavor prod --release
```

### Q: 我的项目有多个 Android module（如 app + custom_module），都要改吗？

**A**: 是的。每个 module 的 `build.gradle` 都要迁移：
- `android/app/build.gradle`（应用 module）
- `android/custom_module/build.gradle`（自定义 module）

每个 module 都要添加 `kotlin { compilerOptions { ... } }` 块。

---

## 相关资源

- 主工作流：[workflows/agp9-built-in-kotlin-migration.md](../../workflows/agp9-built-in-kotlin-migration.md)
- 审计提示词：[prompts/android/audit-built-in-kotlin-readiness.md](audit-built-in-kotlin-readiness.md)
- 官方应用迁移指南：[https://docs.flutter.dev/release/breaking-changes/migrate-to-built-in-kotlin/for-app-developers](https://docs.flutter.dev/release/breaking-changes/migrate-to-built-in-kotlin/for-app-developers)
- 官方插件迁移指南：[https://docs.flutter.dev/release/breaking-changes/migrate-to-built-in-kotlin/for-plugin-authors](https://docs.flutter.dev/release/breaking-changes/migrate-to-built-in-kotlin/for-plugin-authors)

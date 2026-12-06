# Flutter Android AGP 9 与 Built-in Kotlin 迁移

**应用与插件的 Android Gradle Plugin 9 新 DSL 与 Built-in Kotlin 完整迁移工作流**

> 作者：Loong (SSLoong) | 日期：2026-11-30

本文对齐 **Flutter 3.50.1**（2026-11-20 发布）、**Android Gradle Plugin 9.3.1**、**Gradle 9.5.0** 与官方文档 [Built-in Kotlin migration overview](https://docs.flutter.dev/release/breaking-changes/migrate-to-built-in-kotlin)。

---

## 📋 背景

Flutter 3.50（2026-11-11）把 Flutter Gradle Plugin 重写到 Android Gradle Plugin 9 的公开新 DSL API，取代了旧的 `BaseExtension` 内部接口。同时，AGP 9 移除了对手工应用 Kotlin Gradle Plugin（KGP，即 `kotlin-android` plugin）的支持，要求改用 **Built-in Kotlin**（AGP 内置的 Kotlin 编译支持）。

这对 Flutter 项目与插件作者有三重影响：

1. **插件必须迁移**：带 Android 原生代码的插件如果仍手工 apply `kotlin-android` plugin，未来 pub.dev 评分会下降，并在 AGP 10 下构建失败。
2. **应用的迁移前提**：应用只有在所有依赖插件都支持 Built-in Kotlin 后，才能启用 AGP 9 new DSL（即 `android.builtInKotlin=true`）。
3. **Flutter 版本要求**：AGP 9 + Built-in Kotlin 需要 Flutter ≥ 3.47（启用 `android.builtInKotlin=true`）；插件迁移需要 Flutter ≥ 3.44（支持 `kotlin.compilerOptions {}`）。

Flutter 3.50.1 修复了 3.50.0 的两处静默构建问题：
- 自定义 `buildType` 或 `applicationIdSuffix` 导致「Library projects cannot set applicationIdSuffix」错误
- Manifest-only `versionCode` 在 split APK 时导致重复 versionCode

**建议在 Flutter 3.50 线上使用 3.50.1+**。

AI 在此工作流中适合：审计项目依赖是否已迁移、生成 Gradle 配置片段、判断何时能启用 AGP 9 new DSL、排查构建错误。但**构建配置、商店提交、版本发布的最终决策由人负责**。

---

## 🎯 目标

- ✅ 判断项目与依赖插件是否已支持 Built-in Kotlin
- ✅ 迁移应用或插件的 Gradle 配置到 AGP Built-in Kotlin
- ✅ 更新插件的 `pubspec.yaml` 最低 Flutter 版本约束
- ✅ 决定何时启用 `android.builtInKotlin=true`（应用）
- ✅ 兼容 Flavor 多环境、多 module、add-to-app 项目
- ✅ 验证构建通过并记录 CHANGELOG

---

## 🔧 适用场景与决策表

### 场景适用度

| 场景 | 适合度 | 说明 |
|------|--------|------|
| Flutter 应用升级到 AGP 9 new DSL | ⭐⭐⭐⭐⭐ | 本文主路径：审计依赖 → 迁移配置 → 启用 |
| 插件作者迁移到 Built-in Kotlin | ⭐⭐⭐⭐⭐ | 官方强制，未来 pub.dev 评分下降 / AGP 10 失败 |
| 新项目（Flutter 3.50+ 创建） | ⭐⭐⭐ | 新项目默认 AGP 9 + Built-in Kotlin，无需迁移 |
| 现有项目在 Flutter < 3.47 | ⭐⭐ | 只能用 `android.builtInKotlin=false`，暂不能启用 |
| 依赖插件尚未迁移 | ⭐ | 阻塞应用启用；必须等插件更新或自行 fork |

### 该不该迁移？何时迁移？

```
你的项目：

├─ 是 Flutter 插件作者？
│  └─ 是 → 立即迁移（插件必须支持 Built-in Kotlin）
│          ├─ 更新 Gradle 配置
│          ├─ 提升 pubspec.yaml 最低 Flutter 版本到 >=3.44.0
│          └─ 记录 CHANGELOG 并发布新版本
│
├─ 是 Flutter 应用开发者？
│  ├─ 所有依赖插件都已支持 Built-in Kotlin？
│  │  └─ 是 → 可启用 android.builtInKotlin=true
│  │          ├─ 迁移应用的 Gradle 配置
│  │          └─ 启用 AGP 9 new DSL
│  │
│  └─ 有插件尚未支持 Built-in Kotlin？
│     └─ 暂不能启用 android.builtInKotlin=true
│         ├─ 保持 android.builtInKotlin=false（临时）
│         ├─ 联系插件作者或等待更新
│         └─ 或自行 fork 并迁移
│
└─ 只升级 Flutter 版本，不升级 AGP？
   └─ AGP < 9 → 无需迁移（但插件作者仍需迁移为未来准备）
```

---

## 🚀 完整流程

下面用「应用开发者从 AGP 8 迁移到 AGP 9」与「插件作者迁移」两条路径演示。

---

## 路径一：应用开发者迁移

### Step 1: 确认 Flutter 版本与依赖

**人工操作**：

```bash
# 1. 确认 Flutter 版本（必须 ≥ 3.47 才能启用 android.builtInKotlin=true）
flutter --version
# 输出示例：Flutter 3.50.1 • channel stable • Dart 3.14.0

# 2. 查看项目当前 AGP 版本
grep 'com.android.application' android/build.gradle android/app/build.gradle
# 或在 Kotlin DSL（build.gradle.kts）中查找

# 3. 查看依赖插件清单
flutter pub deps --style=compact | grep -E '^\|-- |^\+-- '
```

**检查清单**：
- [ ] Flutter ≥ 3.47（启用 Built-in Kotlin 需要）
- [ ] 当前 AGP 版本（若 < 9，建议升级到 9.3.1+）
- [ ] 依赖插件清单（下一步审计）

---

### Step 2: 审计依赖插件是否已支持 Built-in Kotlin

**AI 提示词**（可复制）：见 [prompts/android/audit-built-in-kotlin-readiness.md](../prompts/android/audit-built-in-kotlin-readiness.md)。

**人工操作**：

```bash
# 列出所有依赖插件及其版本
flutter pub deps --json > deps.json
```

**AI 应做的事**：
1. 读取 `deps.json` 或 `pubspec.yaml` 的 dependencies
2. 对每个插件（带 Android 平台支持的），在 pub.dev 查找其最新版本的 `pubspec.yaml`，检查 `environment.flutter` 是否 `>= 3.44.0`
3. 或克隆插件源码，检查 `android/build.gradle` 是否还 apply `kotlin-android` plugin
4. 生成「已迁移」、「未迁移但有新版本」、「阻塞项」三类清单

**输出示例**（AI 应返回）：

```markdown
## 依赖插件迁移状态

### ✅ 已迁移（无需操作）
- `path_provider: ^2.1.5`（pubspec: flutter >= 3.44.0）
- `shared_preferences: ^2.3.3`（pubspec: flutter >= 3.44.0）

### 🔄 未迁移但有新版本（需升级）
- `image_picker: ^1.0.0` → `^1.1.0`（新版已迁移）
- `url_launcher: ^6.2.0` → `^6.3.0`（新版已迁移）

### ❌ 阻塞项（需人工处理）
- `custom_plugin: ^1.0.0`（作者未迁移，pub.dev 最新版仍 flutter >= 2.0.0）
  - **建议**：联系作者或 fork 自行迁移

**结论**：升级 `image_picker` 和 `url_launcher` 后，**剩余阻塞项 1 个**。需等待或自行 fork。
```

**人工决策**：
- 若有阻塞项：联系插件作者、fork 迁移、或等待
- 若全部已迁移：进入 Step 3

---

### Step 3: 迁移应用的 Gradle 配置

**人工操作**：

#### 3.1 检查 `gradle.properties` 标志

Flutter 3.50.1 在首次构建时自动添加这两个标志（如果缺失）：

```properties
# android/gradle.properties
android.newDsl=false
android.builtInKotlin=false
```

如果是 add-to-app 项目，必须手动添加到宿主 app 的 `gradle.properties`。

#### 3.2 移除手工 Kotlin Gradle Plugin

打开 `android/app/build.gradle`（Groovy）或 `android/app/build.gradle.kts`（Kotlin DSL），找到 `kotlin-android` plugin：

**Before**（`plugins {}` 块）：

```gradle
// android/app/build.gradle.kts
plugins {
    id("com.android.application")
    id("kotlin-android")  // 移除这一行
    id("dev.flutter.flutter-gradle-plugin")
}
```

或 legacy `apply` 语法（仅 Groovy）：

```gradle
// android/app/build.gradle
apply plugin: 'com.android.application'
apply plugin: 'kotlin-android'  // 移除这一行
```

**移除**：

```gradle
// android/app/build.gradle.kts
plugins {
    id("com.android.application")
    id("kotlin-android")  // 删除
    id("dev.flutter.flutter-gradle-plugin")
}
```

#### 3.3 移除 `kotlinOptions` 块并添加 `kotlin.compilerOptions {}`

**Before**：

```gradle
android {
    // ...
    kotlinOptions {
        jvmTarget = JavaVersion.VERSION_17.toString()
    }
}
```

**After**：

```gradle
android {
    // ...
    // kotlinOptions 已删除
}

kotlin {
    compilerOptions {
        jvmTarget = org.jetbrains.kotlin.gradle.dsl.JvmTarget.JVM_17
    }
}
```

**完整示例**（`build.gradle.kts`）：

```gradle
plugins {
    id("com.android.application")
    id("dev.flutter.flutter-gradle-plugin")
}

android {
    namespace = "com.example.myapp"
    compileSdk = flutter.compileSdkVersion

    defaultConfig {
        applicationId = "com.example.myapp"
        minSdk = flutter.minSdkVersion
        targetSdk = flutter.targetSdkVersion
        versionCode = flutter.versionCode
        versionName = flutter.versionName
    }

    buildTypes {
        release {
            signingConfig = signingConfigs.getByName("debug")
        }
    }
}

kotlin {
    compilerOptions {
        jvmTarget = org.jetbrains.kotlin.gradle.dsl.JvmTarget.JVM_17
    }
}

flutter {
    source = "../.."
}
```

**AI 提示词**（可复制）：见 [prompts/android/migrate-gradle-to-built-in-kotlin.md](../prompts/android/migrate-gradle-to-built-in-kotlin.md)。

**检查清单**：
- [ ] `kotlin-android` plugin 已移除
- [ ] `kotlinOptions` 块已移除
- [ ] 新增 `kotlin { compilerOptions { jvmTarget = ... } }` 块

---

### Step 4: 验证构建（Built-in Kotlin 仍关闭）

在启用 `android.builtInKotlin=true` 前，先验证配置无误：

```bash
cd android
./gradlew clean
./gradlew assembleDebug
# 或
flutter build apk --debug
```

如果成功，说明 Gradle 配置正确。

**常见错误**：

| 错误 | 原因 | 处理 |
|------|------|------|
| `Could not find org.jetbrains.kotlin.gradle.dsl.JvmTarget` | Kotlin 版本太低 | 确认 AGP 9 自带 KGP 2.4.20+ |
| `Library projects cannot set applicationIdSuffix` | Flutter 3.50.0 bug | 升级到 3.50.1+ |
| 自定义 buildType 构建失败 | Flutter 3.50.0 bug | 升级到 3.50.1+ |

---

### Step 5: 启用 Built-in Kotlin（依赖全部迁移后）

确认所有依赖插件已迁移后，编辑 `android/gradle.properties`：

```properties
# android/gradle.properties
android.newDsl=false
android.builtInKotlin=false
android.builtInKotlin=true  # 改为 true
```

**版本要求**：
- Flutter ≥ 3.47（启用 Built-in Kotlin）
- AGP ≥ 9.0.0

**验证**：

```bash
flutter clean
flutter build apk --debug
flutter build apk --release
```

如果失败，检查报错信息：
- 若提示某插件不兼容，回到 Step 2 重新审计
- 若提示 Gradle 配置错误，检查 Step 3 是否有遗漏

---

### Step 6: Flavor 多环境支持

如果项目有多个 flavor（如 dev / staging / prod），每个 flavor 的 `build.gradle` 都要迁移。

**示例**（`android/app/build.gradle.kts`）：

```gradle
android {
    // ...

    flavorDimensions += "environment"
    productFlavors {
        create("dev") {
            dimension = "environment"
            applicationIdSuffix = ".dev"
            versionNameSuffix = "-dev"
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

**交叉引用**：见 [workflows/flavor-multi-env.md](flavor-multi-env.md) 了解完整 Flavor 配置。

**验证**：

```bash
flutter build apk --flavor dev --debug
flutter build apk --flavor prod --release
```

---

### Step 7: 提交与记录

**人工操作**：

```bash
git add -A
git commit -m "迁移：应用 Gradle 配置到 AGP 9 Built-in Kotlin

- 移除 kotlin-android plugin 和 kotlinOptions
- 添加 kotlin.compilerOptions { jvmTarget = JVM_17 }
- 启用 android.builtInKotlin=true
- 升级依赖插件：image_picker ^1.0.0 → ^1.1.0, url_launcher ^6.2.0 → ^6.3.0
- 验证通过：flutter build apk --debug/release"

git push origin <branch-name>
```

---

## 路径二：插件作者迁移

### Step 1: 更新插件的 Gradle 配置

打开 `android/build.gradle`（或 `build.gradle.kts`），找到 `kotlin-android` plugin：

**Before**：

```gradle
// android/build.gradle.kts
plugins {
    id("com.android.library")
    id("kotlin-android")  // 移除
}

android {
    // ...
    kotlinOptions {
        jvmTarget = JavaVersion.VERSION_17.toString()
    }
}
```

**After**：

```gradle
plugins {
    id("com.android.library")
}

android {
    // ...
}

kotlin {
    compilerOptions {
        jvmTarget = org.jetbrains.kotlin.gradle.dsl.JvmTarget.JVM_17
    }
}
```

---

### Step 2: 更新 `pubspec.yaml` 最低版本约束

Built-in Kotlin 的 `kotlin.compilerOptions {}` DSL 需要 Kotlin Gradle Plugin ≥ 2.0.0，而 Flutter 3.44 强制最低 KGP 2.0.0。

**Before**：

```yaml
# pubspec.yaml
environment:
  sdk: ^3.0.0
  flutter: ">=2.0.0"
```

**After**：

```yaml
environment:
  sdk: ^3.12.0
  flutter: ">=3.44.0"
```

**检查清单**：
- [ ] `sdk: ^3.12.0`（对应 Flutter 3.44 的 Dart 版本）
- [ ] `flutter: ">=3.44.0"`

---

### Step 3: 更新 `CHANGELOG.md`

```markdown
## <new-plugin-release-version>

- 迁移到 Built-in Kotlin，移除 Kotlin Gradle Plugin
- 更新最低支持版本：Flutter 3.44 / Dart 3.12
- 兼容 Android Gradle Plugin 9+
```

---

### Step 4: 验证插件示例应用

**人工操作**：

```bash
cd example
flutter clean
flutter build apk --debug
flutter build apk --release
```

如果示例应用也 apply KGP，按「路径一」迁移。

**启用 Built-in Kotlin**（需 Flutter ≥ 3.47）：

编辑 `example/android/gradle.properties`：

```properties
android.builtInKotlin=true
```

再次验证：

```bash
flutter clean
flutter build apk --debug
```

---

### Step 5: 发布新版本

**人工操作**：

```bash
# 1. 更新版本号（pubspec.yaml）
# version: 1.1.0

# 2. 提交
git add -A
git commit -m "迁移：Built-in Kotlin 支持，提升最低 Flutter 版本到 3.44"

# 3. 打 tag
git tag v1.1.0
git push origin v1.1.0

# 4. 发布到 pub.dev
dart pub publish
```

---

## ✅ 验证清单

应用开发者完成后确认：

- [ ] Flutter 版本 ≥ 3.47
- [ ] 所有依赖插件已支持 Built-in Kotlin（`flutter >= 3.44.0`）
- [ ] `android/app/build.gradle` 已移除 `kotlin-android` plugin 和 `kotlinOptions`
- [ ] 已添加 `kotlin { compilerOptions { jvmTarget = JVM_17 } }`
- [ ] `android/gradle.properties` 已设置 `android.builtInKotlin=true`
- [ ] `flutter build apk --debug` 通过
- [ ] `flutter build apk --release` 通过
- [ ] 如有 Flavor，每个 flavor 都能构建

插件作者完成后确认：

- [ ] `android/build.gradle` 已移除 `kotlin-android` plugin 和 `kotlinOptions`
- [ ] 已添加 `kotlin { compilerOptions { ... } }`
- [ ] `pubspec.yaml` 最低 `flutter: ">=3.44.0"`、`sdk: ^3.12.0`
- [ ] `CHANGELOG.md` 已记录迁移
- [ ] 插件示例应用能构建（debug / release）
- [ ] 新版本已发布到 pub.dev

---

## 🤔 FAQ

### Q1: 我的项目在 Flutter 3.44，能用 Built-in Kotlin 吗？

**A**: 能**迁移配置**（移除 `kotlin-android` plugin、添加 `kotlin.compilerOptions {}`），但**不能启用** `android.builtInKotlin=true`。启用需要 Flutter ≥ 3.47。

建议先迁移配置，`gradle.properties` 保持 `android.builtInKotlin=false`，等升级到 3.47+ 后再启用。

---

### Q2: 插件还在用 `kotlin-android` plugin，我能强制构建吗？

**A**: Flutter 3.44-3.50 允许临时 fallback：

```properties
# android/gradle.properties
android.builtInKotlin=false
```

但这只是过渡方案。未来 Flutter 版本会移除 fallback，AGP 10 也会彻底移除 KGP 支持。

**建议**：联系插件作者或自行 fork 迁移。

---

### Q3: 我用 add-to-app，Flutter module 怎么迁移？

**A**: Flutter module 本身按「插件作者」路径迁移（`android/build.gradle` 是 library）。

**宿主 app** 的 `gradle.properties` 必须手动添加标志（Flutter 工具不会自动添加）：

```properties
# host-app/android/gradle.properties
android.newDsl=false
android.builtInKotlin=false  # 迁移完成后改 true
```

---

### Q4: AGP 9 new DSL 的 `android.newDsl=false` 是什么？

**A**: Flutter 3.47-3.50 重写了 Flutter Gradle Plugin，兼容 AGP 9 的新 DSL API。

- `android.newDsl=false`（默认）：使用旧 `BaseExtension` 兼容层
- `android.newDsl=true`（实验性）：使用新 DSL（未来默认）

Built-in Kotlin 迁移时，保持 `android.newDsl=false` 即可，不影响 `android.builtInKotlin=true`。

---

### Q5: Flutter 3.50.0 升级后，自定义 buildType 构建失败？

**A**: Flutter 3.50.0 存在两处 bug（已在 3.50.1 修复）：

1. 自定义 `buildType` 或 `applicationIdSuffix` 导致「Library projects cannot set applicationIdSuffix」
2. Manifest-only `versionCode` 在 split APK 时重复

**解决**：升级到 Flutter 3.50.1+：

```bash
flutter upgrade
flutter --version
# 确认输出 3.50.1 或更高
```

---

### Q6: 新项目（`flutter create`）需要迁移吗？

**A**: Flutter 3.50+ 创建的新项目默认使用 AGP 9.3.1 + Built-in Kotlin，无需迁移。

检查方式：

```bash
flutter create test_app
cd test_app
grep 'android.builtInKotlin' android/gradle.properties
# 新项目默认 android.builtInKotlin=true（或无此行，默认 true）
```

---

### Q7: 迁移后，Kotlin 版本警告消失了？

**A**: 是的。AGP 9 的 Built-in Kotlin 自动管理 Kotlin 版本兼容性，Flutter CLI 不再打印 Kotlin 版本警告。

---

### Q8: 我能同时用 AGP 8 和 AGP 9 吗（多 module）？

**A**: **不能**。同一 Gradle 项目必须统一 AGP 版本。

如果有多个 module（如 app + 自定义 library），所有 module 的 AGP 版本必须一致。

---

### Q9: JvmTarget.JVM_17 是什么？能用 JVM_11 吗？

**A**: `JvmTarget.JVM_17` 是 Built-in Kotlin 的 jvmTarget 枚举值，对应 Java 17。

Flutter 3.50 默认工具链要求最低 Java 17。如果项目仍需 Java 11，改成：

```gradle
kotlin {
    compilerOptions {
        jvmTarget = org.jetbrains.kotlin.gradle.dsl.JvmTarget.JVM_11
    }
}
```

但 AGP 9.3.1 + Gradle 9.5.0 推荐 Java 17。

---

### Q10: 能否在 CI 中自动检测依赖插件是否已迁移？

**A**: 可以。在 CI 中尝试启用 `android.builtInKotlin=true` 并构建：

```yaml
# .github/workflows/check-built-in-kotlin.yml
- name: Check Built-in Kotlin
  run: |
    echo "android.builtInKotlin=true" >> android/gradle.properties
    flutter build apk --debug
```

如果失败，说明有插件未迁移。

---

## 💡 最佳实践

1. **插件作者优先迁移**
   - 插件迁移后，应用才能启用 `android.builtInKotlin=true`
   - 尽早发布新版本，避免阻塞应用开发者

2. **应用开发者先审计依赖**
   - 用 AI 审计所有插件（见提示词），列出阻塞项
   - 升级可用新版本，联系作者或 fork 阻塞项

3. **Flavor 项目统一迁移**
   - 所有 flavor 的 `build.gradle` 都要改
   - 每个 flavor 都验证 debug / release 构建

4. **分步验证**
   - 先迁移配置，`android.builtInKotlin=false` 验证通过
   - 再启用 `android.builtInKotlin=true`，逐个 flavor 验证

5. **记录 CHANGELOG**
   - 插件迁移必须记录 CHANGELOG，告知用户最低版本要求
   - 应用迁移可选记录，便于团队追溯

6. **使用 Flutter 3.50.1+**
   - 避免 3.50.0 的自定义 buildType / applicationIdSuffix bug

7. **CI 中强制检查**
   - CI 尝试 `android.builtInKotlin=true` 构建，确保依赖无回退

8. **add-to-app 手动添加标志**
   - 宿主 app 的 `gradle.properties` 必须手动加 `android.builtInKotlin=false`（迁移前）

---

## 🔗 相关资源

### 本仓库资源

- 提示词模板：
  - [prompts/android/audit-built-in-kotlin-readiness.md](../prompts/android/audit-built-in-kotlin-readiness.md) — 审计依赖插件是否已迁移
  - [prompts/android/migrate-gradle-to-built-in-kotlin.md](../prompts/android/migrate-gradle-to-built-in-kotlin.md) — 安全迁移 Gradle 配置并验证
- 交叉工作流：
  - [workflows/flavor-multi-env.md](flavor-multi-env.md) — Flavor 多环境配置

### 官方文档

- **Built-in Kotlin 迁移总览**：[https://docs.flutter.dev/release/breaking-changes/migrate-to-built-in-kotlin](https://docs.flutter.dev/release/breaking-changes/migrate-to-built-in-kotlin)
- **应用开发者迁移指南**：[https://docs.flutter.dev/release/breaking-changes/migrate-to-built-in-kotlin/for-app-developers](https://docs.flutter.dev/release/breaking-changes/migrate-to-built-in-kotlin/for-app-developers)
- **插件作者迁移指南**：[https://docs.flutter.dev/release/breaking-changes/migrate-to-built-in-kotlin/for-plugin-authors](https://docs.flutter.dev/release/breaking-changes/migrate-to-built-in-kotlin/for-plugin-authors)
- **Flutter 3.50 公告**：[https://flutter.dev/blog/whats-new-in-flutter-3-50](https://flutter.dev/blog/whats-new-in-flutter-3-50)
- **Android Gradle Plugin 文档**：[https://developer.android.com/build/releases/gradle-plugin](https://developer.android.com/build/releases/gradle-plugin)
- **Stricter Android Intent verification**：[https://docs.flutter.dev/release/breaking-changes/stricter-android-entrypoint-intent-verification](https://docs.flutter.dev/release/breaking-changes/stricter-android-entrypoint-intent-verification)
- **Restrict Android engine flags in release mode**：[https://docs.flutter.dev/release/breaking-changes/restrict-android-engine-flags-release-mode](https://docs.flutter.dev/release/breaking-changes/restrict-android-engine-flags-release-mode)

### 同时注意

Flutter 3.50 还引入了其他 Android 相关改动，不在本文主体内，但建议了解：

- **Intent 安全加固**：Release 模式下拒绝外部 Intent extras（如 `route`、`dart_entrypoint`），防止运行时注入
- **Engine flags 限制**：Release 模式下禁止通过 Intent 或 `--use-application-binary` 传递引擎标志（如 `--dart-flags`）

---

**应用只有在所有插件都迁移后，才能启用 AGP 9 new DSL 🚀**

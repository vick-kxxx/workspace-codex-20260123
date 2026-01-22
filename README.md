# MainFirst Android Project

这是一个空仓库初始化后的 Android 项目目录结构，包含基础 Gradle 配置、应用模块以及默认的 `main` 资源目录。

## 结构概览

```
.
├── app/
│   ├── build.gradle
│   ├── proguard-rules.pro
│   └── src/
│       └── main/
│           ├── AndroidManifest.xml
│           ├── java/com/example/mainfirst/MainActivity.kt
│           └── res/
│               ├── layout/activity_main.xml
│               └── values/
│                   ├── colors.xml
│                   ├── strings.xml
│                   └── themes.xml
├── build.gradle
├── gradle.properties
├── gradle/wrapper/gradle-wrapper.properties
├── gradlew
├── gradlew.bat
└── settings.gradle
```

## 使用说明

1. 安装 Android Studio 并配置好 Android SDK。
2. 根据本地环境生成 `local.properties`（Android Studio 会自动生成）。
3. 通过 Android Studio 打开项目，等待 Gradle 同步完成。

> 注意：当前仓库提供了 Gradle Wrapper 脚本与配置文件，但未包含 `gradle-wrapper.jar`。如果需要使用命令行的 `./gradlew`，请在 Android Studio 中执行一次 Gradle 同步或运行 `gradle wrapper` 生成该文件。

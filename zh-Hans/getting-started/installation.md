# 安装

原文：<https://catnies.github.io/sparrow-ui-wiki/zh-Hans/getting-started/installation>

## 兼容性

各个受支持的 Paper 和 Folia 版本共用一个 Sparrow UI 构件。从 `beta.39` 起，Sparrow UI 支持 Paper `26.4`。

| Minecraft 版本 | Paper | Folia |
| :-: | :-: | :-: |
| `1.21.11` \~ `26.3` | ✅ | ✅ |
| `26.4` | ✅ | 待验证 |

Sparrow UI 以 Java 21 编译。运行时请使用对应服务端版本要求的 Java 环境。

> **备注：在 Spigot 上使用**
>
> Spigot 支持仍处于实验阶段。本 wiki 的示例使用了 Paper 的 `DataComponentTypes` 和 Adventure 的 `Component` 等 Paper API，在 Spigot 上需要换成 `ItemMeta` 等 Spigot 提供的写法。

## 添加依赖

先加仓库：

**Gradle Kotlin**

```kotlin
repositories {
  maven("https://repo.momirealms.net/snapshots")
}
```

**Gradle Groovy**

```groovy
repositories {
  maven { url = 'https://repo.momirealms.net/snapshots' }
}
```

**Maven**

```xml
<repositories>
<repository>
  <id>momirealms</id>
  <url>https://repo.momirealms.net/snapshots</url>
</repository>
</repositories>
```

再加依赖，并把 `net.momirealms.sparrow.ui` 整体 relocate 到你自己的包名下。把下面的 `VERSION` 换成 [GitHub 仓库](https://github.com/Catnies/sparrow-ui) README 中的最新版本号，`com.example.myplugin.libraries.sparrow.ui` 换成你插件独有的目标包名：

**Gradle Kotlin**

```kotlin
dependencies {
  implementation("net.momirealms:sparrow-ui:VERSION")
}

tasks.shadowJar {
  relocate("net.momirealms.sparrow.ui", "com.example.myplugin.libraries.sparrow.ui")
}
```

**Gradle Groovy**

```groovy
dependencies {
  implementation 'net.momirealms:sparrow-ui:VERSION'
}

shadowJar {
  relocate 'net.momirealms.sparrow.ui', 'com.example.myplugin.libraries.sparrow.ui'
}
```

**Maven**

```xml
<dependency>
<groupId>net.momirealms</groupId>
<artifactId>sparrow-ui</artifactId>
<version>VERSION</version>
</dependency>

<!-- maven-shade-plugin 的 <configuration> 里 -->
<relocations>
<relocation>
  <pattern>net.momirealms.sparrow.ui</pattern>
  <shadedPattern>com.example.myplugin.libraries.sparrow.ui</shadedPattern>
</relocation>
</relocations>
```

> **注意：relocate 不是可选项**
>
> Sparrow UI 会把一份反射代理装进**服务端类加载器**，代理类的包名跟着 Sparrow UI 的运行时包名走。不 relocate 的话，任何两个带了 Sparrow UI 的插件都会在服务端类加载器里撞上同名类。

## 初始化

在 `onEnable` 里调用一次 `setUp`，把你的插件实例交给 Sparrow UI：

```java
package com.example.myplugin;

import net.momirealms.sparrow.ui.SparrowUI;
import org.bukkit.plugin.java.JavaPlugin;

public final class MyPlugin extends JavaPlugin {

    @Override
    public void onEnable() {
        SparrowUI.getInstance().setUp(this);
    }
}
```

这一步会安装反射代理、创建窗口管理器与网络管理器，开始跟踪在线玩家，并让 Sparrow UI 的调度器使用你的插件实例。Sparrow UI 不会自动推断所属插件，没有调用 `setUp` 就使用它的调度器、窗口或 Signal 定时功能，会抛出 `IllegalStateException`。

插件禁用时，Sparrow UI 会监听禁用事件，关闭窗口管理器、网络管理器和自己的调度器。你不需要额外调用 Sparrow UI 的关闭方法。

> **危险：先完成 setUp，再使用其他 API**
>
> 在 `setUp` 完成之前，不要访问 Sparrow UI 的任何类，也不要构建 Item、Pane 或 Window。

**下一步**：[快速开始](https://catnies.github.io/sparrow-ui-wiki/zh-Hans/getting-started/quick-start.md) — 编写并打开一个带按钮的欢迎菜单

# IntelliJ Platform Testing Extension

Tip: FAQ

See [IntelliJ Platform Gradle Plugin – FAQ](tools-intellij-platform-gradle-plugin-faq.html) and [Migrating from Gradle IntelliJ Plugin (1.x)](tools-intellij-platform-gradle-plugin-migration.html).

The IntelliJ Platform Gradle Plugin introduces a top-level `intellijPlatformTesting` extension.
It provides a possibility for registering custom tasks for running the IDE, unit tests, UI tests, or performance tests.

For each of the custom tasks, a dedicated sandbox is created to isolate them from other tasks or the build flow as they may rely on a different IntelliJ Platform version, plugins, or other configuration.

## IntelliJ Platform Testing

After the IntelliJ Platform Gradle Plugin is [applied](tools-intellij-platform-gradle-plugin.html#setup), the `intellijPlatformTesting` extension can be used for registering new tasks to fulfil specific requirements of the project.

The extension exposes four `NamedDomainObjectContainer` instances for registering task configurations.
Registering an entry creates an execution task with the entry's name and a sandbox preparation task named `prepareSandbox_<name>`.
The container names describe task types, not additional tasks created merely by accessing the containers.

For a separate Starter-based UI-test workflow, see [Run UI tests in CI](tools-intellij-platform-gradle-plugin-recipes.html#run-ui-tests-in-ci).
The built-in task is named `testUi`; the custom-task container remains `testIdeUi`.

Example:

Kotlin:

```KOTLIN
intellijPlatformTesting {
  runIde
  testIde
  testIdeUi
  testIdePerformance
}
```

Groovy:

```GROOVY
intellijPlatformTesting {
  runIde
  testIde
  testIdeUi
  testIdePerformance
}
```

By default, created tasks depend on the IntelliJ Platform defined with [Dependencies Extension](tools-intellij-platform-gradle-plugin-dependencies-extension.html).
Configure the entry directly to select another IDE, and use `task {}` or `prepareSandboxTask {}` to customize its execution or sandbox preparation.

Each registered entry extends the [IntelliJ Platform dependency configuration model](tools-intellij-platform-gradle-plugin-dependencies-extension.html#dependency-configuration-parameters), so properties like `type`, `version`, `productMode`, `useInstaller`, and `useCache` can be configured directly on the entry.
The additional `localPath` property selects a local IDE installation and takes precedence over a remote request.
Without `localPath`, explicitly setting `type`, `version`, or `useInstaller` selects a custom remote IDE even if the project's base IDE is local.
Otherwise, the base local IDE is reused when one is configured.
The `version` accepts `"latest"` (or `Constraints.LATEST_VERSION`) to resolve the [newest available installer release](tools-intellij-platform-gradle-plugin-dependencies-extension.html#target-versions-latest) for the configured `type`.

In projects using the [Module](tools-intellij-platform-gradle-plugin-plugins.html#module) plugin, this extension can register custom `testIde` tasks only.
Register custom `runIde`, `testIdeUi`, and `testIdePerformance` tasks in the root project using the [Platform](tools-intellij-platform-gradle-plugin-plugins.html#platform) plugin.

Example:

Kotlin:

```KOTLIN
val runPhpStorm by intellijPlatformTesting.runIde.registering {
  type = IntelliJPlatformType.PhpStorm
  version = ...
  useInstaller = ...
  localPath = ...

  sandboxDirectory = ...

  splitMode = ...
  pluginInstallationTarget = ...

  task {
    ...
  }

  prepareSandboxTask {
    ...
  }

  plugins {
    ...
  }
}
```

Groovy:

```GROOVY
intellijPlatformTesting.runIde {
  runPhpStorm {
    type = IntelliJPlatformType.PhpStorm
    version = ...
    useInstaller = ...
    localPath = ...

    sandboxDirectory = ...

    splitMode = ...
    pluginInstallationTarget = ...

    task {
      ...
    }

    prepareSandboxTask {
      ...
    }

    plugins {
      ...
    }
  }
}
```

### Common Properties

| Property |Type |Default or behavior |
---------------------------------------
| `name` |`String` (read-only) |The registered entry's name, also used for the execution task. |
| `localPath` |`DirectoryProperty` |Unset. Selects a local IDE instead of downloading one. |
| `sandboxDirectory` |`DirectoryProperty` |Inherits the base `prepareSandbox` task's sandbox directory. |
| `splitMode` |`Property<Boolean>` |Inherits the base `prepareSandbox` task's split-mode setting. |
| `pluginInstallationTarget` |`Property<PluginInstallationTarget>` |Inherits the base `prepareSandbox` task's installation target; the effective default is `BACKEND`. |
| `splitModeTarget` |`Property<SplitModeTarget>` |Deprecated compatibility alias for `pluginInstallationTarget`. |

Each entry implements `Buildable` and can be passed directly to `dependsOn()` to schedule its execution task.
The `task` and `prepareSandboxTask` properties provide read-only access to the corresponding `TaskProvider` instances.

### 

`task {}`

Depending on the type of registered object, a different `task` class is available for configuration:

| Type |Task class |
--------------------
| `runIde` |[RunIdeTask](tools-intellij-platform-gradle-plugin-tasks.html#runIde) |
| `testIde` |[TestIdeTask](tools-intellij-platform-gradle-plugin-tasks.html#testIde) |
| `testIdeUi` |[TestIdeUiTask](tools-intellij-platform-gradle-plugin-tasks.html#testIdeUi) |
| `testIdePerformance` |[TestIdePerformanceTask](tools-intellij-platform-gradle-plugin-tasks.html#testIdePerformance) |

### 

`prepareSandboxTask {}`

The `prepareSandboxTask` refers to a dedicated [PrepareSandboxTask](tools-intellij-platform-gradle-plugin-tasks.html#prepareSandbox) task instance, connected only with a newly created task.
The name of this task is based on the name of created task, like `prepareSandbox_[TASK_NAME]`.
The execution task uses this task's sandbox automatically.
For `runIde` entries, the sandbox also includes the current host's [native variant](tools-intellij-platform-gradle-plugin-extension.html#intellijPlatform-nativeVariants) when native variants are enabled.
Custom `testIde`, `testIdeUi`, and `testIdePerformance` entries do not select a native variant automatically.

### 

`testFramework(...)`

Adds a dependency on a `test-framework` library variant for the created testing entry.
The version can be provided as a string or as a `Provider<String>`.
When omitted, the closest version matching the configured IntelliJ Platform build is used.
This is the entry's target platform build, which can differ from the project's base IntelliJ Platform.

See also:

* [Types: TestFrameworkType](tools-intellij-platform-gradle-plugin-types.html#TestFrameworkType)

* [Dependencies Extension: Testing](tools-intellij-platform-gradle-plugin-dependencies-extension.html#testing)

### 

`testFrameworks(...)`

Adds dependencies on multiple `test-framework` library variants for the created testing entry.
It accepts either vararg `TestFrameworkType` arguments or a `List<TestFrameworkType>`.
The closest version matching the configured IntelliJ Platform build is selected for every variant.

Kotlin:

```KOTLIN
import org.jetbrains.intellij.platform.gradle.TestFrameworkType

val platformTests by intellijPlatformTesting.testIde.registering {
  testFrameworks(
    TestFrameworkType.Platform,
    TestFrameworkType.Plugin.Java,
  )
  testFrameworks(
    listOf(
      TestFrameworkType.JUnit5,
      TestFrameworkType.Plugin.Maven,
    )
  )
}
```

Groovy:

```GROOVY
import org.jetbrains.intellij.platform.gradle.TestFrameworkType

intellijPlatformTesting.testIde {
  platformTests {
    testFrameworks(
      TestFrameworkType.Platform.INSTANCE,
      TestFrameworkType.Plugin.Java.INSTANCE
    )
    testFrameworks([
      TestFrameworkType.JUnit5.INSTANCE,
      TestFrameworkType.Plugin.Maven.INSTANCE
    ])
  }
}
```

The plural overloads do not accept an explicit version.
To pin a specific version, call `testFramework(type, version)` separately.

See also:

* [Types: TestFrameworkType](tools-intellij-platform-gradle-plugin-types.html#TestFrameworkType)

* [Dependencies Extension: Testing](tools-intellij-platform-gradle-plugin-dependencies-extension.html#testing)

### 

`plugins {}`

Configures plugins for the registered entry's IDE and test classpaths and sandbox.

Remote and local plugin dependencies from the project's test plugin configurations are inherited.
Bundled plugin and module helpers resolve against the entry's target IDE.
Plugins can also be disabled in the entry's sandbox.

Example:

Kotlin:

```KOTLIN
val runIdeWithPlugins by intellijPlatformTesting.runIde.registering {
  // ...
  plugins {
    plugin("pluginId", "1.0.0") {
      excludeBundledLibrary("jena-*.jar")
      excludeBundledLibraries("legacy-*.jar", "unused-*.jar")
    }
    disablePlugin("bundledPluginId")
  }
}
```

Groovy:

```GROOVY
intellijPlatformTesting.runIde {
  runIdeWithPlugins {
    // ...
    plugins {
      plugin('pluginId', '1.0.0', '') {
        excludeBundledLibrary('jena-*.jar')
        excludeBundledLibraries('legacy-*.jar', 'unused-*.jar')
      }
      disablePlugin('bundledPluginId')
    }
  }
}
```

| Function |Description |
-------------------------
| `plugin(id, version, channel, configure)` |Adds a plugin dependency. The channel and configuration block are optional. Supply the ID, version, and channel consistently as strings or providers of strings. |
| `plugin(notation, configure)` |Adds a plugin dependency using `pluginId:version` or `pluginId:version@channel`, as a string or provider. The configuration block is optional. |
| `plugins(notations)` |Adds dependencies on plugins for a custom IntelliJ Platform using a string notation:`pluginId:version` or `pluginId:version@channel`   |
| `compatiblePlugin(id)` |Adds a dependency on a plugin in a version compatible with the custom IntelliJ Platform. |
| `compatiblePlugins(ids)` |Adds dependencies on plugins in versions compatible with the custom IntelliJ Platform. |
| `bundledPlugin(id)` |Adds a dependency on a bundled IntelliJ Platform plugin from the custom target IDE. |
| `bundledPlugins(ids)` |Adds dependencies on bundled IntelliJ Platform plugins from the custom target IDE. |
| `bundledModule(id)` |Adds a dependency on a bundled IntelliJ Platform module or module alias from the custom target IDE. |
| `bundledModules(ids)` |Adds dependencies on bundled IntelliJ Platform modules or module aliases from the custom target IDE. |
| `disablePlugin(id)` |Disables the specific plugin with its ID. |
| `disablePlugins(ids)` |Disables specific plugins with the list of their IDs. |
| `localPlugin(path)` |Adds a dependency on a local IntelliJ Platform plugin. Accepts path or a dependency on another module. |
| `robotServerPlugin(version)` |Adds a Robot Server Plugin dependency. Accepts a string or provider; defaults to the latest version. |

For a non-default Marketplace channel, include `@` in the channel: `plugin("pluginId", "1.0", "@eap")` or `plugin("pluginId:1.0@eap")`.
In the three-argument overload, a bare `"eap"` is interpreted as a Maven group, not as the Marketplace channel.

`plugins()`, `compatiblePlugins()`, `bundledPlugins()`, `bundledModules()`, and `disablePlugins()` accept vararg strings, a `List<String>`, or a `Provider<List<String>>`.
The singular `compatiblePlugin()`, `bundledPlugin()`, `bundledModule()`, and `disablePlugin()` methods also accept `Provider<String>` arguments.
`localPlugin()` accepts a `String`, `File`, `Directory`, a provider of a local path, or a `ProjectDependency`.

#### Bundled Library Exclusions

The optional `plugin()` configuration block exposes [IntelliJPlatformPluginConfiguration](https://github.com/JetBrains/intellij-platform-gradle-plugin/tree/2.20.1/src/main/kotlin/org/jetbrains/intellij/platform/gradle/extensions/IntelliJPlatformPluginConfiguration.kt):

| Function |Description |
-------------------------
| `excludeBundledLibrary(pattern)` |Excludes files matching one Gradle Ant-style pattern. |
| `excludeBundledLibraries(patterns)` |Excludes files matching any of the supplied vararg patterns. |

Patterns are relative to the dependency plugin's `lib/` and `lib/modules/` directories.
Matching files are excluded from project classpaths and sandbox installations.
Patterns declared for the same plugin ID are combined build-wide, rather than being isolated to this testing entry.
To configure exclusions for several plugins, use separate `plugin()` calls; the plural `plugins()` helper does not accept a configuration block.
With Groovy, the ID/version overload requires an explicit channel argument when supplying a configuration closure; use `''` for the default channel.

Note: Something missing?

If a topic is not covered in the above sections,
let us know via the Feedback widget displayed on the right,
or [other channels](getting-help.html#problems-with-the-guide).

Be specific about the topics and reasons for adding them and leave your email in case we need
more details. Thanks for your feedback!


# Migrating from Gradle IntelliJ Plugin (1.x)

## Plugin Name Change

As the 2.x branch brings significant breaking changes to the plugin, the name was changed from Gradle IntelliJ Plugin to
IntelliJ Platform Gradle Plugin as the old one was confused with the bundled Gradle support plugin in the IDE.

The plugin is published to the Gradle Plugin Portal with a new name as a new entry, and the old one is marked as deprecated.

## Minimum Gradle and Java Versions

The minimum required Gradle version is now 9.0.0 running on Java 17 or later.
The target IntelliJ Platform must be 2023.3 or later and may require a newer Java runtime than the JVM running Gradle.
See [Requirements](tools-intellij-platform-gradle-plugin.html#requirements).

## Plugin ID Change

Plugin ID has changed from `org.jetbrains.intellij` to `org.jetbrains.intellij.platform`.
To apply it, use:

```KOTLIN
plugins {
  id("org.jetbrains.intellij.platform") version "2.20.1"
}
```

## Migration Plugin

Early 2.x releases introduced a dedicated migration plugin to ease the transition from Gradle IntelliJ Plugin 1.x.

After applying the [Plugin ID Change](#plugin-id-change), Gradle will fail to process the `build.gradle.kts` file as the old [intellij {} Extension](#intellij-extension) doesn't exist anymore.

Note:

The `org.jetbrains.intellij.platform.migration` plugin was removed in IntelliJ Platform Gradle Plugin `2.12.0`.
Use this migration guide as a manual checklist and apply only `org.jetbrains.intellij.platform`.

## 

`intellij {}` Extension

The `intellij {}` extension is no longer available and was replaced with `intellijPlatform {}`.
Note that the available properties differ, see [IntelliJ Platform Extension](tools-intellij-platform-gradle-plugin-extension.html) for details.

### 

`intellij.pluginName`

Use: [intellijPlatform.pluginConfiguration.name](tools-intellij-platform-gradle-plugin-extension.html#intellijPlatform-pluginConfiguration-name):

```KOTLIN
intellijPlatform {
  pluginConfiguration {
    name = ...
  }
}
```

### 

`intellij.type`, `intellij.version`

Define the IntelliJ Platform dependency in `dependencies{}` block:

```KOTLIN
repositories {
  mavenCentral()
  intellijPlatform {
    defaultRepositories()
  }
}

dependencies {
  intellijPlatform {
    create(type, version)
  }
}
```

See: [Dependencies Extension](tools-intellij-platform-gradle-plugin-dependencies-extension.html)

### 

`intellij.plugins`

The `intellij.plugins` property is no longer available.

Note:

Bundled plugins are now defined separately from plugins of other sources (like JetBrains Marketplace).

Define dependencies on plugins or bundled plugins in `dependencies {}` block instead:

Example:

Setting up dependencies on comma-separated plugins listed in `platformPlugins` and `platformBundledPlugins` properties from `gradle.properties`.

```KOTLIN
repositories {
  mavenCentral()
  intellijPlatform {
    defaultRepositories()
  }
}

dependencies {
  intellijPlatform {
    plugins(providers.gradleProperty("platformPlugins").map { it.split(',') })
    bundledPlugins(providers.gradleProperty("platformBundledPlugins").map { it.split(',') })
  }
}
```

See:

* [Plugins](tools-intellij-platform-gradle-plugin-dependencies-extension.html#plugins)

* [Dependency on bundled plugin is not resolved after migrating from 1.x](tools-intellij-platform-gradle-plugin-faq.html#migrateToPluginId)

Tip: localPlatformArtifacts() and defaultRepositories()

Note that unless using recommended default [defaultRepositories()](tools-intellij-platform-gradle-plugin-repositories-extension.html#default-repositories),
the [localPlatformArtifacts()](tools-intellij-platform-gradle-plugin-repositories-extension.html#additional-repositories) entry needs to be added to the `repositories {}` block explicitly to use local dependencies (bundled plugins, local IDE, custom plugin repositories, etc.).

### 

`intellij.localPath`

Define dependencies on local IDE instance in `dependencies {}` block:

```KOTLIN
repositories {
  mavenCentral()
  intellijPlatform {
    defaultRepositories()
  }
}

dependencies {
  intellijPlatform {
    local(localPath)
  }
}
```

See: [Custom Target Platforms](tools-intellij-platform-gradle-plugin-dependencies-extension.html#custom-target-platforms)

Tip: localPlatformArtifacts() and defaultRepositories()

Note that unless using recommended default [defaultRepositories()](tools-intellij-platform-gradle-plugin-repositories-extension.html#default-repositories),
the [localPlatformArtifacts()](tools-intellij-platform-gradle-plugin-repositories-extension.html#additional-repositories) entry needs to be added to the `repositories {}` block explicitly to use local dependencies (bundled plugins, local IDE, custom plugin repositories, etc.).

### 

`intellij.updateSinceUntilBuild`, `intellij.sameSinceUntilBuild`

The since/until properties in the `plugin.xml` file are now managed by the [intellijPlatform](tools-intellij-platform-gradle-plugin-extension.html) extension.

### 

`intellij.intellijRepository`, `intellij.pluginsRepositories`, `intellij.jreRepository`

Use the `repositories {}` block to manage repositories instead.

See: [Repositories Extension](tools-intellij-platform-gradle-plugin-repositories-extension.html)

### 

`intellij.sandboxDir`

Use the [intellijPlatform.sandboxContainer](tools-intellij-platform-gradle-plugin-extension.html#intellijPlatform-sandboxContainer).

### 

`intellij.downloadSources`

Downloading and attaching sources is managed by the Plugin DevKit plugin.
See [Attaching Sources in the IDE](tools-intellij-platform-gradle-plugin.html#attaching-sources-in-the-ide) and the [downloadSources](tools-intellij-platform-gradle-plugin-gradle-properties.html#downloadSources) Gradle property.

### 

`intellij.ideaDependency`

Access the [ProductInfo](tools-intellij-platform-gradle-plugin-types.html#ProductInfo) object using the [intellijPlatform.productInfo](tools-intellij-platform-gradle-plugin-extension.html#intellijPlatform-productInfo) property.

## Tasks

The verification task names changed meaning between 1.x and 2.x:

| Gradle IntelliJ Plugin 1.x task |IntelliJ Platform Gradle Plugin 2.x task |
-----------------------------------------------------------------------------
| `runPluginVerifier` |[verifyPlugin](tools-intellij-platform-gradle-plugin-tasks.html#verifyPlugin), which runs the IntelliJ Plugin Verifier |
| `verifyPlugin` |[verifyPluginStructure](tools-intellij-platform-gradle-plugin-tasks.html#verifyPluginStructure), which validates the archive and descriptors |
| `verifyPluginConfiguration` |[verifyPluginProjectConfiguration](tools-intellij-platform-gradle-plugin-tasks.html#verifyPluginProjectConfiguration), which checks the build configuration |

### Running Tests

For JVM plugin tests, declare the required [test framework dependencies](tools-intellij-platform-gradle-plugin-dependencies-extension.html#testing).
The Starter-based [testUi](tools-intellij-platform-gradle-plugin-tasks.html#testIdeUi) task supplies its framework dependencies automatically.

### 

`downloadRobotServerPlugin`

The Robot Server Plugin can now be downloaded using `plugins { robotServerPlugin() }` dependency helper when declaring a custom task.

### 

`runIdeForUiTests`

The `runIdeForUiTests` task is obsolete and should be replaced with an explicit declaration.

The task running IDE with the Robot Server Plugin should be declared now as a custom `runIde` task with plugin loaded:

Kotlin:

```KOTLIN
val runIdeForUiTests by intellijPlatformTesting.runIde.registering {
  task {
    jvmArgumentProviders += CommandLineArgumentProvider {
      listOf(
        "-Drobot-server.port=8082",
        "-Dide.mac.message.dialogs.as.sheets=false",
        "-Djb.privacy.policy.text=<!--999.999-->",
        "-Djb.consents.confirmation.enabled=false",
      )
    }
  }

  plugins {
    robotServerPlugin()
  }
}
```

Groovy:

```GROOVY
intellijPlatformTesting.runIde {
  runIdeForUiTests {
    task {
      jvmArgumentProviders.add({
        [
          '-Drobot-server.port=8082',
          '-Dide.mac.message.dialogs.as.sheets=false',
          '-Djb.privacy.policy.text=<!--999.999-->',
          '-Djb.consents.confirmation.enabled=false',
        ]
      } as CommandLineArgumentProvider)
    }

    plugins {
      robotServerPlugin()
    }
  }
}
```

### 

`runPluginVerifier`

The task for running the IntelliJ Plugin Verifier is now called [verifyPlugin](tools-intellij-platform-gradle-plugin-tasks.html#verifyPlugin).

Use [intellijPlatform.pluginVerification](tools-intellij-platform-gradle-plugin-extension.html#intellijPlatform-pluginVerification) extension to configure it.

### 

`setupDependencies`

To make the IntelliJ SDK dependency available in the IDE, the `setupDependencies` task was provided by Gradle IntelliJ Plugin 1.x.
This task is no longer required, but when switching from 1.x, Gradle may still want to execute it in the afterSync phase.

Warning: Task 'setupDependencies' not found

Due to the presence of the `setupDependencies` task in the Tasks Activation, the IDE may fail with the following exception if the task is not present:

```
Task 'setupDependencies' not found in root project 'projectName'.
```

To fix this problem, remove any references to `setupDependencies` task from the project.

To completely drop this approach, it is mandatory to remove its reference manually in the IDE.

Procedure: Removing 'setupDependencies' Task

Alternatively, edit the `.idea/workspace.xml` file and remove the `setupDependencies` entry.

Warning:

The `setupDependencies` task has been removed in IntelliJ Platform Gradle Plugin 2.19.0.

## Other

### Unresolved 'idea-ext' Plugin

Add an explicit dependency on [the plugin](https://github.com/JetBrains/gradle-idea-ext-plugin) in `build.gradle.kts`:

Kotlin:

```KOTLIN
plugins {
  id("org.jetbrains.gradle.plugin.idea-ext") version "1.1.9"
}
```

Groovy:

```GROOVY
plugins {
  id 'org.jetbrains.gradle.plugin.idea-ext' version '1.1.9'
}
```

## Upgrading Within 2.x

The current reference describes the latest released 2.x APIs.
When upgrading an older 2.x build, check the following compatibility and configuration changes as well as the [release notes](https://github.com/JetBrains/intellij-platform-gradle-plugin/releases).

### Minimum Versions

The minimum supported versions changed at these releases:

| Gradle plugin version |Minimum Gradle |Minimum target IntelliJ Platform |
---------------------------------------------------------------------------
| `2.0.0` |`8.2` |`2022.3` |
| `2.2.0` |`8.5` |`2022.3` |
| `2.7.1` |`8.6` |`2022.3` |
| `2.10.0` |`8.13` |`2022.3` |
| `2.12.0` |`9.0.0` |`2022.3` |
| `2.14.0` |`9.0.0` |`2023.3` |

The JVM running Gradle and the target IDE's required Java version are separate requirements.
See [JetBrains Runtime (JBR)](tools-intellij-platform-gradle-plugin-jetbrains-runtime.html).

### Dependency and Cache Configuration

#### Module Packaging

`pluginModule(project(...))` packages a separate JAR under `lib/modules/` in the plugin distribution.
To merge a module into the main plugin JAR, use `pluginComposedModule(project(...))` instead.

#### Project Cache Root

[intellijPlatform.caching.path](tools-intellij-platform-gradle-plugin-extension.html#intellijPlatform-caching-path) is read-only.
Configure the project cache root through [org.jetbrains.intellij.platform.intellijPlatformCache](tools-intellij-platform-gradle-plugin-gradle-properties.html#intellijPlatformCache), not by assigning to `caching.path`.

#### Removed Dependency APIs

Deprecated positional `useInstaller` and `productMode` arguments were removed from dependency helpers.
Set them in the configuration block instead:

Kotlin:

```KOTLIN
dependencies {
  intellijPlatform {
    intellijIdea("2026.3") {
      useInstaller = false
    }
  }
}
```

Groovy:

```GROOVY
dependencies {
  intellijPlatform {
    intellijIdea('2026.3') {
      useInstaller = false
    }
  }
}
```

Other deprecated APIs removed in `2.12.0` include:

| Removed API |Replacement |
----------------------------
| `intellijPlatform.cachePath` |Read-only `intellijPlatform.caching.path`; configure the root with the Gradle property above |
| Dependency configuration `useCustomCache` |`useCache` |
| `instrumentationTools()` |Automatic compiler dependency; use `javaCompiler(version)` to override it |
| `intellijPlatform.verifyPlugin` |`intellijPlatform.pluginVerification` |
| `pluginVerification.ides.ide()` / `ides()` |`create()` or `select()` |
| `aqua()` / `writerside()` |Discontinued target products; the dependency helpers are no longer available |

The `org.jetbrains.intellij.platform.migration` plugin and its legacy stub task classes, including `RunPluginVerifierTask`, were also removed in `2.12.0`.

### Changed Defaults

#### Upper Compatibility Bound

`ideaVersion.untilBuild` has no default.
Explicitly configured values are still written to `plugin.xml`.

#### Minimum Compatible Build

`sinceBuild` defaults to the target IDE's major build number, such as `243`, rather than a major/minor pair.
Explicitly configured values are still written to `plugin.xml`.

#### Sandbox Container

The default sandbox container is `.intellijPlatform/sandbox/`, outside the build directory.
Use [cleanSandbox](tools-intellij-platform-gradle-plugin-tasks.html#cleanSandbox), not `clean`, to remove these persistent sandboxes.

#### Per-Project Sandbox Paths

Sandbox paths also contain the project name.

#### Toolchain and Verification

* The Java toolchain language version follows the target platform unless overridden, and recommended verifier IDEs are selected when no explicit targets are configured. Signing and publishing credentials default to `CERTIFICATE_CHAIN`, `PRIVATE_KEY`, `PRIVATE_KEY_PASSWORD`, and `PUBLISH_TOKEN` environment variables.

#### Verifier Failure Levels

The default verifier failure levels also include internal and override-only API usages.

#### Product Release Metadata

Product release metadata uses JSON; custom Android Studio release mirrors must no longer serve XML.
The `productsReleasesJetBrainsIdesUrl` property was removed in favor of [productsReleasesCdnBuildsUrl](tools-intellij-platform-gradle-plugin-gradle-properties.html#productsReleasesCdnBuildsUrl).

#### Sandbox Runtime Dependencies

Kotlin Standard Library and coroutines dependencies are excluded from sandbox runtime classpaths by default.
The Settings plugin also defaults `kotlin.stdlib.default.dependency` to `false` unless explicitly configured.

### Task Configuration Changes

#### Split Mode

[pluginInstallationTarget](tools-intellij-platform-gradle-plugin-extension.html#intellijPlatform-pluginInstallationTarget) replaces `splitModeTarget`, which remains as a deprecated compatibility alias.
The dedicated [runIdeBackend](tools-intellij-platform-gradle-plugin-tasks.html#runIdeBackend) and [runIdeFrontend](tools-intellij-platform-gradle-plugin-tasks.html#runIdeFrontend) tasks can launch the two processes separately.

#### Distribution Archives and Setup

* In `2.19.0`, `PublishPluginTask.archiveFile` was replaced with [archiveFiles](tools-intellij-platform-gradle-plugin-tasks.html#publishPlugin-archiveFiles) to support multiple native distributions. Native variant archives are not signed automatically before publishing.

* The no-op `setupDependencies` task was removed in `2.19.0`; remove old IDE task-activation references as described [above](#setupdependencies).

#### Plugin Verifier Runtime

Plugin Verifier uses each IDE's bundled runtime by default.
Set [pluginVerification.useBundledRuntime](tools-intellij-platform-gradle-plugin-extension.html#intellijPlatform-pluginVerification-useBundledRuntime) to `false` to use the build runtime instead.
An explicit assignment to the [verifyPlugin.useBundledRuntime](tools-intellij-platform-gradle-plugin-tasks.html#verifyPlugin-useBundledRuntime) task property takes precedence over the extension value.

#### UI Tests and Bundled-Plugin Classpaths

* The preconfigured Starter UI task is named [testUi](tools-intellij-platform-gradle-plugin-tasks.html#testIdeUi) and uses `src/testUi`. The custom-task container remains `intellijPlatformTesting.testIdeUi`.

* In `2.20.0`, `testIdeBundledPluginsClasspathEnabled` was removed; bundled plugins are always considered for test classpaths. Use [testIdeBundledPluginsClasspathExcludes](tools-intellij-platform-gradle-plugin-gradle-properties.html#testIdeBundledPluginsClasspathExcludes) for optional exclusions. Required and explicitly declared plugin dependencies are retained.

### Compiled Integrations

`org.jetbrains.intellij.platform.gradle.extensions.IntelliJPlatformTestingExtension.CommonParameters.getBuildDependencies()` now returns the public Gradle `org.gradle.api.tasks.TaskDependency`.
It previously returned the internal `org.gradle.api.internal.tasks.DefaultTaskDependency`.
The former concrete-return JVM method signature was removed.
Recompile convention plugins and other compiled integrations linked to that signature to avoid `NoSuchMethodError`.
Migrate source code that uses `DefaultTaskDependency`-specific methods to public Gradle APIs.
Ordinary build scripts that only use the testing DSL are not generally affected.


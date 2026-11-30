# Task Awares

Tip: FAQ

See [IntelliJ Platform Gradle Plugin – FAQ](tools-intellij-platform-gradle-plugin-faq.html) and [Migrating from Gradle IntelliJ Plugin (1.x)](tools-intellij-platform-gradle-plugin-migration.html).

Task Awares are interfaces that add IntelliJ Platform capabilities and conventions to Gradle tasks.
They extend the [IntelliJPlatformAware](#IntelliJPlatformAware) marker and can be used with standard Gradle task registration when the IntelliJ Platform Gradle Plugin is applied.
Implementing an interface does not execute its associated tools; dependencies and conventions depend on the capability.
In particular, sandbox consumers must be associated with a producer using [applySandboxFrom()](#SandboxAware-applySandboxFrom).

IntelliJ Platform Gradle Plugin supports creating custom tasks which can use `*Aware` interfaces.
Example:

Kotlin:

```KOTLIN
import org.jetbrains.intellij.platform.gradle.tasks.aware.PluginAware
import org.jetbrains.intellij.platform.gradle.tasks.aware.parse

abstract class RetrievePluginNameTask : DefaultTask(), PluginAware {
    @TaskAction
    fun retrievePluginName() {
        pluginXml.parse { name }.orNull?.let(::println)
    }
}

tasks.register<RetrievePluginNameTask>("retrievePluginName")
```

Groovy:

```GROOVY
import org.jetbrains.intellij.platform.gradle.tasks.aware.PluginAware
import org.jetbrains.intellij.platform.gradle.tasks.aware.PluginAwareKt

abstract class RetrievePluginNameTask extends DefaultTask implements PluginAware {
  @TaskAction
  void retrievePluginName() {
    if (pluginXml.present) {
      println(PluginAwareKt.parse(pluginXml.get()) { bean -> bean.name })
    }
  }
}

tasks.register('retrievePluginName', RetrievePluginNameTask)
```

## 

`AutoReloadAware`

<tldr>
Inherited by: [RunnableIdeAware](#RunnableIdeAware)

Sources: [AutoReloadAware](https://github.com/JetBrains/intellij-platform-gradle-plugin/tree/2.20.1/src/main/kotlin/org/jetbrains/intellij/platform/gradle/tasks/aware/AutoReloadAware.kt)
</tldr>

Provides the possibility to auto-reload plugin when run in the IDE.

### 

`autoReload`

Enables auto-reload of dynamic plugins.
Dynamic plugin will be reloaded automatically when its content is modified.

This allows a much faster development cycle by avoiding a full restart of the development instance after code changes.

Type
: `Property<Boolean>`

Default value
: [intellijPlatform.autoReload](tools-intellij-platform-gradle-plugin-extension.html#intellijPlatform-autoReload)

## 

`ComposeHotReloadAware`

<tldr>
Depends on: [initializeIntelliJPlatformPlugin](tools-intellij-platform-gradle-plugin-tasks.html#initializeIntelliJPlatformPlugin) in non-module projects

Inherited by: [runIde](tools-intellij-platform-gradle-plugin-tasks.html#runIde), [runIdeBackend](tools-intellij-platform-gradle-plugin-tasks.html#runIdeBackend), [runIdeFrontend](tools-intellij-platform-gradle-plugin-tasks.html#runIdeFrontend), [runIdeSplitMode](tools-intellij-platform-gradle-plugin-tasks.html#runIdeSplitMode)

Sources: [ComposeHotReloadAware](https://github.com/JetBrains/intellij-platform-gradle-plugin/tree/2.20.1/src/main/kotlin/org/jetbrains/intellij/platform/gradle/tasks/aware/ComposeHotReloadAware.kt)
</tldr>

Provides the path to the Java Agent file for the Compose Hot Reload agent required to enable hot reloading of Compose UIs.

### 

`composeHotReload`

Enables auto-reload of Compose UIs after code changes for the task.
The agent is not attached to split-mode frontend processes, even when this property is enabled.

Type
: `Property<Boolean>`

Default value
: `false`

Command-line option
: `--compose-hot-reload`

### 

`composeHotReloadAgentConfiguration`

Holds Compose Hot Reload agent JAR dependency configuration.
When hot reload is enabled, this collection must resolve to exactly one agent JAR.
The launch adds `-XX:+AllowEnhancedClassRedefinition` and `-javaagent:<agent path>`; the selected runtime must support enhanced class redefinition.

Type
: `ConfigurableFileCollection`

## 

`CoroutinesJavaAgentAware`

<tldr>
Depends on: [initializeIntelliJPlatformPlugin](tools-intellij-platform-gradle-plugin-tasks.html#initializeIntelliJPlatformPlugin) in non-module projects

Inherited by: [RunnableIdeAware](#RunnableIdeAware), [TestableAware](#TestableAware)

Sources: [CoroutinesJavaAgentAware](https://github.com/JetBrains/intellij-platform-gradle-plugin/tree/2.20.1/src/main/kotlin/org/jetbrains/intellij/platform/gradle/tasks/aware/CoroutinesJavaAgentAware.kt)
</tldr>

Provides the path to the Java Agent file for the Coroutines library required to enable coroutines debugging.

### 

`coroutinesJavaAgentFile`

The path to the coroutines Java Agent file.

Type
: `RegularFileProperty`

Default value
: Resolved automatically and stored under [intellijPlatform.caching.path](tools-intellij-platform-gradle-plugin-extension.html#intellijPlatform-caching-path)

## 

`IntelliJPlatformAware`

<tldr>
Sources: [IntelliJPlatformAware](https://github.com/JetBrains/intellij-platform-gradle-plugin/tree/2.20.1/src/main/kotlin/org/jetbrains/intellij/platform/gradle/tasks/aware/IntelliJPlatformAware.kt)
</tldr>

Marker for tasks requiring IntelliJ Platform Gradle Plugin preconfiguration.
It declares no properties or methods.
The capability interfaces on this page extend it directly or transitively; [SandboxStructure](#SandboxStructure) alone does not.

## 

`IntelliJPlatformVersionAware`

<tldr>
Inherited by: [RuntimeAware](#RuntimeAware), [CoroutinesJavaAgentAware](#CoroutinesJavaAgentAware), [SplitModeAware](#SplitModeAware), [patchPluginXml](tools-intellij-platform-gradle-plugin-tasks.html#patchPluginXml), [prepareSandbox](tools-intellij-platform-gradle-plugin-tasks.html#prepareSandbox), [printBundledModules](tools-intellij-platform-gradle-plugin-tasks.html#printBundledModules), [printBundledPlugins](tools-intellij-platform-gradle-plugin-tasks.html#printBundledPlugins), [dumpBundledModules](tools-intellij-platform-gradle-plugin-tasks.html#dumpBundledModules), [dumpBundledPlugins](tools-intellij-platform-gradle-plugin-tasks.html#dumpBundledPlugins), [intellijPlatformDoctor](tools-intellij-platform-gradle-plugin-tasks.html#intellijPlatformDoctor), [intellijPlatformSdk](tools-intellij-platform-gradle-plugin-tasks.html#intellijPlatformSdk)

Sources: [IntelliJPlatformVersionAware](https://github.com/JetBrains/intellij-platform-gradle-plugin/tree/2.20.1/src/main/kotlin/org/jetbrains/intellij/platform/gradle/tasks/aware/IntelliJPlatformVersionAware.kt)
</tldr>

Provides a task with the possibility of accessing information about the IntelliJ Platform currently used in the project.

The [intelliJPlatformConfiguration](#IntelliJPlatformVersionAware-intelliJPlatformConfiguration) input property receives the task's IntelliJ Platform dependency files.
Resolving them provides details such as [ProductInfo](tools-intellij-platform-gradle-plugin-types.html#ProductInfo) and the IntelliJ Platform directory.

It is required to have a dependency on the IntelliJ Platform added to the project with helpers available in [Dependencies Extension](tools-intellij-platform-gradle-plugin-dependencies-extension.html).

### 

`intelliJPlatformConfiguration`

Holds the selected IntelliJ Platform dependency files.

It should not be directly accessed.

Type
: `ConfigurableFileCollection`

### 

`intelliJPlatformPluginConfiguration`

Holds the task's optional IntelliJ Platform plugin dependency files.
It should not be directly accessed.

Type
: `ConfigurableFileCollection`

### 

`intelliJPlatformTestRuntimeFixClasspathConfiguration`

Holds the `intellijPlatformTestRuntimeFixClasspath` configuration with the custom IntelliJ Platform core dependency required for running tests.
It is populated during [TestableAware](#TestableAware) preconfiguration, not for every platform-aware task.
It should not be directly accessed.

Type
: `ConfigurableFileCollection`

### 

`platformPath`

Provides a direct path to the IntelliJ Platform dependency artifact.

Access
: Read-only

Type
: `Path`

### 

`productInfo`

Provides information about the IntelliJ Platform product.

The information is retrieved from the `product-info.json` file in the IntelliJ Platform directory.

Access
: Read-only

Type
: [ProductInfo](tools-intellij-platform-gradle-plugin-types.html#ProductInfo)

### 

`validateIntelliJPlatformVersion()`

Validates that the resolved IntelliJ Platform is supported by checking against the minimal supported IntelliJ Platform version.

Invokes [ProductInfo.validateSupportedVersion()](tools-intellij-platform-gradle-plugin-types.html#ProductInfo-validateSupportedVersion).

Throws
: `IllegalArgumentException`

## 

`JavaCompilerAware`

<tldr>
Inherited by: [instrumentCode](tools-intellij-platform-gradle-plugin-tasks.html#instrumentCode), [instrumentTestCode](tools-intellij-platform-gradle-plugin-tasks.html#instrumentTestCode)

Sources: [JavaCompilerAware](https://github.com/JetBrains/intellij-platform-gradle-plugin/tree/2.20.1/src/main/kotlin/org/jetbrains/intellij/platform/gradle/tasks/aware/JavaCompilerAware.kt)
</tldr>

Provides the dependency on Java Compiler required for the [code instrumentation](tools-intellij-platform-gradle-plugin-tasks.html#instrumentCode) to properly configure Ant tasks provided by the IntelliJ Platform.

### 

`javaCompilerConfiguration`

Holds the `intellijPlatformJavaCompiler` configuration with the Java Compiler dependency added.

Type
: `ConfigurableFileCollection`

## 

`KotlinMetadataAware`

<tldr>
Inherited by: [generateManifest](tools-intellij-platform-gradle-plugin-tasks.html#generateManifest), [verifyPluginProjectConfiguration](tools-intellij-platform-gradle-plugin-tasks.html#verifyPluginProjectConfiguration), [intellijPlatformDoctor](tools-intellij-platform-gradle-plugin-tasks.html#intellijPlatformDoctor)

Sources: [KotlinMetadataAware](https://github.com/JetBrains/intellij-platform-gradle-plugin/tree/2.20.1/src/main/kotlin/org/jetbrains/intellij/platform/gradle/tasks/aware/KotlinMetadataAware.kt)
</tldr>

Provides access to Kotlin-specific metadata from the Kotlin Gradle Plugin and the `compileKotlin` task.
For Kotlin Gradle Plugin 1.8.0 and later, compilation options are read from `compilerOptions`; older versions use `kotlinOptions`.
Optional metadata properties can be unset; their types do not have nullable type parameters.

### 

`kotlinPluginAvailable`

Indicates that the Kotlin Gradle Plugin is loaded and available.

Type
: `Property<Boolean>`

Default value
: `false`

### 

`kotlinxCoroutinesLibraryPresent`

Indicates whether the resolved composed-JAR dependency graph contains an `org.jetbrains.kotlinx` component whose module name starts with `kotlinx-coroutines`.
This includes transitive dependencies.

Type
: `Property<Boolean>`

Default value
: Detected from the composed-JAR dependency graph

### 

`kotlinApiVersion`

The `apiVersion` value of the Kotlin compilation options.

Type
: `Property<String>`

Default value
: The configured compilation option, if available

### 

`kotlinLanguageVersion`

The `languageVersion` value of the Kotlin compilation options.

Type
: `Property<String>`

Default value
: The configured compilation option, if available

### 

`kotlinVersion`

The version of Kotlin used in the project.

Type
: `Property<String>`

Default value
: `kotlin.coreLibrariesVersion` when the Kotlin Gradle Plugin is applied

### 

`kotlinJvmTarget`

The `jvmTarget` value of the Kotlin compilation options.

Type
: `Property<String>`

Default value
: The configured compilation option, if available

### 

`kotlinStdlibDefaultDependency`

`kotlin.stdlib.default.dependency` property value defined in the `gradle.properties` file.

Type
: `Property<Boolean>`

Default value
: The Gradle property value, if specified and the Kotlin Gradle Plugin is applied

## 

`ModuleAware`

<tldr>
Inherited by: [PluginAware](#PluginAware), [composedJar](tools-intellij-platform-gradle-plugin-tasks.html#composedJar), [initializeIntelliJPlatformPlugin](tools-intellij-platform-gradle-plugin-tasks.html#initializeIntelliJPlatformPlugin)

Sources: [ModuleAware](https://github.com/JetBrains/intellij-platform-gradle-plugin/tree/2.20.1/src/main/kotlin/org/jetbrains/intellij/platform/gradle/tasks/aware/ModuleAware.kt)
</tldr>

Provides information about whether the current task is executed in an IntelliJ Platform plugin module context.

### 

`module`

Indicates if the current project represents an IntelliJ Platform plugin module.

Type
: `Property<Boolean>`

Default value
: `PluginManager.isModule`

Notes:

* The IntelliJ Platform Gradle Plugin wires this property automatically for tasks implementing ModuleAware during task preconfiguration.

* This value is typically not set manually; consume it in the task to branch logic.

## 

`PluginAware`

<tldr>
Depends on: [patchPluginXml](tools-intellij-platform-gradle-plugin-tasks.html#patchPluginXml) for non-module projects

Inherited by: [RunnableIdeAware](#RunnableIdeAware), [prepareJarSearchableOptions](tools-intellij-platform-gradle-plugin-tasks.html#prepareJarSearchableOptions), [verifyPluginProjectConfiguration](tools-intellij-platform-gradle-plugin-tasks.html#verifyPluginProjectConfiguration), [intellijPlatformDoctor](tools-intellij-platform-gradle-plugin-tasks.html#intellijPlatformDoctor)

Sources: [PluginAware](https://github.com/JetBrains/intellij-platform-gradle-plugin/tree/2.20.1/src/main/kotlin/org/jetbrains/intellij/platform/gradle/tasks/aware/PluginAware.kt)
</tldr>

Provides information about the currently built plugin.

It resolves and parses the final `plugin.xml` descriptor file, making its details easily accessible.

### 

`pluginXml`

Holds the path to the patched `plugin.xml` file.
The convention is unset for module projects, so consumers must handle an absent descriptor.

Type
: `RegularFileProperty`

Default value
: [patchPluginXml.outputFile](tools-intellij-platform-gradle-plugin-tasks.html#patchPluginXml-outputFile) for non-module projects

### 

`parse {}`

Kotlin extension functions provide access to the parsed [PluginBean](tools-intellij-platform-gradle-plugin-types.html#PluginBean).
The `Path` and `RegularFile` overloads return the block's result directly; the `Provider<RegularFile>` overload returns a mapped `Provider<T>`.
Import `org.jetbrains.intellij.platform.gradle.tasks.aware.parse` in Kotlin.
Groovy can call the generated static methods on `PluginAwareKt` with an explicit bean parameter.

For example, inside a task action with a present [pluginXml](#PluginAware-pluginXml):

Kotlin:

```KOTLIN
val name = pluginXml.parse { name }.get()
println("Plugin Name: $name")
```

Groovy:

```GROOVY
import org.jetbrains.intellij.platform.gradle.tasks.aware.PluginAwareKt

def name = PluginAwareKt.parse(pluginXml.get()) { bean -> bean.name }
println("Plugin Name: $name")
```

## 

`PluginInstallationTargetAware`

<tldr>
Inherited by: [prepareSandbox](tools-intellij-platform-gradle-plugin-tasks.html#prepareSandbox), [prepareTestSandbox](tools-intellij-platform-gradle-plugin-tasks.html#prepareTestSandbox), [prepareTestIdePerformanceSandbox](tools-intellij-platform-gradle-plugin-tasks.html#prepareTestIdePerformanceSandbox), [runIde](tools-intellij-platform-gradle-plugin-tasks.html#runIde), [runIdeBackend](tools-intellij-platform-gradle-plugin-tasks.html#runIdeBackend), [runIdeFrontend](tools-intellij-platform-gradle-plugin-tasks.html#runIdeFrontend), [runIdeSplitMode](tools-intellij-platform-gradle-plugin-tasks.html#runIdeSplitMode)

Sources: [PluginInstallationTargetAware](https://github.com/JetBrains/intellij-platform-gradle-plugin/tree/2.20.1/src/main/kotlin/org/jetbrains/intellij/platform/gradle/tasks/aware/PluginInstallationTargetAware.kt)
</tldr>

Provides the plugin installation-target property used by sandbox producers and split-mode launch tasks.

### 

`pluginInstallationTarget`

Specifies in which part of the product the developed plugin should be installed when running in Split Mode.
The values are `BACKEND`, `FRONTEND`, and `BOTH`.
`BOTH` uses a shared plugin directory for the two processes rather than making two copies.

Sandbox producers normally obtain the convention from [intellijPlatform.pluginInstallationTarget](tools-intellij-platform-gradle-plugin-extension.html#intellijPlatform-pluginInstallationTarget).
The producers for [runIdeBackend](tools-intellij-platform-gradle-plugin-tasks.html#runIdeBackend) and [runIdeFrontend](tools-intellij-platform-gradle-plugin-tasks.html#runIdeFrontend) instead default to `BACKEND` and `FRONTEND`, respectively.
[SandboxAware](#SandboxAware) consumers inherit the convention from their producer through [applySandboxFrom()](#SandboxAware-applySandboxFrom).

Type
: [Property&lt;PluginInstallationTarget&gt;](tools-intellij-platform-gradle-plugin-types.html#SplitModeAware-PluginInstallationTarget)

Default value
: Task-specific convention; the effective fallback is `BACKEND`

## 

`PluginVerifierAware`

<tldr>
Inherited by: [verifyPlugin](tools-intellij-platform-gradle-plugin-tasks.html#verifyPlugin)

Sources: [PluginVerifierAware](https://github.com/JetBrains/intellij-platform-gradle-plugin/tree/2.20.1/src/main/kotlin/org/jetbrains/intellij/platform/gradle/tasks/aware/PluginVerifierAware.kt)
</tldr>

Provides the path to the IntelliJ Plugin Verifier executable.

Supply the CLI through [intellijPlatform.pluginVerifier()](tools-intellij-platform-gradle-plugin-dependencies-extension.html) or [intellijPlatform.pluginVerification.cliPath](tools-intellij-platform-gradle-plugin-extension.html#intellijPlatform-pluginVerification-cliPath).

### 

`pluginVerifierExecutable`

Path to the IntelliJ Plugin Verifier executable.

Type
: `RegularFileProperty`

## 

`ProblemsAware`

<tldr>
Inherited by: [verifyPlugin](tools-intellij-platform-gradle-plugin-tasks.html#verifyPlugin), [verifyPluginProjectConfiguration](tools-intellij-platform-gradle-plugin-tasks.html#verifyPluginProjectConfiguration)

Sources: [ProblemsAware](https://github.com/JetBrains/intellij-platform-gradle-plugin/tree/2.20.1/src/main/kotlin/org/jetbrains/intellij/platform/gradle/tasks/aware/ProblemsAware.kt)
</tldr>

Provides access to Gradle's public `org.gradle.api.problems.Problems` API for structured issue reporting.
This Gradle API is incubating.

### 

`problems`

Provides the injected Gradle Problems API instance used by the task.

Type
: `Problems`

## 

`ProductReleasesServiceAware`

<tldr>
Inherited by: [printProductsReleases](tools-intellij-platform-gradle-plugin-tasks.html#printProductsReleases), [dumpProductsReleases](tools-intellij-platform-gradle-plugin-tasks.html#dumpProductsReleases), [verifyPlugin](tools-intellij-platform-gradle-plugin-tasks.html#verifyPlugin), [intellijPlatformDiscover](tools-intellij-platform-gradle-plugin-tasks.html#intellijPlatformDiscover)

Sources: [ProductReleasesServiceAware](https://github.com/JetBrains/intellij-platform-gradle-plugin/tree/2.20.1/src/main/kotlin/org/jetbrains/intellij/platform/gradle/tasks/aware/ProductReleasesServiceAware.kt)
</tldr>

Provides the shared product-release listing service.
Using this capability does not itself resolve an IDE distribution.

### 

`productReleasesService`

The shared service supplied during task preconfiguration.

Type
: `Property<ProductReleasesService>`

## 

`RunnableIdeAware`

<tldr>
Extends: [AutoReloadAware](#AutoReloadAware), [CoroutinesJavaAgentAware](#CoroutinesJavaAgentAware), [PluginAware](#PluginAware), [RuntimeAware](#RuntimeAware), [SandboxAware](#SandboxAware), `JavaForkOptions`

Inherited by: [buildSearchableOptions](tools-intellij-platform-gradle-plugin-tasks.html#buildSearchableOptions), [runIde](tools-intellij-platform-gradle-plugin-tasks.html#runIde), [runIdeBackend](tools-intellij-platform-gradle-plugin-tasks.html#runIdeBackend), [runIdeFrontend](tools-intellij-platform-gradle-plugin-tasks.html#runIdeFrontend), [runIdeSplitMode](tools-intellij-platform-gradle-plugin-tasks.html#runIdeSplitMode), [testIdePerformance](tools-intellij-platform-gradle-plugin-tasks.html#testIdePerformance)

Sources: [RunnableIdeAware](https://github.com/JetBrains/intellij-platform-gradle-plugin/tree/2.20.1/src/main/kotlin/org/jetbrains/intellij/platform/gradle/tasks/aware/RunnableIdeAware.kt)
</tldr>

The interface which uses a set of various interfaces required for running a guest IDE.
Inherits from:

* [AutoReloadAware](#AutoReloadAware)

* [CoroutinesJavaAgentAware](#CoroutinesJavaAgentAware)

* [PluginAware](#PluginAware)

* [RuntimeAware](#RuntimeAware)

* [SandboxAware](#SandboxAware)

* `JavaForkOptions`

Preconfiguration enables assertions and supplies IDE, sandbox, and required-plugin JVM arguments.
For `JavaExec` tasks, it also sets the IDE main class, bootstrap classpath, and resolved Java launcher.
Explicit `maxHeapSize`, `minHeapSize`, `-Xmx`, and `-Xms` settings override the corresponding distribution VM options.
Split-mode launch profiles use frontend-specific bootstrap and VM options and only require the plugin on its selected installation side.

## 

`RuntimeAware`

<tldr>
Inherited by: [RunnableIdeAware](#RunnableIdeAware), [TestableAware](#TestableAware), [verifyPlugin](tools-intellij-platform-gradle-plugin-tasks.html#verifyPlugin), [verifyPluginProjectConfiguration](tools-intellij-platform-gradle-plugin-tasks.html#verifyPluginProjectConfiguration)

Sources: [RuntimeAware](https://github.com/JetBrains/intellij-platform-gradle-plugin/tree/2.20.1/src/main/kotlin/org/jetbrains/intellij/platform/gradle/tasks/aware/RuntimeAware.kt)
</tldr>

Provides access to the Java Runtime (i.e., JetBrains Runtime) resolved with `JavaRuntimePathResolver`.

### 

`jetbrainsRuntimeConfiguration`

Holds the JetBrains Runtime dependency files.
It should not be directly accessed.

Type
: `ConfigurableFileCollection`

### 

`runtimeDirectory`

Java Runtime parent directory.

Type
: `DirectoryProperty`

### 

`runtimeArchitecture`

An architecture of the Java Runtime currently used for running Gradle.
Initialized from the `os.arch` system property.

Type
: `Property<String>`

### 

`runtimeMetadata`

Metadata obtained by running the Java executable in the resolved [runtimeDirectory](#RuntimeAware-runtimeDirectory).
This describes the selected runtime, not necessarily the JVM running Gradle.

Type
: `MapProperty<String, String>`

### 

`runtimeLauncher`

A custom `JavaLauncher` instance configured with the resolved [runtimeDirectory](#RuntimeAware-runtimeDirectory).

Type
: `Property<JavaLauncher>`

## 

`SandboxStructure`

<tldr>
Inherited by: [SandboxAware](#SandboxAware), [SplitModeAware](#SplitModeAware)

Sources: [SandboxStructure](https://github.com/JetBrains/intellij-platform-gradle-plugin/tree/2.20.1/src/main/kotlin/org/jetbrains/intellij/platform/gradle/tasks/aware/SandboxStructure.kt)
</tldr>

Defines common sandbox directories and flags used by tasks interacting with IDE sandboxes.

### 

`sandboxDirectory`

The directory containing content read and produced by the running IDE.
Sandbox producers conventionally use `[intellijPlatform.sandboxContainer]/[project.name]/[productCode]-[productVersion]`.

Type
: `DirectoryProperty`

### 

`sandboxConfigDirectory`

A configuration directory located within the [sandboxDirectory](#SandboxStructure-sandboxDirectory).

Type
: `DirectoryProperty`

### 

`sandboxPluginsDirectory`

A plugins directory located within the [sandboxDirectory](#SandboxStructure-sandboxDirectory).

Type
: `DirectoryProperty`

### 

`sandboxSystemDirectory`

A system directory located within the [sandboxDirectory](#SandboxStructure-sandboxDirectory).

Type
: `DirectoryProperty`

### 

`sandboxLogDirectory`

A log directory located within the [sandboxDirectory](#SandboxStructure-sandboxDirectory).

Type
: `DirectoryProperty`

### 

`testSandbox`

Defines if the current sandbox is related to testing.

Type
: `Property<Boolean>`

## 

`SandboxAware`

<tldr>
Depends on: The producer passed to [applySandboxFrom()](#SandboxAware-applySandboxFrom)

Inherited by: [RunnableIdeAware](#RunnableIdeAware), [TestableAware](#TestableAware)

Sources: [SandboxAware](https://github.com/JetBrains/intellij-platform-gradle-plugin/tree/2.20.1/src/main/kotlin/org/jetbrains/intellij/platform/gradle/tasks/aware/SandboxAware.kt)
</tldr>

Provides quick access to the sandbox container and specific directories located within it.

The path to the sandbox container is obtained using the [intellijPlatform.sandboxContainer](tools-intellij-platform-gradle-plugin-extension.html#intellijPlatform-sandboxContainer) extension property and the type and version of the IntelliJ Platform applied to the project.

### Sandbox Suffix

`SandboxAware` does not declare a `sandboxSuffix` property.
Configure [PrepareSandboxTask.sandboxSuffix](tools-intellij-platform-gradle-plugin-tasks.html#prepareSandbox-sandboxSuffix) on the producer instead.

### 

`sandboxDirectory`

The directory containing content read and produced by the running IDE.

The directory name depends on the platform type and version currently used for running a task.

Type
: `DirectoryProperty`

### 

`sandboxConfigDirectory`

A configuration directory located within the [sandboxDirectory](#SandboxAware-sandboxDirectory).

Type
: `DirectoryProperty`

### 

`sandboxPluginsDirectory`

A plugins directory located within the [sandboxDirectory](#SandboxAware-sandboxDirectory).

Type
: `DirectoryProperty`

### 

`sandboxSystemDirectory`

A system directory located within the [sandboxDirectory](#SandboxAware-sandboxDirectory).

Type
: `DirectoryProperty`

### 

`sandboxLogDirectory`

A log directory located within the [sandboxDirectory](#SandboxAware-sandboxDirectory).

Type
: `DirectoryProperty`

### 

`applySandboxFrom(TaskProvider)`

The helper method used for applying sandbox configuration from the sandbox producer (such as [prepareSandbox](tools-intellij-platform-gradle-plugin-tasks.html#prepareSandbox) or [prepareTestSandbox](tools-intellij-platform-gradle-plugin-tasks.html#prepareTestSandbox) tasks) to sandbox consumers.
It adds a dependency on the producer and conventions for the sandbox directories and `testSandbox`.
For consumers implementing the split-mode capabilities, it also transfers the split-mode and installation-target conventions.
Values are finalized on read, so configure the producer before the consumer reads them.

### 

`applyFrontendSandboxFrom(TaskProvider)`

Calls [applySandboxFrom()](#SandboxAware-applySandboxFrom), then replaces the config, plugins, system, and log directory conventions with the producer's frontend directories.
For the plugins directory, it uses the shared backend directory when the effective installation target is `BOTH`.
This is used by split-mode frontend consumers such as [runIdeFrontend](tools-intellij-platform-gradle-plugin-tasks.html#runIdeFrontend).

## 

`SigningAware`

<tldr>
Inherited by: [signPlugin](tools-intellij-platform-gradle-plugin-tasks.html#signPlugin), [verifyPluginSignature](tools-intellij-platform-gradle-plugin-tasks.html#verifyPluginSignature)

Sources: [SigningAware](https://github.com/JetBrains/intellij-platform-gradle-plugin/tree/2.20.1/src/main/kotlin/org/jetbrains/intellij/platform/gradle/tasks/aware/SigningAware.kt)
</tldr>

Provides the path to the Marketplace ZIP Signer executable.
Supply it through `intellijPlatform.zipSigner()` or [intellijPlatform.signing.cliPath](tools-intellij-platform-gradle-plugin-extension.html#intellijPlatform-signing-cliPath).

### 

`zipSignerExecutable`

Path to the Marketplace ZIP Signer executable.

Type
: `RegularFileProperty`

## 

`SplitModeAware`

<tldr>
Inherited by: [prepareSandbox](tools-intellij-platform-gradle-plugin-tasks.html#prepareSandbox), [prepareTestSandbox](tools-intellij-platform-gradle-plugin-tasks.html#prepareTestSandbox), [prepareTestIdePerformanceSandbox](tools-intellij-platform-gradle-plugin-tasks.html#prepareTestIdePerformanceSandbox), [runIde](tools-intellij-platform-gradle-plugin-tasks.html#runIde), [runIdeBackend](tools-intellij-platform-gradle-plugin-tasks.html#runIdeBackend), [runIdeFrontend](tools-intellij-platform-gradle-plugin-tasks.html#runIdeFrontend), [runIdeSplitMode](tools-intellij-platform-gradle-plugin-tasks.html#runIdeSplitMode)

Sources: [SplitModeAware](https://github.com/JetBrains/intellij-platform-gradle-plugin/tree/2.20.1/src/main/kotlin/org/jetbrains/intellij/platform/gradle/tasks/aware/SplitModeAware.kt)
</tldr>

Supports checking a plugin in [Split Mode](split-mode-and-remote-development.html), with the IDE backend and JetBrains Client frontend in separate processes.
Use [PluginInstallationTargetAware.pluginInstallationTarget](#PluginInstallationTargetAware-pluginInstallationTarget) to select where the developed plugin is installed.

[Split Mode](split-mode-and-remote-development.html) requires the IntelliJ Platform in the version `241.14473` or later.

### 

`splitMode`

Enables Split Mode when running the IDE.
[SandboxAware](#SandboxAware) consumers inherit this convention from their producer.
The sandbox producers for [runIdeBackend](tools-intellij-platform-gradle-plugin-tasks.html#runIdeBackend) and [runIdeFrontend](tools-intellij-platform-gradle-plugin-tasks.html#runIdeFrontend) enable Split Mode by default.

Type
: `Property<Boolean>`

Default value
: Task-specific; normally [intellijPlatform.splitMode](tools-intellij-platform-gradle-plugin-extension.html#intellijPlatform-splitMode) for sandbox producers

### 

`pluginInstallationTarget`

Declared by [PluginInstallationTargetAware](#PluginInstallationTargetAware), not `SplitModeAware` itself.
See [pluginInstallationTarget](#PluginInstallationTargetAware-pluginInstallationTarget) for its values and task-specific conventions.

### 

`splitModeTarget`

Compatibility alias for [pluginInstallationTarget](#PluginInstallationTargetAware-pluginInstallationTarget).
Its values use the deprecated `SplitModeAware.SplitModeTarget` enum, with `BACKEND`, `FRONTEND`, and `BOTH` entries.
Use `SplitModeAware.PluginInstallationTarget` with the replacement property.

Type
: `Property<SplitModeAware.SplitModeTarget>`

### 

`sandboxConfigFrontendDirectory`

A frontend configuration directory located within the sandbox.

Type
: `DirectoryProperty`

### 

`sandboxPluginsFrontendDirectory`

A frontend plugins directory located within the sandbox.

Type
: `DirectoryProperty`

### 

`sandboxSystemFrontendDirectory`

A frontend system directory located within the sandbox.

Type
: `DirectoryProperty`

### 

`sandboxLogFrontendDirectory`

A frontend log directory located within the sandbox.

Type
: `DirectoryProperty`

### 

`splitModeFrontendProperties`

Path to a properties file used to configure the frontend process when the IDE is started in Split Mode.

Type
: `Provider<RegularFile>`

Default value
: `[sandboxDirectory]/frontend.properties`

### 

`splitModeFrontendJoinLinkFile`

Path to a file storing the current split-mode frontend join link.
It is written by [runIdeBackend](tools-intellij-platform-gradle-plugin-tasks.html#runIdeBackend) and consumed by [runIdeFrontend](tools-intellij-platform-gradle-plugin-tasks.html#runIdeFrontend) when both are launched separately.

Type
: `Provider<RegularFile>`

Default value
: `[sandboxDirectory]/split-mode-frontend.join.link`

### 

`splitModeBackendPidFile`

Path used to record the running backend's OS process identifier on a best-effort basis.
The backend launch checks it for a live IDE process before starting and removes it when the managed process exits.

Type
: `Provider<RegularFile>`

Default value
: `[sandboxDirectory]/split-mode-backend.pid`

### 

`splitModeFrontendPidFile`

Provides the frontend PID-file path.
The current frontend launch implementation does not populate this file; it must not be used as evidence that the frontend is running.

Type
: `Provider<RegularFile>`

Default value
: `[sandboxDirectory]/split-mode-frontend.pid`

### 

`effectivePluginInstallationTarget`

Resolves the effective plugin installation target.
The [pluginInstallationTarget](#PluginInstallationTargetAware-pluginInstallationTarget) property takes precedence over the deprecated `splitModeTarget` alias when available.
If neither property has a value, the effective target is `BACKEND`.

Type
: `Provider<PluginInstallationTarget>`

### 

`validateSplitModeSupport()`

Validates that the resolved IntelliJ Platform supports Split Mode.

Throws
: `IllegalArgumentException`

## 

`TestableAware`

<tldr>
Inherited by: [prepareTest](tools-intellij-platform-gradle-plugin-tasks.html#prepareTest), [testIde](tools-intellij-platform-gradle-plugin-tasks.html#testIde), [testUi](tools-intellij-platform-gradle-plugin-tasks.html#testIdeUi), [testIdePerformance](tools-intellij-platform-gradle-plugin-tasks.html#testIdePerformance)

Sources: [TestableAware](https://github.com/JetBrains/intellij-platform-gradle-plugin/tree/2.20.1/src/main/kotlin/org/jetbrains/intellij/platform/gradle/tasks/aware/TestableAware.kt)
</tldr>

Provides the runtime, coroutines-agent, sandbox, and classpath capabilities used by test tasks.
It inherits from [RuntimeAware](#RuntimeAware), [CoroutinesJavaAgentAware](#CoroutinesJavaAgentAware), and [SandboxAware](#SandboxAware), but not [PluginAware](#PluginAware) or [RunnableIdeAware](#RunnableIdeAware).
The ordinary `test` task obtains these capabilities through [prepareTest](tools-intellij-platform-gradle-plugin-tasks.html#prepareTest).

### 

`intellijPlatformClasspathConfiguration`

Holds the `intellijPlatformClasspath` configuration.

Type
: `ConfigurableFileCollection`

### 

`intellijPlatformTestClasspathConfiguration`

Holds the `intellijPlatformTestClasspath` configuration.

Type
: `ConfigurableFileCollection`

### 

`intellijPlatformTestRuntimeClasspathConfiguration`

Holds the `intellijPlatformTestRuntimeClasspath` configuration.

Type
: `ConfigurableFileCollection`

### 

`pluginDirectory`

Specifies the directory where the plugin artifacts are placed for testing.

Type
: `DirectoryProperty`

Default value
: `[sandboxPluginsDirectory]/[intellijPlatform.projectName]`


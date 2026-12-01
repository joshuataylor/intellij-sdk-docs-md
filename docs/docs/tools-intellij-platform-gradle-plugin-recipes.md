# Recipes

## Diagnose Gradle configuration

The [JSON reporting tasks](tools-intellij-platform-gradle-plugin-tasks.html#json-reports) provide project metadata and diagnostics without compiling or launching an IDE.
Start with [intellijPlatformInfo](tools-intellij-platform-gradle-plugin-tasks.html#intellijPlatformInfo), which reports the declared setup and available commands without resolving an IDE by default.

For automation, use a fresh output directory for each invocation.
The following examples use a POSIX shell and `jq` to read the JSON files:

```BASH
mkdir -p build/reports/intellij-platform || exit 1
report_dir=$(mktemp -d "$PWD/build/reports/intellij-platform/info.XXXXXX") || exit 1
./gradlew intellijPlatformInfo --output="$report_dir/info.json" &&
  jq '.data' "$report_dir/info.json"
```

In a multi-project build, qualify the task, for example `:plugin:intellijPlatformInfo`.
An absolute `--output` path avoids ambiguity because relative output paths are resolved against the task's project.

If the declared settings do not explain the problem, run [intellijPlatformDoctor](tools-intellij-platform-gradle-plugin-tasks.html#intellijPlatformDoctor).
Doctor resolves the target IDE and patches the plugin descriptor, so it can download the IDE and dependencies.
It reports suggested fixes but does not apply them.

```BASH
mkdir -p build/reports/intellij-platform || exit 1
report_dir=$(mktemp -d "$PWD/build/reports/intellij-platform/doctor.XXXXXX") || exit 1
gradle_status=0
./gradlew intellijPlatformDoctor --fail-on=error \
  --output="$report_dir/doctor.json" || gradle_status=$?
if test -f "$report_dir/doctor.json"; then
  jq '{status, issues: [.issues[] | select(.suppressed == false)], unavailable}' \
    "$report_dir/doctor.json" || exit 1
fi
exit "$gradle_status"
```

Doctor writes the report before failing on findings selected by `--fail-on`.
Configuration errors, invalid options, or an unwritable destination can prevent a report from being written.
Keep the Gradle exit status, check whether the new file exists, and inspect its `status`, `issues`, and `unavailable` fields; the presence of a report alone does not mean the command succeeded.
Do not read a previous run's default report after a failed invocation or parse Gradle's console output as JSON.

For further investigation:

* Use [intellijPlatformDiscover](tools-intellij-platform-gradle-plugin-tasks.html#intellijPlatformDiscover) to find bundled plugin or module IDs, or query candidate IDE releases.

* Use [intellijPlatformSdk](tools-intellij-platform-gradle-plugin-tasks.html#intellijPlatformSdk) to locate resolved SDK archives, sources, and classpath owners.

* Use [intellijPlatformCompatibilityMatrix](tools-intellij-platform-gradle-plugin-tasks.html#intellijPlatformCompatibilityMatrix) to inspect declared compatibility and configured verification targets, not proof of successful verification.

Review reports before sharing them: SDK and project paths can identify the local machine.

## Run UI tests in CI

The main plugin provides the Starter-based [testUi](tools-intellij-platform-gradle-plugin-tasks.html#testIdeUi) task and a separate `testUi` source set.
Place UI tests in `src/testUi/java` or, with the Kotlin JVM plugin, `src/testUi/kotlin`, and resources in `src/testUi/resources`.
The task uses JUnit Platform and adds the Starter test-framework dependencies automatically.
See [Introduction to Integration Tests](integration-tests-intro.html) for writing Starter tests.

Keep UI execution in a separate CI job with a graphical session and the operating-system dependencies required by the tests.
On headless Linux runners, provide a display server such as Xvfb and configure `DISPLAY` for the test process.
The task is not part of `check`, so invoke it explicitly:

```BASH
./gradlew testUi
```

To run a smaller suite, use Gradle's test filter:

```BASH
./gradlew testUi --tests 'com.example.ui.SmokeTest'
```

Collect `build/reports/tests/testUi/` and `build/test-results/testUi/` as CI artifacts, including when tests fail.
Gradle generates the HTML and JUnit XML reports; a successful Gradle invocation alone does not prove that the expected UI test ran.
Have the CI job verify that the expected `<testcase>` appears in `build/test-results/testUi/TEST-*.xml` and has no `<skipped>`, `<failure>`, or `<error>` child.
For an example, the [plugin template's UI job](https://github.com/JetBrains/intellij-platform-plugin-template/blob/c282411421f8645577a9250b4b798a0faaa45c12/.github/workflows/build.yml#L144-L166) checks the test results and retains artifacts even when the test fails.
The plugin UI test example captures screenshots itself; upload `build/reports/ui-test-screenshots/` (or the directory configured by `ui.test.screenshots.path`) in an unconditional artifact step so screenshots are retained on failure.
Starter's IDE logs are separate from Gradle's test reports.
For example, the plugin template workflow collects `out/ide-tests/tests/**/log/`, `out/ide-tests/tests/**/logs/`, and `out/artifacts/`; retain the equivalent paths used by your Starter configuration.
Keep the usual `check` and `verifyPlugin` jobs separate from this IDE-based execution.
The verifier's [automatic IDE selection](tools-intellij-platform-gradle-plugin-extension.html#intellijPlatform-pluginVerification-ides) remains useful for tracking recommended targets, but the selected matrix can change as the release catalog changes.

For additional IDE targets, register named entries in [intellijPlatformTesting.testIdeUi](tools-intellij-platform-gradle-plugin-testing-extension.html#intellijPlatformTesting).
The container name remains `testIdeUi`; it is not the name of the built-in execution task.

## Run a custom task with a customized sandbox location

To run a custom task with a different sandbox directory, configure its [prepareSandboxTask](tools-intellij-platform-gradle-plugin-testing-extension.html#preparesandboxtask) sandbox producer.
To relocate all sandboxes instead, set [intellijPlatform.sandboxContainer](tools-intellij-platform-gradle-plugin-extension.html#intellijPlatform-sandboxContainer).

Kotlin:

```KOTLIN
val runWithCustomSandbox by intellijPlatformTesting.runIde.registering {
  // ...

  prepareSandboxTask {
    sandboxDirectory = project.layout.buildDirectory.dir("custom-sandbox")
    sandboxSuffix = ""
  }
}
```

Groovy:

```GROOVY
intellijPlatformTesting.runIde {
  runWithCustomSandbox {
    // ...

    prepareSandboxTask {
      sandboxDirectory = project.layout.buildDirectory.dir('custom-sandbox')
      sandboxSuffix = ''
    }
  }
}
```

This will result in the following sandbox structure:

```TEXT
build/
├── custom-sandbox
│   ├── config
│   ├── log
│   ├── plugins
│   └── system
...
```

## Access IntelliJ Platform from any Gradle task

With [Task Awares](tools-intellij-platform-gradle-plugin-task-awares.html) it is possible to enhance any Gradle task with features provided with the IntelliJ Platform Gradle Plugin.

Kotlin:

```KOTLIN
import org.jetbrains.intellij.platform.gradle.tasks.aware.IntelliJPlatformVersionAware

abstract class MyTask : DefaultTask(), IntelliJPlatformVersionAware

val myTask by tasks.registering(MyTask::class) {
  doLast {
    println("platformPath = \n${platformPath}")
    println("productInfo.buildNumber = ${productInfo.buildNumber}")
  }
}
```

Groovy:

```GROOVY
import org.jetbrains.intellij.platform.gradle.tasks.aware.IntelliJPlatformVersionAware

abstract class MyTask extends DefaultTask implements IntelliJPlatformVersionAware {}

tasks.register('myTask', MyTask) {
  doLast {
    println("platformPath = \n${platformPath}")
    println("productInfo.buildNumber = ${productInfo.buildNumber}")
  }
}
```

As soon as the registered task inherits from a `*Aware` interface, such as [IntelliJPlatformVersionAware](tools-intellij-platform-gradle-plugin-task-awares.html#IntelliJPlatformVersionAware), all the related information will be injected during the configuration phase.

## Bundle additional files with the plugin

Additional files can be bundled by adding them to the plugin directory when preparing the sandbox:

Kotlin:

```KOTLIN
tasks {
  prepareSandbox {
    from(layout.projectDirectory.dir("extraFiles")) {
      into(pluginName.map { "$it/extra" })
    }
  }
}
```

Groovy:

```GROOVY
import org.jetbrains.intellij.platform.gradle.tasks.PrepareSandboxTask

tasks.named('prepareSandbox', PrepareSandboxTask) { task ->
  from(layout.projectDirectory.dir('extraFiles')) {
    into(task.pluginName.map { "$it/extra" })
  }
}
```

To apply that to the custom task, use the [prepareSandboxTask](tools-intellij-platform-gradle-plugin-testing-extension.html#preparesandboxtask) reference:

Kotlin:

```KOTLIN
val runWithCustomSandbox by intellijPlatformTesting.runIde.registering {
  // ...

  prepareSandboxTask {
    from(...) {
      into(...)
    }
  }
}
```

Groovy:

```GROOVY
intellijPlatformTesting.runIde {
  runWithCustomSandbox {
    // ...

    prepareSandboxTask {
      from(...)
      into(...)
    }
  }
}
```

It is possible to apply that to all [PrepareSandboxTask](tools-intellij-platform-gradle-plugin-tasks.html#prepareSandbox) with:

Kotlin:

```KOTLIN
import org.jetbrains.intellij.platform.gradle.tasks.PrepareSandboxTask

tasks {
  withType<PrepareSandboxTask>().configureEach {
    from(...) {
      into(...)
    }
  }
}
```

Groovy:

```GROOVY
import org.jetbrains.intellij.platform.gradle.tasks.PrepareSandboxTask

tasks.withType(PrepareSandboxTask).configureEach {
  from(...) {
    into(...)
  }
}
```

## Adjust IDE configuration by altering sandbox files

When starting the IDE locally with [runIde](tools-intellij-platform-gradle-plugin-tasks.html#runIde) task or running tests, the IDE creates and updates configuration files within the sandbox directory.
Those files may be related to trusted paths, macros, recent projects, custom plugins, color schemes, etc.
By default, sandboxes are stored under `.intellijPlatform/sandbox/`, outside the build directory, and survive the `clean` task.
Use [cleanSandbox](tools-intellij-platform-gradle-plugin-tasks.html#cleanSandbox) to remove them.

To recreate configuration files after cleaning a sandbox, customize the [prepareSandbox](tools-intellij-platform-gradle-plugin-tasks.html#prepareSandbox) task.
The following example marks the project located in the `$USER_HOME$/IdeaProjects/GradleProject` directory as trusted, like when the user clicks on the Trust Project dialog when opening it for the first time.

```KOTLIN
import org.jetbrains.intellij.platform.gradle.tasks.PrepareSandboxTask

tasks.withType<PrepareSandboxTask>().configureEach {
  doLast {
    val trustedPathsFile = sandboxConfigDirectory.file("options/trusted-paths.xml").get().asFile
    trustedPathsFile.parentFile.mkdirs()

    trustedPathsFile.writeText(
      """
            <application>
              <component name="Trusted.Paths">
                <option name="TRUSTED_PROJECT_PATHS">
                  <map>
                    <entry key="${'$'}USER_HOME$/IdeaProjects/GradleProject" value="true" />
                  </map>
                </option>
              </component>
            </application>
            """.trimIndent()
    )
  }
}
```

## ProGuard configuration

To configure [ProGuard](https://github.com/Guardsquare/proguard), intercept the [prepareSandbox](tools-intellij-platform-gradle-plugin-tasks.html#prepareSandbox) task and replace the plugin Jar archive produced by the [composedJar](tools-intellij-platform-gradle-plugin-tasks.html#composedJar) task with the obfuscated/minified file.

First, define the ProGuard Jar archive location and store it inside the `build/libs/` directory.
Pass the output ProGuard location to the `outjars()` helper and use it as a new sandbox input for [prepareSandbox.pluginJar](tools-intellij-platform-gradle-plugin-tasks.html#prepareSandbox-pluginJar).

Finally, pass the [composedJar.archiveFile](tools-intellij-platform-gradle-plugin-tasks.html#composedJar-archiveFile) to the `injars()` helper.

Kotlin:

```KOTLIN
import proguard.gradle.ProGuardTask

buildscript {
  repositories {
    mavenCentral()
  }
  dependencies {
    classpath("com.guardsquare:proguard-gradle:7.5.0")
  }
}

tasks {
  val proguardJar = layout.buildDirectory.file("libs/$name-$version-proguard.jar")

  val proguard by registering(ProGuardTask::class) {
    injars(composedJar.flatMap { it.archiveFile })
    outjars(proguardJar)

    // ...
  }

  prepareSandbox {
    pluginJar = proguardJar
    dependsOn(proguard)
  }
}
```

Groovy:

```GROOVY
import proguard.gradle.ProGuardTask

buildscript {
  repositories {
    mavenCentral()
  }
  dependencies {
    classpath("com.guardsquare:proguard-gradle:7.5.0")
  }
}

def proguardJar = layout.buildDirectory.file("libs/$name-$version-proguard.jar")

tasks.register('proguard', ProGuardTask) {
  it.injars(composedJar.archiveFile)
  outjars(proguardJar)

  // ...
}

prepareSandbox {
  pluginJar = proguardJar
  dependsOn(proguard)
}
```

## Run the IDE with a default argument provided

When running the IDE from the command line, you can pass an argument, like a path to the project or file, to open it automatically.
This is also possible when using the [runIde](tools-intellij-platform-gradle-plugin-tasks.html#runIde) task:

Kotlin:

```KOTLIN
tasks {
  runIde {
    argumentProviders += CommandLineArgumentProvider {
      listOf("/path/to/the/project")
    }
  }
}
```

Groovy:

```GROOVY
runIde {
  argumentProviders.add({
    ['/path/to/the/project']
  } as CommandLineArgumentProvider)
}
```

## Run the IDE in LightEdit mode

Pass the IntelliJ IDEA `-e` or `--edit` argument to [runIde](tools-intellij-platform-gradle-plugin-tasks.html#runIde) to open a file in LightEdit mode:

```BASH
./gradlew runIde --args='-e /absolute/path/to/file'
```

Omit the file path to open an empty LightEdit window.
To keep this setup as a separate reusable task, register a custom `runIde` task:

Kotlin:

```KOTLIN
val runIdeLightEdit by intellijPlatformTesting.runIde.registering {
  task {
    args("-e", project.layout.projectDirectory.file("README.md").asFile.absolutePath)
  }
}
```

Groovy:

```GROOVY
intellijPlatformTesting.runIde {
  runIdeLightEdit {
    task {
      args '-e', project.layout.projectDirectory.file('README.md').asFile.absolutePath
    }
  }
}
```

## Resolve plugin from JetBrains Marketplace in the latest compatible version

Use the built-in [compatiblePlugin() or compatiblePlugins()](tools-intellij-platform-gradle-plugin-dependencies-extension.html#plugins) helpers to select a JetBrains Marketplace plugin version compatible with the target IntelliJ Platform.

Kotlin:

```KOTLIN
dependencies {
  intellijPlatform {
    intellijIdea("2026.3")
    compatiblePlugin("org.intellij.scala")
  }
}
```

Groovy:

```GROOVY
dependencies {
  intellijPlatform {
    intellijIdea('2026.3')
    compatiblePlugin('org.intellij.scala')
  }
}
```

The selected version can change as compatible updates are published.
For reproducible builds, resolve a compatible version and then pin it explicitly with `plugin(id, version)`.

## Exclude conflicting libraries

A plugin dependency's configuration block can exclude libraries bundled by that plugin.
Use this when a dependency ships a library that conflicts with the version required by the project:

Kotlin:

```KOTLIN
dependencies {
  intellijPlatform {
    plugin("com.example.dependency", "1.0.0") {
      excludeBundledLibrary("legacy-*.jar")
    }
  }
}
```

Groovy:

```GROOVY
dependencies {
  intellijPlatform {
    plugin('com.example.dependency', '1.0.0', '') {
      excludeBundledLibrary('legacy-*.jar')
    }
  }
}
```

Replace the example plugin ID, version, and pattern with the dependency being configured.
Patterns are relative to its `lib/` and `lib/modules/` directories.
They affect both classpaths and sandbox installations, and exclusions for the same plugin ID are combined across the build.
The Groovy ID/version overload needs the explicit empty channel argument before the closure.
See [Bundled Library Exclusions](tools-intellij-platform-gradle-plugin-dependencies-extension.html#plugin-library-exclusions) for the full behavior.

This differs from excluding a Maven dependency from the project's own sandbox runtime classpath.
For that case, configure `intellijPlatformSandboxRuntimeClasspath`:

Kotlin:

```KOTLIN
configurations.named("intellijPlatformSandboxRuntimeClasspath") {
  exclude(group = "com.example", module = "library-provided-by-ide")
}
```

Groovy:

```GROOVY
configurations.named('intellijPlatformSandboxRuntimeClasspath') {
  exclude group: 'com.example', module: 'library-provided-by-ide'
}
```

The test sandbox runtime configuration inherits these exclusions.
See [prepareSandbox](tools-intellij-platform-gradle-plugin-tasks.html#prepareSandbox) for sandbox runtime configuration details.
Only exclude a library when the target IDE or another dependency supplies the required API; exclusions do not check binary compatibility.

## Provide a subscription key to sandbox IDEs

[intellijPlatform.subscriptionKey](tools-intellij-platform-gradle-plugin-extension.html#intellijPlatform-subscriptionKey) supplies a key file to sandbox preparation tasks:

Kotlin:

```KOTLIN
intellijPlatform {
  subscriptionKey = layout.projectDirectory.file("local/subscription.key")
}
```

Groovy:

```GROOVY
intellijPlatform {
  subscriptionKey = layout.projectDirectory.file('local/subscription.key')
}
```

Keep the key file out of version control.
For CI, mount it as a secret file and supply its path through the [subscriptionKey Gradle property](tools-intellij-platform-gradle-plugin-gradle-properties.html#subscriptionKey), rather than hard-coding it in the build script:

```BASH
./gradlew prepareTestSandbox \
  -Porg.jetbrains.intellij.platform.subscriptionKey=/run/secrets/subscription.key
```

The property provides the default when no extension or task override is set; omit the explicit file assignment above when using it.
Sandbox preparation copies the key to `idea.key` in the corresponding sandbox configuration directory.
Treat prepared sandboxes as sensitive too, and do not upload the key with CI artifacts or include it in the plugin distribution.

## Build and run native variants

[nativeVariants](tools-intellij-platform-gradle-plugin-extension.html#intellijPlatform-nativeVariants) can overlay OS- and architecture-specific files onto a shared plugin.
This feature requires IntelliJ Platform `2026.1` or later and `since-build` of at least `261`.
Keep common files in the normal plugin layout and configure each target's additional files separately:

Kotlin:

```KOTLIN
intellijPlatform {
  pluginConfiguration.ideaVersion.sinceBuild = "261"
  nativeVariants {
    enabled = true
    linux.x86_64.from(file("native/linux-x86_64"))
    linux.arm64.from(file("native/linux-arm64"))
    mac.x86_64.from(file("native/mac-x86_64"))
    mac.arm64.from(file("native/mac-arm64"))
    windows.x86_64.from(file("native/windows-x86_64"))
    windows.arm64.from(file("native/windows-arm64"))
  }
}
```

Groovy:

```GROOVY
intellijPlatform {
  pluginConfiguration.ideaVersion.sinceBuild = '261'
  nativeVariants {
    enabled = true
    linux.x86_64.from(file('native/linux-x86_64'))
    linux.arm64.from(file('native/linux-arm64'))
    mac.x86_64.from(file('native/mac-x86_64'))
    mac.arm64.from(file('native/mac-arm64'))
    windows.x86_64.from(file('native/windows-x86_64'))
    windows.arm64.from(file('native/windows-arm64'))
  }
}
```

Paths inside each source directory are relative to the plugin root.
For example, `native/linux-arm64/bin/helper` becomes `bin/helper` in that variant.
Supply the binaries for every target being distributed; the plugin packages them but does not cross-compile native code.

For local development, `runIde` and custom `intellijPlatformTesting.runIde` entries select the current host's overlay automatically.
The shared base sandbox and `buildPlugin` archive remain platform-independent.
Custom test entries do not select a native overlay automatically.

Build the six platform archives explicitly with:

```BASH
./gradlew buildPluginVariants
```

The [buildPluginVariants](tools-intellij-platform-gradle-plugin-tasks.html#buildPluginVariants) task writes classified ZIP files to `build/distributions/`.
Each variant has a rewritten descriptor with an OS/architecture-specific version and dependencies.
Inspect the matching archive when checking a release; the base `buildPlugin` archive does not contain these overlays.

## Try the latest IDE installer

The `"latest"` selector resolves the newest available installer for the selected product:

Kotlin:

```KOTLIN
dependencies {
  intellijPlatform {
    intellijIdea("latest") {
      useInstaller = true
    }
  }
}
```

Groovy:

```GROOVY
dependencies {
  intellijPlatform {
    intellijIdea('latest') {
      useInstaller = true
    }
  }
}
```

This is useful for a separate forward-compatibility check, not a reproducible baseline.
Selection spans release channels, so the newest build can be an EAP.
Maven distributions do not support `"latest"`.
Pin a concrete version for the normal development target, and see [Target Versions](tools-intellij-platform-gradle-plugin-dependencies-extension.html#target-versions-latest) for offline behavior.

## Generate a lexer and parser with Grammar-Kit

The [GrammarKit](tools-intellij-platform-gradle-plugin-plugins.html#grammarkit) sub-plugin adds the [generateLexer](tools-intellij-platform-gradle-plugin-tasks.html#generateLexer) and [generateParser](tools-intellij-platform-gradle-plugin-tasks.html#generateParser) tasks for generating a [custom language](custom-language-support.html) lexer and parser from [Grammar-Kit](https://github.com/JetBrains/Grammar-Kit) sources.
It is not applied by the main plugin, so apply it explicitly next to `org.jetbrains.intellij.platform`:

Kotlin:

`build.gradle.kts`

```KOTLIN
plugins {
  id("org.jetbrains.intellij.platform") version "2.20.1"
  id("org.jetbrains.intellij.platform.grammarkit") version "2.20.1"
}
```

Groovy:

`build.gradle`

```GROOVY
plugins {
  id 'org.jetbrains.intellij.platform' version '2.20.1'
  id 'org.jetbrains.intellij.platform.grammarkit' version '2.20.1'
}
```

Point the tasks at the grammar sources and add their output to the `main` source set so compilation triggers generation:

Kotlin:

```KOTLIN
tasks {
  generateLexer {
    sourceFile = file("src/main/grammar/Simple.flex")
  }

  generateParser {
    sourceFile = file("src/main/grammar/Simple.bnf")
  }
}

sourceSets {
  main {
    java {
      srcDir(tasks.generateLexer)
      srcDir(tasks.generateParser)
    }
  }
}
```

Groovy:

```GROOVY
import org.jetbrains.intellij.platform.gradle.tasks.GenerateLexerTask
import org.jetbrains.intellij.platform.gradle.tasks.GenerateParserTask

tasks.named('generateLexer', GenerateLexerTask) {
  sourceFile = file('src/main/grammar/Simple.flex')
}

tasks.named('generateParser', GenerateParserTask) {
  sourceFile = file('src/main/grammar/Simple.bnf')
}

sourceSets {
  main {
    java {
      srcDir(tasks.named('generateLexer'))
      srcDir(tasks.named('generateParser'))
    }
  }
}
```

By default each task writes to its own directory below `[buildDirectory]/generated/sources/`, owns that directory, and declares it as a task output.
Passing the task to `srcDir()` registers the generated sources and makes the compilation task depend on generation, so no explicit `dependsOn` is needed.

The Grammar-Kit and JFlex versions are provided automatically.
Override them with the [grammarKit()](tools-intellij-platform-gradle-plugin-dependencies-extension.html#grammar-and-parser-generation) and [jflex()](tools-intellij-platform-gradle-plugin-dependencies-extension.html#grammar-and-parser-generation) dependency helpers:

```KOTLIN
dependencies {
  intellijPlatform {
    grammarKit("2023.3.4")
    jflex("1.10.17")
  }
}
```

To generate into a directory shared with handwritten code (for example `src/main/gen`), set [targetRootOutputDir](tools-intellij-platform-gradle-plugin-tasks.html#generateParser-targetRootOutputDir) together with the explicit output paths so that only the generated files are purged:

```KOTLIN
tasks {
  generateParser {
    sourceFile = file("src/main/grammar/Simple.bnf")
    targetRootOutputDir = file("src/main/gen")
    pathToParser = "org/intellij/sdk/language/parser/SimpleParser.java"
    pathToPsiRoot = "org/intellij/sdk/language/psi"
    purgeOldFiles = true
  }
}
```

Note:

For projects built with the IntelliJ Platform Gradle Plugin, this replaces the standalone [Gradle Grammar-Kit Plugin](tools-gradle-grammar-kit-plugin.html) (`org.jetbrains.grammarkit`).
Do not apply both plugins in the same project.


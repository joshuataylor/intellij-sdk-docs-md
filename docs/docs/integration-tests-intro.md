# Introduction to Integration Tests

Tip:

This page is part of the [Integration Tests](integration-tests.html) tutorial.

## Adding dependencies

Integration testing framework consists of two main components:

* Starter: Handles IDE configuration, test project setup, IDE startup, and output collection.

* Driver: Provides additional functionality like UI interaction and JMX calls of IDE's API.

Write UI tests with JUnit Jupiter on the JUnit Platform. Starter uses JUnit 5 extensions and specialized listeners that aren't available in JUnit 4.

The example uses the current IntelliJ Platform Gradle Plugin; check its [requirements](tools-intellij-platform-gradle-plugin.html#requirements) for supported Gradle and target IDE versions.
Keep the [automatic target-based toolchain language version](tools-intellij-platform-gradle-plugin-jetbrains-runtime.html#foojay-toolchains-plugin); the JVM used to run Gradle is configured separately.

Since `2.20.0`, the IntelliJ Platform Gradle Plugin provides the `testUi` task and its `src/testUi` source set, with Starter, Driver, and JUnit Platform dependencies configured automatically.
Add the target IDE dependency to `build.gradle.kts` and run `./gradlew testUi`:

```KOTLIN
import org.jetbrains.intellij.platform.gradle.*

plugins {
  //...
  id("org.jetbrains.intellij.platform") version "2.20.1"
}

repositories {
  //...
  intellijPlatform {
    defaultRepositories()
  }
}

dependencies {
  intellijPlatform {
    intellijIdea("2026.2.5")
  }
}
```

The built-in task supplies the test framework dependencies and points Starter at the plugin distribution produced by `buildPlugin`.
It is not attached to `test`, `check`, or `build`, so invoke `testUi` explicitly.
If the Starter dependency graph includes JUnit Vintage, add its JUnit 4 API to the UI test runtime; tests can still use JUnit Jupiter:

```KOTLIN
dependencies {
  testUiRuntimeOnly("junit:junit:4.13.2")
}
```

For a separate UI test suite, register another task with `intellijPlatformTesting.testIdeUi`; a task named `extraUi` uses `src/extraUi`, not `src/testUi`:

```KOTLIN
val extraUi by intellijPlatformTesting.testIdeUi.registering
```

Note:

Note: Driver and UI components are in the experimental state and subject to API changes.

## Creating the First Integration Test

Now that the configuration is complete, it's time to write the first integration test, which will:

* Start the IDE with the plugin installed.

* Wait for all background processes to complete.

* Perform a shutdown.

Create a new Kotlin file in `src/testUi/kotlin` with the following code:

```KOTLIN
import com.intellij.driver.sdk.waitForIndicators
import com.intellij.ide.starter.driver.engine.runIdeWithDriver
import com.intellij.ide.starter.models.IdeInfo
import com.intellij.ide.starter.models.TestCase
import com.intellij.ide.starter.plugins.PluginConfigurator
import com.intellij.ide.starter.project.NoProject
import com.intellij.ide.starter.runner.Starter
import com.intellij.tools.ide.starter.product.idea.ultimate.IdeaUltimate
import org.junit.jupiter.api.Test
import java.nio.file.Path
import kotlin.time.Duration.Companion.minutes

class PluginTest {
  @Test
  fun simpleTestWithoutProject() {
    Starter.newContext(
      testName = "testExample",
      TestCase(IdeInfo.IdeaUltimate, projectInfo = NoProject)
        .withVersion(checkNotNull(System.getProperty("ide.test.version")))
    ).apply {
      val pathToPlugin = checkNotNull(System.getProperty("path.to.build.plugin"))
      PluginConfigurator(this).installPluginFromPath(Path.of(pathToPlugin))
    }.runIdeWithDriver().useDriverAndCloseIde {
      waitForIndicators(5.minutes)
    }
  }
}
```

Each part of the test is described below:

### 1. Context Creation

262+:

```KOTLIN
Starter.newContext(
  testName = "testExample",
  TestCase(IdeInfo.IdeaUltimate, projectInfo = NoProject))
```

Pre-262:

```KOTLIN
import com.intellij.ide.starter.ide.IdeProductProvider

Starter.newContext(
  testName = "testExample",
  TestCase(IdeProductProvider.IU, projectInfo = NoProject))
```

Note:

Starting with version 262, the recommended way to indicate the IDE has changed from `IdeProductProvider.IU` to `IdeInfo.IdeaUltimate`.

The Context object stores IDE runtime configuration:

* IDE type (e.g., IntelliJ IDEA, PhpStorm, GoLand).

* Project configuration (using `NoProject` for this example).

* Custom VM options, paths, and SDK settings.

The `testUi` task sets `ide.test.version` to the target IDE version unless you set that property yourself.
Starter does not read the property automatically; pass it to `withVersion()` to select the version for the IDE it starts:

262+:

```KOTLIN
TestCase(IdeInfo.IdeaUltimate, projectInfo = NoProject)
  .withVersion(checkNotNull(System.getProperty("ide.test.version")))
```

Pre-262:

```KOTLIN
import com.intellij.ide.starter.ide.IdeProductProvider

TestCase(IdeProductProvider.IU, projectInfo = NoProject).withVersion("2024.3")
```

The `testName` parameter defines the folder name for test artifacts, which is useful when running multiple IDE instances in a single test.
The test case starts the IDE without any project, so the welcome screen will be shown.

### 2. Plugin Installation (Optional)

```KOTLIN
.apply {
  val pathToPlugin = checkNotNull(System.getProperty("path.to.build.plugin"))
  PluginConfigurator(this).installPluginFromPath(java.nio.file.Path.of(pathToPlugin))
}
```

The built-in `testUi` task sets `path.to.build.plugin` to the plugin distribution archive produced by `buildPlugin`.
`installPluginFromPath(Path)` unpacks that archive into the test IDE; use `installPluginFromDir(Path)` only when you already have an unpacked plugin directory.

Note:

[PluginConfigurator](https://github.com/JetBrains/intellij-community/tree/idea/263.7307.200/tools/intellij.tools.ide.starter/src/com/intellij/ide/starter/plugins/PluginConfigurator.kt) can install plugins from local paths or Marketplace.

### 3. IDE Life Cycle Management

```KOTLIN
.runIdeWithDriver().useDriverAndCloseIde {
}
```

These two methods:

* Start the IDE instance (`runIdeWithDriver`).

* Shut down the IDE (`useDriverAndCloseIde`).

The empty lambda is used for IDE interactions (`useDriverAndCloseIde`).

Note:

When the test is run for the first time, it may take longer than expected since it needs to download the IDE.
Subsequent runs will be faster, using the cached IDE version.

## Understanding the Test Architecture

The test can now be run and it should pass.

Integration tests operate across two separate processes:

* Test process: * Executes test code, sending commands to the IDE. * Manages the IDE life cycle. * Controls test flow and assertions.

* IDE process: * Listens and executes commands from the test process.

This dual-process architecture explains several key aspects of integration testing:

* Why debugging requires special considerations.

* The need for a communication protocol between test and IDE processes.

* Why a built plugin distribution is required.

* The origin of certain test-specific exceptions.

## Debugging the Test

Tip:

To attach the debugger from the console to the test IDE instance automatically, enable the `debugger.auto.attach.from.console` registry key (open `Help | Find Action` and search for Registry).

Since the IDE runs as a separate process from the test, the test cannot be debugged directly.
To debug a test, it is required to attach the debugger to the running IDE process.

General debugging workflow:

1. Run the test in debug mode.

2. In the Console tab of the Debug tool window, click the Attach debugger link that appears once the IDE starts listening for a debugger connection.

## Modifying VM Options

The VM options of the IDE under test (such as heap size or system properties) can be adjusted from the test at two levels:

* `IDETestContext.applyVMOptionsPatch()` applies them to the whole context, so they are reused across every run of that context.

* `IDERunContext.addVMOptionsPatch()` applies them to the current run only.

The patch block exposes a `VMOptions` receiver with helpers such as `withXmx()` and `addSystemProperty()`:

```KOTLIN
context.applyVMOptionsPatch {
  withXmx(2048)
  addSystemProperty("idea.trust.all.projects", true)
  addSystemProperty("ide.show.tips.on.startup.default.value", false)
}
```

* `idea.trust.all.projects` trusts opened projects automatically, so the trust confirmation dialog does not block the test.

* `ide.show.tips.on.startup.default.value` disables the Tips of the Day dialog on startup, so it does not interfere with UI interactions.

## Opening Projects in Tests

While starting the IDE with an empty project is useful, often it is required to use actual projects to verify real-world scenarios.
The test can be modified to open a project.

The framework supports several ways to specify test projects:

* [GitHub projects](https://github.com/JetBrains/intellij-community/tree/idea/263.7307.200/tools/intellij.tools.ide.starter/src/com/intellij/ide/starter/project/GitHubProject.kt): ```KOTLIN GitHubProject.fromGithub( branchName = "master", "JetBrains/ij-perf-report-aggregator" ) ```

* [Remote archives](https://github.com/JetBrains/intellij-community/tree/idea/263.7307.200/tools/intellij.tools.ide.starter/src/com/intellij/ide/starter/project/RemoteArchiveProjectInfo.kt): ```KOTLIN RemoteArchiveProjectInfo( "https://github.com/example/repo/archive/master.zip" ) ```

* [Local projects](https://github.com/JetBrains/intellij-community/tree/idea/263.7307.200/tools/intellij.tools.ide.starter/src/com/intellij/ide/starter/project/LocalProjectInfo.kt): ```KOTLIN LocalProjectInfo( Path("src/test/resources/test-projects/simple-project") ) ```

The following example shows how to open a GitHub project:

```KOTLIN
@Test
fun simpleTest() {
  Starter.newContext(
    "testExample",
    TestCase(
      IdeInfo.IdeaUltimate,
      GitHubProject.fromGithub(
        branchName = "master",
        repoRelativeUrl = "JetBrains/ij-perf-report-aggregator"
      )
    ).withVersion(checkNotNull(System.getProperty("ide.test.version")))
  ).apply {
    val pathToPlugin = checkNotNull(System.getProperty("path.to.build.plugin"))
    PluginConfigurator(this).installPluginFromPath(Path.of(pathToPlugin))
  }.runIdeWithDriver().useDriverAndCloseIde {
    waitForIndicators(5.minutes)
  }
}
```

While simple, this test verifies a critical aspect: the plugin doesn't interfere with IDE startup.

Note:

`waitForIndicators` inside the lambda ensures that the test waits till all indicators are gone before exiting the IDE.

## Catching Exceptions from IDE

The test has one critical limitation: it won't detect exceptions or freezes occurring within the IDE process.
The reason and the fix are explained below.

Due to the two-process architecture:

* Exceptions in the IDE process aren't automatically propagated to the test process.

* A bundled plugin collects exceptions from the IDE's [MessageBus](https://github.com/JetBrains/intellij-community/tree/idea/263.7307.200/platform/extensions/src/com/intellij/util/messages/MessageBus.kt).

* These exceptions are stored in the error folder within the logs.

* The Starter framework collects exceptions from the IDE and pass them to the method `reportTestFailure` in object registered as [CIServer](https://github.com/JetBrains/intellij-community/tree/idea/263.7307.200/tools/intellij.tools.ide.starter/src/com/intellij/ide/starter/ci/CIServer.kt) in DI.

TeamCity reporting is used by default, falling back to [NoCIServer](https://github.com/JetBrains/intellij-community/tree/idea/263.7307.200/tools/intellij.tools.ide.starter/src/com/intellij/ide/starter/ci/NoCIServer.kt) for other environments.
However, this can be customized by using Kodein Dependency Injection.

The following example shows how to make tests fail when IDE exceptions occur:

```KOTLIN
init {
  di = DI {
    extend(di)
    bindSingleton<CIServer>(overrides = true) {
      object : CIServer by NoCIServer {
        override fun reportTestFailure(
          testName: String,
          message: String,
          details: String,
          linkToLogs: String?
        ) {
          fail { "$testName fails: $message. \n$details" }
        }
      }
    }
  }
}
```

The code above:

* Overrides a default `CIServer` object with a custom implementation.

* Provides `reportTestFailure` method which fails the test with detailed error information if any IDE exception is recorded during the test run.

This extensibility pattern can be applied to customize other aspects of the Starter framework as needed.

## Complete Example

Here's the complete test implementation that forms the foundation for future plugin testing:

```KOTLIN
import com.intellij.driver.sdk.waitForIndicators
import com.intellij.ide.starter.ci.CIServer
import com.intellij.ide.starter.ci.NoCIServer
import com.intellij.ide.starter.di.di
import com.intellij.ide.starter.driver.engine.runIdeWithDriver
import com.intellij.ide.starter.models.IdeInfo
import com.intellij.ide.starter.models.TestCase
import com.intellij.ide.starter.plugins.PluginConfigurator
import com.intellij.ide.starter.project.GitHubProject
import com.intellij.ide.starter.runner.Starter
import com.intellij.tools.ide.starter.product.idea.ultimate.IdeaUltimate
import org.junit.jupiter.api.Test
import org.junit.jupiter.api.fail
import org.kodein.di.DI
import org.kodein.di.bindSingleton
import java.nio.file.Path
import kotlin.time.Duration.Companion.minutes

class PluginTest {
  init {
    di = DI {
      extend(di)
      bindSingleton<CIServer>(overrides = true) {
        object : CIServer by NoCIServer {
          override fun reportTestFailure(
            testName: String,
            message: String,
            details: String,
            linkToLogs: String?
          ) {
            fail { "$testName fails: $message. \n$details" }
          }
        }
      }
    }
  }
  @Test
  fun simpleTest() {
    Starter.newContext(
      "testExample",
      TestCase(
        IdeInfo.IdeaUltimate,
        GitHubProject.fromGithub(
          branchName = "master",
          repoRelativeUrl = "JetBrains/ij-perf-report-aggregator"
        )
      ).withVersion(checkNotNull(System.getProperty("ide.test.version")))
    ).apply {
      val pathToPlugin = checkNotNull(System.getProperty("path.to.build.plugin"))
      PluginConfigurator(this).installPluginFromPath(Path.of(pathToPlugin))
    }.runIdeWithDriver().useDriverAndCloseIde {
      waitForIndicators(5.minutes)
    }
  }
}
```

This test provides a robust foundation for more elaborate tests by:

* Downloading and opening a real project.

* Starting the IDE with a plugin installed.

* Waiting for all background processes to complete.

* Monitoring for exceptions and freezes.

* Performing a shutdown.

Example integration tests are available in the [ide-starter-examples](https://github.com/JetBrains/ide-starter-examples/tree/main) repository.


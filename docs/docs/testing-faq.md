# Testing FAQ

This page lists a number of common questions/issues and techniques useful for testing plugins.

Note: Testing Tutorial and Code Samples

Check out [this step-by-step tutorial](writing-tests-for-plugins.html) teaching how to write and run automated tests for a custom language plugin.

Also, code samples
[comparing_string_references_inspection](https://github.com/JetBrains/intellij-sdk-code-samples/tree/main/comparing_string_references_inspection)
and [conditional_operator_intention](https://github.com/JetBrains/intellij-sdk-code-samples/tree/main/conditional_operator_intention) demonstrate using tests.

## Useful Classes

* [UsefulTestCase](https://github.com/JetBrains/intellij-community/tree/idea/263.7307.200/platform/testFramework/src/com/intellij/testFramework/UsefulTestCase.java)

* [PlatformTestUtil](https://github.com/JetBrains/intellij-community/tree/idea/263.7307.200/platform/testFramework/src/com/intellij/testFramework/PlatformTestUtil.java)

* [CodeInsightTestUtil](https://github.com/JetBrains/intellij-community/tree/idea/263.7307.200/platform/testFramework/src/com/intellij/testFramework/fixtures/CodeInsightTestUtil.java)

* [EditorTestUtil](https://github.com/JetBrains/intellij-community/tree/idea/263.7307.200/platform/testFramework/src/com/intellij/testFramework/EditorTestUtil.java)

* [PsiTestUtil](https://github.com/JetBrains/intellij-community/tree/idea/263.7307.200/platform/testFramework/src/com/intellij/testFramework/PsiTestUtil.java)

* [VfsTestUtil](https://github.com/JetBrains/intellij-community/tree/idea/263.7307.200/platform/testFramework/src/com/intellij/testFramework/VfsTestUtil.java)

* [IoTestUtil](https://github.com/JetBrains/intellij-community/tree/idea/263.7307.200/platform/testFramework/src/com/intellij/openapi/util/io/IoTestUtil.java)

* [IndexingTestUtil](https://github.com/JetBrains/intellij-community/tree/idea/263.7307.200/platform/testFramework/src/com/intellij/testFramework/IndexingTestUtil.kt)

* [LeakHunter](https://github.com/JetBrains/intellij-community/tree/idea/263.7307.200/platform/testFramework/common/src/LeakHunter.java)

### UI

See the [plugin UI test example](integration-tests-ui.html#plugin-ui-test-example) for an end-to-end UI integration test that installs and exercises a plugin.

* [ProjectViewTestUtil](https://github.com/JetBrains/intellij-community/tree/idea/263.7307.200/platform/testFramework/src/com/intellij/testFramework/ProjectViewTestUtil.java)

* [TestLookupElementPresentation](https://github.com/JetBrains/intellij-community/tree/idea/263.7307.200/platform/testFramework/src/com/intellij/testFramework/fixtures/TestLookupElementPresentation.java)

* [IconTestUtil](https://github.com/JetBrains/intellij-community/tree/idea/263.7307.200/platform/testFramework/src/com/intellij/ui/IconTestUtil.java)

* [TreeTestUtil](https://github.com/JetBrains/intellij-community/tree/idea/263.7307.200/platform/testFramework/src/com/intellij/ui/tree/TreeTestUtil.java)

* [EdtTestUtil](https://github.com/JetBrains/intellij-community/tree/idea/263.7307.200/platform/testFramework/common/src/EdtTestUtil.java)

## Issues

### Unresolved test-framework dependencies

Tip: Configuring Test Frameworks (2024.2+)

For platform fixture tests using the IntelliJ Platform Gradle Plugin, declare all required [test-framework dependencies](tools-intellij-platform-gradle-plugin-dependencies-extension.html#testing) explicitly.
This does not apply to Starter/Driver UI tests in the built-in `testUi` source set, whose test-framework dependencies are configured automatically.

### "No Tests Found" targeting 2021.3+

See [notes](api-changes-list-2021.html#20213).

### How to avoid flaky tests?

Always call `super.tearDown()` inside the `finally {}` block of the test class to avoid leaks and side effects from previously run (failed) tests:

Java:

```JAVA
protected void tearDown() throws Exception {
  try {
    // test specific tear-down calls
  } catch (Exception e) {
    addSuppressedException(e);
  } finally {
    super.tearDown();
  }
}
```

Kotlin:

```KOTLIN
override fun tearDown() {
  try {
    // test specific tear-down calls
  } catch (e: Throwable) {
    addSuppressedException(e)
  } finally {
    super.tearDown()
  }
}
```

Avoid OS-specific assumptions (e.g., filesystem case-sensitivity, hardcoded separator instead of `java.io.File.separator`, default encoding, line endings).

Use ordered collections or [UsefulTestCase.assertUnorderedCollection()](https://github.com/JetBrains/intellij-community/tree/idea/263.7307.200/platform/testFramework/src/com/intellij/testFramework/UsefulTestCase.java).

Code-deferring execution (e.g., via `Application.invokeLater()`) might not run during test execution (and possibly fails in production, too).
Use `Application.invokeLater(runnable, myProject.getDisposed())`.

When targeting 2024.2 or later, see also [How to handle ProjectActivity?](#how-to-handle-projectactivity).

### How to avoid test failure when using resources?

In some situations, added or changed files (e.g. XML DTDs provided by a plugin) are not refreshed in the [Virtual File System](virtual-file-system.html).
In such cases, delete the `test-system/caches` folder in the [sandbox directory](ide-development-instance.html#the-development-instance-sandbox-directory) and try again.

### How to enable DEBUG/TRACE logging?

Provide JVM system properties `idea.log.debug.categories` or `idea.log.trace.categories` to specify logger category name, respectively.
Multiple categories can be set using a comma-separated value list.

Sample Set DEBUG level for categories `com.my.plugin.ui` and `com.my.plugin.backend`:

Kotlin:

```KOTLIN
tasks {
  test {
    systemProperty("idea.log.debug.categories", "com.my.plugin.ui,com.my.plugin.backend")
  }
}
```

Groovy:

```GROOVY
test {
  systemProperty("idea.log.debug.categories", "com.my.plugin.ui,com.my.plugin.backend")
}
```

### How to get separate logs for failing tests?

Set system property `idea.split.test.logs` to `true` to generate separate test log files in the `splitTestLogs` subdirectory for failing tests (WARN/ERROR level messages).

## Techniques

### How to mark test-only elements in production code?

Annotate with [@TestOnly](https://github.com/JetBrains/java-annotations/tree/24.0.0/common/src/main/java/org/jetbrains/annotations/TestOnly.java), usages will be highlighted via inspection JVM languages | Test-only usage in production code.

To mark members whose visibility is higher than necessary to be used from tests, use [@VisibleForTesting](https://github.com/JetBrains/java-annotations/tree/24.0.0/common/src/main/java/org/jetbrains/annotations/VisibleForTesting.java)

### How to run tests for all files in a directory?

Use [FileBasedTestCaseHelper](https://github.com/JetBrains/intellij-community/tree/idea/263.7307.200/platform/testFramework/src/com/intellij/testFramework/FileBasedTestCaseHelper.java), please see its Javadoc for instructions.

### How to modify setup on a per-test basis?

Use `UsefulTestCase.getTestName()` or create a custom annotation which can be checked via `UsefulTestCase.annotatedWith()`.

### How to run a performance test?

Use [PlatformTestUtil.startPerformanceTest()](https://github.com/JetBrains/intellij-community/tree/idea/263.7307.200/platform/testFramework/src/com/intellij/testFramework/PlatformTestUtil.java) to assert machine-adjusted metrics.

### How to dispatch pending UI events?

Use [PlatformTestUtil.dispatchAllInvocationEventsInIdeEventQueue()](https://github.com/JetBrains/intellij-community/tree/idea/263.7307.200/platform/testFramework/src/com/intellij/testFramework/PlatformTestUtil.java).

### How to disable stderr logging?

Use [DefaultLogger.disableStderrDumping()](https://github.com/JetBrains/intellij-community/tree/idea/263.7307.200/platform/util/src/com/intellij/openapi/diagnostic/DefaultLogger.java) passing `getTestRootDisposable()`.

### How to register a resource (DTD, XSD) temporarily?

Use [ExternalResourceManagerExBase.registerResourceTemporarily()](https://github.com/JetBrains/intellij-community/tree/idea/263.7307.200/xml/xml-psi-impl/src/com/intellij/javaee/ExternalResourceManagerExBase.kt) passing `getTestRootDisposable()`.

### How to replace a component/service in tests?

Provide dedicated test implementation via `testServiceImplementation` in [service declaration](plugin-services.html#declaring-a-service), or use [ServiceContainerUtil](https://github.com/JetBrains/intellij-community/tree/idea/263.7307.200/platform/testFramework/common/src/ServiceContainerUtil.kt).

### How to replace extension points in tests?

Use [ExtensionTestUtil](https://github.com/JetBrains/intellij-community/tree/idea/263.7307.200/platform/testFramework/src/com/intellij/testFramework/ExtensionTestUtil.kt).

### How to wait for a specified amount of time?

If possible, use the [How to wait for condition with timeout?](#how-to-wait-for-condition-with-timeout) approach.
Otherwise, call `com.intellij.util.TimeoutUtil.sleep()`.

### How to wait for condition with timeout?

Use [WaitFor](https://github.com/JetBrains/intellij-community/tree/idea/263.7307.200/platform/util/src/com/intellij/util/WaitFor.java).

### How to test a JVM language?

Plugins supporting a JVM language may require JDK and language standard library to be set up in a test project, so that classes like `java.lang.String` can be correctly resolved during tests.
Tests extending [LightJavaCodeInsightFixtureTestCase](https://github.com/JetBrains/intellij-community/tree/idea/263.7307.200/java/testFramework/src/com/intellij/testFramework/fixtures/LightJavaCodeInsightFixtureTestCase.java) use one of the mock JDKs in the [Java plugin](https://github.com/JetBrains/intellij-community/tree/idea/263.7307.200/java) sources (notice `mockJDK-$JAVA_VERSION$` directories).
These JAR files are not available in plugin project dependencies, so the IntelliJ Platform sources must be checked out to the machine running the tests, and sources' location must be provided to the test framework.
It's done by setting the `idea.home.path` system property to the absolute path of the checked-out sources in the `test` task configuration:

Kotlin:

```KOTLIN
test {
  systemProperty("idea.home.path", "/path/to/intellij-community-sources")
}
```

Groovy:

```GROOVY
test {
  systemProperty "idea.home.path", "/path/to/intellij-community-sources"
}
```

The default JDK version used by the test framework depends on the target platform version and is the latest supported version.
The easiest way to change the JDK version to a custom one is by overriding `LightJavaCodeInsightFixtureTestCase.getProjectDescriptor()` and using one of the predefined project descriptors in `LightJavaCodeInsightFixtureTestCase`.
If a project descriptor requires more customizations, its `getSdk()` method can use one of the [IdeaTestUtil.getMockJdk*()](https://github.com/JetBrains/intellij-community/tree/idea/263.7307.200/java/testFramework/shared/src/com/intellij/testFramework/IdeaTestUtil.java) methods.

Sometimes, testing a JVM language requires adding standard or other libraries to a test project.
If a required library is available in the Maven repository, use [MavenDependencyUtil](https://github.com/JetBrains/intellij-community/tree/idea/263.7307.200/java/testFramework/shared/src/com/intellij/testFramework/fixtures/MavenDependencyUtil.java), e.g.:

```JAVA
MavenDependencyUtil.addFromMaven(model,
    "org.jetbrains.kotlin:kotlin-stdlib:1.6.10");
```

For [light tests](light-and-heavy-tests.html), use convenience method [DefaultLightProjectDescriptor.withRepositoryLibrary()](https://github.com/JetBrains/intellij-community/tree/idea/263.7307.200/java/testFramework/src/com/intellij/testFramework/fixtures/DefaultLightProjectDescriptor.java)
and [JavaModuleFixtureBuilder.addMavenLibrary()](https://github.com/JetBrains/intellij-community/tree/idea/263.7307.200/java/testFramework/src/com/intellij/testFramework/builders/JavaModuleFixtureBuilder.java) for [heavy tests](light-and-heavy-tests.html).

If a required library is an unpublished JAR file, use [PsiTestUtil.addLibrary()](https://github.com/JetBrains/intellij-community/tree/idea/263.7307.200/platform/testFramework/src/com/intellij/testFramework/PsiTestUtil.java) or `addProjectLibrary()` method and the JAR file path, e.g.:

```JAVA
PsiTestUtil.addLibrary(model,
    "internal-library", getTestDataPath(), "internal-library-2.0.jar");
```

### 

How to handle `ProjectActivity`?

[ProjectActivity](https://github.com/JetBrains/intellij-community/tree/idea/263.7307.200/platform/core-api/src/com/intellij/openapi/startup/StartupActivity.kt) is no longer awaited when opening a project in tests.
If tests depend on some job done in `ProjectActivity` (e.g., automatic project re-import), implement a dedicated [event/listener](messaging-infrastructure.html) and wait for it explicitly.
As a workaround, use [StartupActivityTestUtil.waitForProjectActivitiesToComplete()](https://github.com/JetBrains/intellij-community/tree/idea/263.7307.200/platform/testFramework/src/com/intellij/testFramework/StartupActivityTestUtil.kt).

### How to handle indexing?

Indexing is now run asynchronously in a background thread.
Use [IndexingTestUtil.waitUntilIndexesAreReady()/suspendUntilIndexesAreReady()](https://github.com/JetBrains/intellij-community/tree/idea/263.7307.200/platform/testFramework/src/com/intellij/testFramework/IndexingTestUtil.kt)
to wait for fully populated indexes.

Note: Something missing?

If a topic is not covered in the above sections,
let us know via the Feedback widget displayed on the right,
or [other channels](getting-help.html#problems-with-the-guide).

Be specific about the topics and reasons for adding them and leave your email in case we need
more details. Thanks for your feedback!


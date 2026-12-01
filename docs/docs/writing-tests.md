# Writing Tests

Note: Testing Tutorial and Code Samples

Check out [this step-by-step tutorial](writing-tests-for-plugins.html) teaching how to write and run automated tests for a custom language plugin.

Also, code samples
[comparing_string_references_inspection](https://github.com/JetBrains/intellij-sdk-code-samples/tree/main/comparing_string_references_inspection)
and [conditional_operator_intention](https://github.com/JetBrains/intellij-sdk-code-samples/tree/main/conditional_operator_intention) demonstrate using tests.

Tip: Configuring Test Frameworks (2024.2+)

For platform fixture tests using the IntelliJ Platform Gradle Plugin, declare all required [test-framework dependencies](tools-intellij-platform-gradle-plugin-dependencies-extension.html#testing) explicitly.
This does not apply to Starter/Driver UI tests in the built-in `testUi` source set, whose test-framework dependencies are configured automatically.

In most cases, once the necessary files are copied to the test project and loaded into the in-memory editor, writing the test itself involves invoking the plugin code and has few dependencies on the test framework.

However, for many common cases, the framework provides helper methods that can make testing easier:

* `type()` simulates the typing of a character or string into the in-memory editor.

* `performEditorAction()` simulates the execution of an action in the in-memory editor context.

* `complete()` simulates code completion invocation and returns the list of lookup elements displayed in the completion list (or `null` if the completion had no suggestions or one suggestion which was auto-inserted).

* `findUsages()` simulates the invocation of Find Usages and returns the found usages.

* `findSingleIntention()` in combination with `launchAction()` simulate the invocation of an intention action or inspection quick fix with the specified name.

* `renameElementAtCaret()` or `rename()` simulate the execution of a rename refactoring.

To compare the results of executing the action with the expected results, use the `checkResultByFile()` method.
The file with the expected results can also contain [markup](test-project-and-testdata-directories.html#special-markup) to specify the expected caret position or selected text range.
Suppose the tested action modifies multiple files (a project-wide refactoring, for example).
In that case, compare an entire directory under the test project with the expected output using `PlatformTestUtil.assertDirectoriesEqual()`.

See [Useful Classes](testing-faq.html#useful-classes) for other common testing functionality.


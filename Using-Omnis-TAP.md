## OmnisTAP window
In the Omnis IDE, tests are access and run in the **OmnisTAP** window that is available under **TAP** -> **OmnisTAP**.

![OmnisTAP Overview](https://github.com/suransys/omnistap/blob/master/images/omnistap_overview.png)

In the top left of this window is a menu to select a library. Below are two lists and an output area. The left list shows all the test classes in the selected library sorted alphabetically. If the test class following the naming convention of a leading underscore, the test method will be displayed without the leading underscore so you see the names of your tested classes.

Select a test class. The list to the right will show test methods in that class. The methods will omit the test prefix for unit or integration and show the type using an icon. Unit tests are sorted first, then integration. The secondary sort is alphabetical. You can double-click a test method to open it in a method editor.

Check one or more classes to run their tests. Click **Run Tests** to run all the selected tests. If the whole run passes, the output will be green. If one or more assertions fail, the output will be red.

***
**TIP:** When running tests in the IDE that use the mocker, consider closing the Studio Browser. The mocker creates and deletes a testing subclass. The Studio Browser, if open, will redraw when the class is added and again when its removed. This can slow down the test run significantly.
***

Test methods that pass completely will display the method and the total number of assertions. Click the method to expand it. Under a method assertions will be grouped using the `$cinst.$when()` statements in the test methods. Any assertions found before the first `$cinst.$when()` are under a **Default** group.

Click a group to expand it and see the assertion descriptions.

If a test fails, the test and any groups containing a failing assertion are automatically expanded to show the failures.

You can click the **TAP** tab to see raw TAP output. This output can be selected and copied but not changed.

You can view all tests for a library by selecting **<all>** in the left list. Tests are displayed as `[test class]/[test method]` and sorted by method name. This matches the output and execution order for tests run from the command line. This sort order helps to debug a test that fails when run in conjunction with a previous test.

## Keyboard shortcuts

macOS | Windows | Command | Context | Requirements
----- | ------- | ------- | ------- | ------------
command-option-z | ctrl-alt-z | Open OmnisTAP | Anywhere | None
command-r | ctrl-r | Run the tests selected in the OmnisTAP window | Anywhere | The OmnisTAP window is open and one or more tests are checked
command-shift-d | ctrl-shift-d | Opens a method editor for the selected test class | The OmnisTAP window | A test class is selected
command-shift-r | ctrl-shift-r | Runs all tests for the current test class | A method editor for a test class | None
command-option-r | ctrl-alt-r | Runs the current test method  | A method editor for a test class | Studio 8.1.5 or later
command-shift-j | ctrl-shift-j | Jumps to the counterpart for a class and its test | A method or class editor | From a production class, none; from a test class it must be named _[production class] and [production class] exists; under Omnis Studio 8.1.5 and later an attempt will be made to jump to a specific corresponding method if the OmnisTAP naming conventions are followed
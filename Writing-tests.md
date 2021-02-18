# Test arena and test parent

The testing suite creates a domain object "test-arena" before each test. Everything that happens inside the test must happen in this object. For example, if you need to create an object for testing, create it inside test arena. After each test, the test arena is deleted and recreated.

The suite also has a parent widget which should be the parent of all widgets created inside a test. Same thing as the test arena, created before each test and deleted after each test.

# Keyboard navigation

## Widgets
* TAB - next widget
* SHIFT+TAB - previous widget
* ENTER - press the auto button of current widget. For dialogs it's usually the OK button.
* SPACE - interact with currently focused widget. Button = press. Checkbox = toggle. Combobox = expand. Etc.
* ESCAPE - close current widget.

## Views
* DOWN - navigate below current item. When reached last item in view, this does NOT wrap back to top.
* RIGHT - expand current item and start navigating through it's children.

## Exclusive buttons/checkboxes
* UP/DOWN - go up or down the group of exclusive buttons. Movement doesn't wrap at either ends.
* LEFT/RIGHT - if your elements are laid out horizontally.
* You can't toggle buttons/checks. Navigating from one element to another toggles the destination.
* Note that exclusive buttons have to be setup in a very specific way for keyboard navigation to work. They have to be inside the same parent, need to call setAutoExclusive(true) on all of them AND they have to be added to a QButtonGroup. Just adding to QButtonGroup and calling setExclusive() stops keyboard navigation from working.

# Finding widgets

While testing you might need to find a particular widget to interact with it. One option is to tab a certain amount of times to it but you can also do it like this:

`widget->findChild<WidgetClass *>()` - to get children of some widget. For example when you've called some f-n that opens a dialog, but the f-n doesn't return pointer to dialog.

Using UI text in tests - you might need to reference UI text in tests, for example to find a button in a dialog by it's label. You also don't want to duplicate UI text in your source or translation. In that case create a variable that stores that text and use it in both the test and the UI code. See this [PR](https://github.com/altlinux/admc/pull/146) for reference on how to do this. Remember to surround the translated variable with "tr()" call! Otherwise it won't translate.

# Misc

`QVERIFY(QTest::qWaitForWindowExposed(find_dialog, 1000));` - this must be called after a new widget becomes active, for example after a dialog is opened. If you don't call this, then code afterwards may perform keyboard clicks or other actions before the widget gets focus.

`QVERIFY()` - this works weirdly because it is supposed to end the test if it fails to verify, but it only does this if it is called within the scope of the test. If it's called by another function (called within the test), then test will continue (but will still fail). Fine to use either way wherever you want to, just that remember this point so that you are not surprised when test output is weird due to one condition failing and the test continuing.

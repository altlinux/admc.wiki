Tests create an object called "test-arena". Everything that happens inside the test must happen in this object.

Keyboard navigation through widgets:
* TAB - next widget
* SHIFT+TAB - previous widget
* ENTER - press the auto button of current widget. For dialogs it's usually the OK button.
* SPACE - interact with currently focused widget. Button = press. Checkbox = toggle. Combobox = expand. Etc.
* ESCAPE - close current widget.

Keyboard navigation through item view:
* DOWN - navigate below current item. When reached last item in view, this does NOT wrap back to top.
* RIGHT - expand current item and start navigating through it's children.

Keyboard navigation through exclusive buttons/checkboxes:
* UP/DOWN - go up or down the group of exclusive buttons. Movement doesn't wrap at either ends.
* LEFT/RIGHT - if your elements are laid out horizontally.
* You can't toggle buttons/checks. Navigating from one element to another toggles the destination.
* Note that exclusive buttons have to be setup in a very specific way for keyboard navigation to work. They have to be inside the same parent, need to call setAutoExclusive(true) on all of them AND they have to be added to a QButtonGroup. Just adding to QButtonGroup and calling setExclusive() stops keyboard navigation from working.

`QApplication::setActiveWindow(widget)` - Use to switch to a new widget. Sometimes Qt switches by default and sometimes it doesn't so always do it manually just in case.

`wait_for_widget_exposed()` - this must be called after a new widget becomes active, for example after a dialog is opened. If you don't call this, then code afterwards may perform keyboard clicks or other actions before the widget gets focus.

`widget->findChild<WidgetClass *>()` - to get children of some widget. For example when you've called some f-n that opens a dialog, but the f-n doesn't return pointer to dialog.

Using UI text in tests - you might need to reference UI text in tests, for example to find a button in a dialog by it's label. You also don't want to duplicate UI text in your source or translation. In that case create a variable that stores that text and use it in both the test and the UI code. See this [PR](https://github.com/altlinux/admc/pull/146) for reference on how to do this. Remember to surround the translated variable with "tr()" call! Otherwise it won't translate.

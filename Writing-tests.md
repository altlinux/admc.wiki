Tests create an object called "test-arena". Everything that happens inside the test must happen in this object.

Keyboard navigation through widgets:
* TAB - next widget
* BACKSPACE - previous widget
* ENTER - press the auto button of current widget. For dialogs it's usually the OK button.
* SPACE - interact with currently focused widget. Button = press. Checkbox = toggle. Combobox = expand. Etc.
* ESCAPE - close current widget.

Keyboard navigation through item view:
* DOWN - navigate below current item. When reached last item in view, this does NOT wrap back to top.
* RIGHT - expand current item and start navigating through it's children

`QApplication::setActiveWindow(widget)` - Use to switch to a new widget. Sometimes Qt switches by default and sometimes it doesn't so always do it manually just in case.

`wait_for_widget_exposed()` - this must be called after a new widget becomes active, for example after a dialog is opened. If you don't call this, then code afterwards may perform keyboard clicks or other actions before the widget gets focus.

`widget->findChild<WidgetClass *>()` - to get children of some widget. For example when you've called some f-n that opens a dialog, but the f-n doesn't return pointer to dialog.

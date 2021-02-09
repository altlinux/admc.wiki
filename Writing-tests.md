Tests create an object called "test-arena". Everything that happens inside the test must happen in this object.

`QApplication::setActiveWindow(widget)` - Use to switch to a new widget. Sometimes Qt switches by default and sometimes it doesn't so always do it manually just in case.

Press SPACE instead of ENTER to click on current button. For example, if you've got a dialog with OK and cancel buttons plus some buttons inside it, you can't press inside buttons with ENTER because ENTER always presses OK button.

`wait_for_widget_exposed()` - this must be called after a new widget becomes active, for example after a dialog is opened. If you don't call this, then code afterwards may perform keyboard clicks or other actions before the widget gets focus.

`widget->findChild<WidgetClass *>()` - to get children of some widget. For example when you've called some f-n that opens a dialog, but the f-n doesn't return pointer to dialog.

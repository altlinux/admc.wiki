`QApplication::setActiveWindow(widget)` - Use to switch to a new widget. Sometimes Qt switches by default and sometimes it doesn't so always do it manually just in case.

Press SPACE instead of ENTER to click on current button. For example, if you've got a dialog with OK and cancel buttons plus some buttons inside it, you can't press inside buttons with ENTER because ENTER always presses OK button.

`-eventdelay` seems to mess things up at values below 20. So either omit this option for zero delay or use a high enough delay. Specifically, it messes up order of events. If there's dialog A, which opens dialog B, tabbing through widgets after dialog B is opened tabs through widgets in dialog A. Seems like focus event for focusing on dialog B arrives late.

`widget->findChild<WidgetClass *>()` - To get children of some widget. For example when you've called some f-n that opens a dialog, but the f-n doesn't return pointer to dialog.

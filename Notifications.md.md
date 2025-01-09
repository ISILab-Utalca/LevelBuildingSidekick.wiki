To display notifications in the tool use the LBSMainWindow's MessageNotify static function:

`public static void MessageNotify(string message, LogType logType = LogType.Log, int duration = 2)`
* _message_: text that'll be shown on screen.
* _logType_: the type of message, it affects the icon displayed.
* _duration_: the duration in seconds of the message before it fades out and it's deleted.


Use example:

`LBSMainWindow.MessageNotify("[ISI Lab] Warning: You don't have any layer selected.", LogType.Warning, 2);`
Tool notifications for the user are sent using the LBSMainWindow's MessageNotify static function:

> public static void MessageNotify(string message, LogType logType = LogType.Log, int duration = 2)
message: text that'll be shown on screen.
logType: the type of message, it affects the icon displayed.
duration: the duration in seconds of the message before it fades out and it's deleted.


example:

LBSMainWindow.MessageNotify("[ISI Lab] Warning: You don't have any layer selected.", LogType.Warning, 2);
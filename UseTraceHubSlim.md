# Trace Hub Slim

Trace Hub Slim is obviously a slim version of Trace Hub, containing only 1 Web page, and no built-in authentication. If you are developing some intranet applications, and you are sure that the trace messages won't contain sensitive information, and you may even restricted access through white list IP addresses, you might be interested in using Trace Hub Slim.

Trace Hub Slim allow anonymous access, so in app.config of the application using HubTraceListener, you just need to set the apiuser as "anonymous", the listener could write traces to the Hub; in Fonlow.TraceHubConsole.exe.config, set loggingHub_Username as "anonymous", the Console could receive traces pushed from the Hub.
The development is currently based on Microsoft .NET Framework 4.5 and 4.6.1.

**Development config:**
* Windows 7 and above
* IIS 7.5 and above
* Visual Studio 2015 
* .NET Framework 4.5 and 4.6.1
* ASP.NET Web API / MVC
* SignalR
* [Essential.Diagnostics](https://essentialdiagnostics.codeplex.com/)

**Remarks:**
Since SignalR wraps a few transports for 2-way communications between client and server, and WebSockets by default is only available in Windows 8 or above, and IIS 8 or above, therefore, testing on Windows 7 is also important to ensure the performance of the system. And since TraceHub is fast enough in Windows 7, it is a few times faster in Windows 8 or above with WebSockets. For more details, please check [Tests_Stress](Stress Tests).

## [Tests](Tests)

## [Known Issues](Known Issues)
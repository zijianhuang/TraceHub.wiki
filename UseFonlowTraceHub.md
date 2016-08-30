# Use Fonlow.TraceHub

This is an ASP.NET MVC / Web API project, and currently the auth is utilizing ASP.NET Identity 2. You have a choice to use the existing auth system, or the one coming with this project. Because by the nature of TraceHub, there will probably just a few technical users would be using it. To make things simple, using the Identity system coming with this project could be a good choice.

## Security

While TraceHub is heavily utilizing SignalR, the Security of SignalR is governed by ASP.NET Identity 2 also used in Web API. And the role of the SignalHub is always "API", as illustrated in the following code snippet:

```c#
    [Microsoft.AspNet.SignalR.Authorize(Roles = "API")]
    [Microsoft.AspNet.SignalR.Hubs.HubName("loggingHub")]
    public class LoggingHub : Hub<ILoggingClient>, ILogging
```

## Database
By default, TraceHub is using ASP.NET Identity 2, since the Web service was developed on top of ASP.NET Web API and MVC. Officially TraceHub supports MS SQL and MySql/MariaDB through Entity Framework, while you should be able to change Web.config to support SQL Express, SQL Compact without modifying source codes.

If you like to use existing Identity database shared by multiple applications, you just need to add a new role called “API” to table aspnetroles, and then add a user with this role. Please note, role name is case sensitive.

**Remarks:**

In version 2 or up, more authentication mechanisms may be added so the ASP.NET Identity database might not be needed. Or you can just add your favorite auth mechanisms. 

## Deployment

1. Ensure .NET Framework 4.5 or above is available.
2. Create a Website called MyTraceHub for example.
3. Ensure ASP.NET Identity 2 database is available, and at least [one user of role "API" is created](CreateApiUsers).
4. Modify connection string definition in Web.config named "DefaultConnection".
 
**Remarks:**
The steps described here is quite rough, however, presuming you have done deployments of ASP.NET MVC/Web API and WCF many times.

## Write Trace to TraceHub

The preferred way is to [Use Fonlow.HubTraceListener](UseFonlowHubTraceListener) by your service applications.

## Trace Display Format

By default, the Web page displays 4 columns:

1. Trace event type.
2. Event time. The Web page displays event time in local timezone of the computing device. In PC, mouse hovering the time cell will result in displaying event time UTC.
3. Origin of the event. This is value of the instanceId attribute of the HubTraceListener config.
4. Trace message. This is formatted by HubTraceListener according to [the template attribute](http://essentialdiagnostics.codeplex.com/wikipage?title=TraceFormatter). Therefore, generally in the template attribute you don't need to include EventType, and one of the time parameters. 
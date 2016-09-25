# Make Your Own Trace Hub

TraceHub and TraceHub Slim are already good for most scenarios of centralized logging, out of the box. As you have reviewed the sources codes, having a centralized logging is much easier than you would had thought. And the whole design of TraceHub is to make things fast, simple, robust and flexible.

If you have already some ASP.NET Websites, either on IHttpHandler, WebForms, MVC or SPA etc., you could easily inject the TraceHub functionality to one of the Websites in operation, then all your Websites and services could share the same TraceHub hosted in the Website, and your own TraceHub could utilize existing authentication/authorization mechanisms.

## The NuGet way

The key components of TraceHub had been made NuGet packages, so you may save a few steps when customizing your Web application.

1. [Fonlow.TraceHub.Core](https://www.nuget.org/packages/Fonlow.TraceHub.Core/)
2. [Fonlow.TraceHub](https://www.nuget.org/packages/Fonlow.TraceHub/)
3. [Fonlow.TraceHub.Slim](https://www.nuget.org/packages/Fonlow.TraceHub.Slim/)

A few demo ASP.NET Web projects have been created at [MyTraceHub](https://github.com/tracehub/MyTraceHub), utilizing these packages. 

To ensure SignalR Hub is instantiated, make sure you add a class like this one:

```c#
using System;
using System.Collections.Generic;
using System.Linq;
using Microsoft.Owin;
using Owin;

[assembly: OwinStartup(typeof(MySimpleWeb.Startup))]

namespace MySimpleWeb
{
    public partial class Startup
    {
        public void Configuration(IAppBuilder app)
        {
            app.MapSignalR();
        }
    }
}

```

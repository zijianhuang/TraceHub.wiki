# Make Your Own Trace Hub

TraceHub and TraceHub Slim are already good for most scenarios of centralized logging, out of the box. As you have reviewed the sources codes, having a centralized logging is much easier than you would had thought. And the whole design of TraceHub is to make things fast, simple, robust and flexible.

If you have already some ASP.NET Websites, either on IHttpHandler, WebForms, MVC or SPA etc., you could easily inject the TraceHub functionality to one of the Website, then all your Websites and services could share the same TraceHub hosted in the Website, and your own TraceHub could utilize existing authentication/authorization mechanisms.

Project Fonlow.TraceHubSlim is already a good example.

**Steps:**
1. In your nominated ASP.NET Website project, import NuGet packages: Microsoft.AspNet.SignalR. And this will import multiple packages associated.
2. Update the packages to the latest, such as Microsoft.Owin 3.0.1, jQuery 3.1.0 etc.
3. In your nominated ASP.NET Website project, reference to Fonlow.TraceHub.Core.dll and Fonlow.TraceHub.Common.dll
4. In your authentication mechanism compatible with Microsoft.AspNet.SignalR.AuthorizeAttribute, System.Web.Mvc.AuthorizeAttribute or System.Web.Http.AuthorizeAttribute , add a role named "api" and add a user associated with this role.
5. Build and deploy.


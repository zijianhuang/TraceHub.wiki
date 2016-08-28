# Trace Hub Slim

Trace Hub Slim is obviously a slim version of Trace Hub, containing only 1 Web page, and no built-in authentication. If you are developing some intranet applications, and you are sure that the trace messages won't contain sensitive information, and you may even restricted access through whitelisted IP addresses, you might be interested in using Trace Hub Slim.

## Server Settings

The typical settings of Trace Hub Slim is like this:
```xml
  <appSettings>
    <add key="loggingHub_Anonymous" value="true"/>
	<add key="loggingHub_AllowedIpAddresses" value="12.123.223.123, 12.33.227,134"/>
  </appSettings>
```

**loggingHub_AllowedIpAddresses** is to allow clients from these IP addresses to upload trace messages. The upload requests from other clients will then be ignored. Please note, this has nothing to do with whilelisted IP addresses of HTTP connections.

To restrict client accesses to TraceHub, you may refer to [IP Security of IIS](https://www.iis.net/configreference/system.webserver/security/ipsecurity). Obviously the IP addresses defined by IP Security of IIS should cover what defined in loggingHub_AllowedIpAddresses, otherwise, no transportation of SignalR could be established in the first place.

**Hints:**

If you don't defined loggingHub_AllowedIpAddresses, all client connections accepted by the Web server will be able to upload trace messages. The demo Website http://tracehubslim.fonlow.com utilizing loggingHub_AllowedIpAddresses allows only connections from the same zone of fonlow.com to upload traces, while allowing people around the world to see the demo traces pushed every 1 second.

## Client Settings

### HubTraceListener

In app.config of the application using HubTraceListener, you just need to set the **apiuser** as "anonymous", the listener could write traces to the Hub; 

### TraceHub Console

in Fonlow.TraceHubConsole.exe.config, set **loggingHub_Username** as "anonymous", the Console could receive traces pushed from the Hub.
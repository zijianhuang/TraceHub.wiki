# Release Notes

The branching strategy of this project is Trunk based, while feature branches may be occasionally used. And the HEAD of the trunk (master) is generally good enough for production, while you may pick one of the release tags to build for your own uses. Most of the frequent changes/fixes/improvements since version 1 are done at the Web UI level upon HTML, CSS and JavaScript scripts, while the binary files remain relatively stable.

### HEAD

* loggingHub_AllowedIpAddresses of appSettings supports IP address ranges and subnet.
* Clicking on the origin button will toggle the view of trace message from HTML span to HTML pre so line breaks in trace messages could be displayed.
* Add a Clients button to display info of SignalR clients, and the info is displayed as a trace message.
* Support more app settings as described in this example: 
```xml
  <appSettings>
    <!--Whether some advanced functions like the Clients button will be shown in the nav bar of the Web page.-->
    <add key="loggingHub_AdvancedMode" value="true"/>
    <!--Max number of traces to be displayed in the Web page in queue. The max value is 10000, and value larger than this will become 10000. The min value is 200.-->
    <add key="loggingHub_ClientBufferSize" value="10"/>
  </appSettings>
```
* 

[Release Notes - HubTraceListener](Release Notes - HubTraceListener)

[Release Notes - TraceHub.Core](Release Notes - TraceHub.Core)  

[Release Notes - TraceHub MVC](Release Notes - TraceHub MVC)

[Release Notes - TraceHub Slim](Release Notes - TraceHub Slim)

### Version 1.1.1

For TraceHub.MVC and TraceHub.Slim

* In Web UI, checkbox by default checked is to always stay with trace messages at the bottom of the Web page, which are the latest. 
* Fixed a bug that prevented the js scripts from running properly in Firefox.

### Version 1.1
For all products

1. In the Web UI, time displayed is HH:mm:ss local time by default; when mouse hovering over the time cell, the cell will expand and display time UTC in full.
2. General Web UI polish.
3. The Core support whitelisted IP addresses to allow a handful of clients to upload traces to TraceHub.
4. Some minor bug fixes.

# Release Notes

The branching strategy of this project is Trunk based development. And the HEAD is generally good enough for production, while you may pick one of the release tags to build for your own uses. Most of the frequent changes/fixes/improvements since version 1 are done at the Web UI level upon HTML, CSS and JavaScript scripts, while the binary files remain relatively stable.

### HEAD

* loggingHub_AllowedIpAddresses supports IP address ranges and subnet.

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

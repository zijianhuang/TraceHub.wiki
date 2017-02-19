## v2.0.0
* Update with Essential.Diagnostics 2.0, and utilize Essential.Diagnostics.core.dll.

## v1.2.2

* Report to TraceHub about its InstanceId so TraceHub MVC or Slim could display the InstanceId in Clients info.

## v1.2.1

* Better handling of trace flooding and ensuring the sending buffer won't exceed the 64KB limit of SignalR transport.
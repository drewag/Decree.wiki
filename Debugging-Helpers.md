Logging
=========

`Logger` to control the printing of diagnostic information

None
-------

The log level defaults to `none` which won't print out anything.

Info
-------

Change the log level to `info` to log out raw requests and responses
with the option to specify a filter to only print out particular
endpoints.

The optional `filter` lets you only log out certain Endpoints in format `<Service>[.<RequestName>]` e.g. `MyService` or `MyService.Endpoint1` for just “Endpoint1” in “MyService”. Set the filter to `nil` to log out all endpoints.



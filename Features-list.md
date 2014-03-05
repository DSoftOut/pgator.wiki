* Daemon running mode. If -daemon|-d flag is passed to the application, then server have to detach itself from a tty. Logging file names are kept in configuration file. Control of the daemon is done via sending posix sygnals.
* PostgreSQL support only.
* GNU/Linux platform (need posix signals to operate).
* JSON-RPC 2.0 support. [Specification description](http://www.jsonrpc.org/specification).
* Additional authorization information kept in HTTP request.
* All strings are kept in UTF-8 encoding.
* Controlable caching of JSON-RPC requests. 
* Multiple SQL servers support.
* SQL server connections managment. Maximum number of connection, retry delay are defined in the application config.
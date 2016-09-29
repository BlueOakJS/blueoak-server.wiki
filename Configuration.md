## SSL
SSL can be enabled through the *ssl* property of the express service configuration.

```json
 "express": {
   "port": "3001",
   "ssl": {
     "key": "certs/server.key",
     "cert": "certs/server.crt",
     "passphrase": "devmode"
   }
 }
```
It supports any of the options supported by [Node's TLS server]( http://nodejs.org/api/tls.html#tls_tls_createserver_options_secureconnectionlistener).  Any file-based options, e.g. *key*, *cert*, *ca*, are resolved relative to the application's root directory.

##Middleware
[Express middleware config](../MiddleWare)

## Clustering
Clustering is supported out of the box.  The number of workers can be configured.  A value of 1 (default) is recommended during development.

```json
{
  "cluster": {
    "maxWorkers": 1
  }
}
```

If *maxWorkers* is negative, the number of workers will be set to the number of cpus/cores on the system, which is recommended in production.

##Swagger
[Swagger config](../Handlers#swagger)

##Logger
[Logger config](../Logging-Service#configuration)

##Crash Dumps
[Crash dump config](../Advanced#crash-dumps)

##Session
[Session config](../Middleware#session)

###All config is loaded through the [config service](../Services#config)


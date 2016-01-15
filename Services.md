A service is a module that can be made available to handlers and other services throughout an app.  A service might seem like an ordinary JavaScript module, but it's different in that it contains lifecycle methods for things like initialization.

Additionally, services make use of dependency injection, making code easier to test.

## Defining Services
Services are placed in the _services_ directory of your application.

At a minimum, a service must export an _init_ method.

```js
exports.init = function() {
}
```

The init method is called when the server starts up.

To access other services, rather than having to require them, they're injected as parameters to the init function.  Dependency injection relies on the variable name to load the correct service.  You may, for example, want to use the logger service to log that the service is starting up.  To do that, add a _logger_ parameter to the init function.

```js
exports.init = function(logger) {
  logger.info('Starting my service');
}
```

### Asynchronous Startup
Suppose your service needs to perform an asynchronous task during startup.  If the last parameter of the _init_ function is named _callback_, startup will be asynchronous.  Any error that occurs during initialization can be passed to the callback to be logged appropriately.

Keep in mind that if the callback is never called, the server won't finish starting.

Example of an asynchronous service.
```js
var fs = require('fs');

var _content
exports.init = function(logger, callback) {
  fs.readFile('/some/file', function(err, data) {
    if (err) {
      return callback(err);
    }
    _content = data.toString();
    callback();
  });
}
```

## Dependencies
Server startup uses dependencies to determine the order to initialize services.  As long as no cycles exist within the dependencies, the server will only initialize a service only after all its dependencies have also been initialized.
A service is a module that can be made available to handlers and other services throughout an app.  A service might seem like an ordinary JavaScript module, but it's different in that it contains lifecycle methods for things like initialization.

Additionally, services make use of dependency injection, making code easier to test.

## Defining Services
Services are placed in the _services_ directory of your application.  The name of the JS file containing the service determines the service's name.

At a minimum, a service must export an _init_ method. Any other functions exported by a service are available to be invoked after startup.

```js
exports.init = function() {

}

exports.doSomething = function() {

}
```

The init method is called when the server starts up.

To access other services, rather than having to require them, they're injected as parameters to the init function.  Dependency injection relies on the variable name to load the correct service.  For example, if you want to use the logger service to log that the service is starting up, add a _logger_ parameter to the init function.

```js
exports.init = function(logger) {
  logger.info('Starting my service');
}
```

### Naming Conventions
JavaScript modules often contain dashes, which cannot be used as a variable name.  To get around that, service names are converted to camelCase.  For example, a service defined in my-server.js can be loaded through a _myService_ parameter.

For convenience, parameter names can be surrounded by underscores.  This is helpful in the case that a parameter dependency-injected during initialization needs to be made available to other functions within a service.

```js
var logger; //will be set after initialization

exports.init = function(_logger_) {
  logger = _logger_;
}

exports.doSomething = function() {
  logger.info('doSomething was called');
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

## Accessing services inside of modules
Suppose you have an ordinary module that's loaded via `require`, and you need to be able to access a service like the logger.
You won't be able to use the dependency-injection mechanism because there's no `init` method.

Instead you can use the global `services` object to get the logger.

```js
    var logger = services.get('logger');
```

However, this can be tricky because a required module will likely be loaded before all the services have initialized.
To better handle that case, a callback can be specified to make the call asynchronous.
The callback won't be called until after the specified module has been initialized.

```js
    services.get('logger', function(logger) {
        logger.info('It worked!');
    });
```

## Launching

### With Nodemon
Nodemon is a good tool to use during development.  It will watch for file changes and restart the application as necessary.  The _--exec_ argument can be used to have nodemon launch the BlueOak server.

`nodemon --exec blueoak-server`

### Programatically

Launch BlueOak server programatically by using `init`.  

```js
var server = require('blueoak-server');

server.init(function(err) {
    if (err) {
        console.warn('Startup failed', err);
    } else {
        console.log('started');
    }
});
```

It's also possible to specify an alternate application directory by specifying the `appDir` option in `init`.

```js
server.init({
    appDir: process.cwd()
}, function(err) {
...
});
```

## Error Handling

### Middleware

Express has a concept of error-handling middleware, which is a special form of middleware that uses 4-arguments instead of 3:

```js
app.use(function(err, req, res, next) {
  ...
});
```

#### Built-in Error Handler
There's a built-in error handler, which upon getting an error will log the stack trace and respond with a 500.

#### Custom Error Handler
To create a custom error handler, first create a js file in the _middleware_ directory that registers the error handler.

```js
exports.init = function (app, logger) {
    app.use(function (err, req, res, next) {
        res.status(500);
    }
}
```

Express requires that error-handling middleware be registered last, after middleware and route handlers.  In order to register the middleware last, there's a special `middleware$` field in the config specifically for error handling middleware.

```json
"express": {
    "middleware": ["csrf", "cors", "session", "body-parser"],
    "middleware$": ["my-error-handler"]
}
```

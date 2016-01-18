Middleware services are special services specifically for express middleware.
Rather than being loaded at server startup based on dependencies,
middleware is explicitly loaded by the middleware service based on the order the middleware is listed in *middleware* property of the config.

```json
"express": {
  "middleware": ["csrf", "cors", "session"]
 }
```

The middleware modules are loaded out of the *middleware* directory of the app.
They're similar to normal services except, like handlers, they can reference the express app through the *app* parameter of the init call.
While middleware services can reference other services using dependency injection, other services won't be able to reference the middleware.

```js
exports.init = function(app, callback) {
   app.use(...);
```

### Built-in Middleware Services

#### CORS

Use CORS to configure Cross-Origin Resource Sharing.  See Node's [CORS module](https://github.com/troygoode/node-cors) for available options.

#### CSRF
Enables origin-based cross site request forgery protection.  Rather than the traditional token-based protection, this checks the browser's [Origin header](http://tools.ietf.org/id/draft-abarth-origin-03.html) against a white list of acceptable hosts to determine whether a given request is allowed.

To configure, specify an array of all the allowed origins.

```json
"csrf": {
    "allowedOrigins": ["http://localhost:3000"]
}
```

#### Session
Enables a cookie-based session.  The session configuration requires one or more keys used to sign the cookie.

```json
"session": {
    "keys": ["sessionkey"]
}
```

Once enabled, the session can be accessed through the request object.  See the [cookie-session](https://github.com/expressjs/cookie-session) documentation for more information.

#### Body parser
Enabled the express [body-parser](https://github.com/expressjs/body-parser) on all routes.

Body parser supports four types: urlencoded, json, raw, text, which each have their own options.
One or more of the types can be enabled by including the appropriate field in the body-parser config.
However, keep in mind that settings like verify and reviver cannot be configured through this service.
If such functions are needed, it's better to write a custom middleware service for that use.

Additionally there might be situations where it's necessary to use different parsers for different routes.
That scenario will require a custom solution.

Example to enable and configure both json and urlencoded parser.

```json
"body-parser": {
  "json": {
    "strict": true
  },

  "urlencoded": {
  }
}
```

#### Monitor
Use the monitor middleware to enable counts and response time calculations on all express endpoints.
It will convert the route to a namespace and record information about the request, including the request type and status code.
For example, a GET request to a route */foo/:bar* will cause a count event to express.GET.foo.bar.status_code.200 and
a timing event to express.GET.foo.bar.response_time.

The prefix used when recording the stats can be configured.  By default it's set to *express*.

```json
"express-monitor": {
  "prefix": "myPrefix"
}
```

Alternatively express monitoring can be enabled on specific routes by using the `express` method of the monitor service.

```js
app.get('/hello', monitor.express('myPrefix'), function(req, res) {
  ...
}
```

### SSL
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
Handlers are a special type of service used for implementing Express routes.  They're are automatically loaded from the *handlers* directory of the application during server startup.

Handlers can either use the Express app directory in order to set up routes, or they can be configured through Swagger.

Like a service, a handler is a module with an init method.  Other services are dependency-injected as parameters of the `init` function, including the express app via the `app` parameter.  An optional callback can be used for asynchronous initialization. 

```js
function(app, callback) {
    ...
}
```

### Express-based routes
Below is an example handler module that registers endpoints on the Express app.

 ```js
 module.exports.init = function(app) {

     app.get('/foo', function(req, res) {
         res.status(200).send('Default Endpoint');
     });

 };

 ```

## Swagger
Swagger is a tool used to describe and document RESTful APIs.
Within BlueOak Server, Swagger can be used to automatically configure Express routes so that it's not necessary to configure route paths within handler code.

Additionally, Swagger can enable validation of request payloads and reduce the amount of code needed.

### Adding a Swagger document to your projects
Swagger documents in JSON format can be placed in the _swagger_ directory within your project.

### Wiring up handlers
When the Swagger doc is loaded, the server will automatically look for a file within the _handlers_ directory with the same base name as the Swagger doc.  E.g., if your projects contains _swagger/endpoints.json_, the server will look for a corresponding handler file in _handlers/endpoint.js_.

For each path defined in the Swagger doc, the server will look for an _operationId_.  The operationId determines the name of the function within the handler that handles requests to the given path.

### Extensions

#### x-handler
This is a path-level custom field that can be used to change the handler file that defines the callback functions.

Normally the callback function will be loaded from a handler file with the same name as the swagger document, e.g. petstore.json will look for functions in the handlers/petstore.js.  If you wish to load a function from a different handler file, specify the name of the handler in "x-handler"

```js
  "paths": {
    "/pets/{id}": {
      "x-handler": "foo", //use callbacks from handlers/foo.js
       ...
    }
  }
```

#### x-middleware
Use to add additional middleware callbacks to a swagger-defined endpoint.  These are registered after any authentication callback and before the main handler callback.

This is a method-specific field.  It can either be a single string, or an array of strings in case more than one callback is needed.

```js
  "paths": {
    "/pets": {
      "get": {
        "x-middleware": ["callback1", "callback2"]
        ...
```

By default it will look for the callback function in the default handler for the given endpoint.  If, however, you wish to load a callback from a different handler, specify the callbacks using the form
handler.function.  For example, using "foo.bar" would register the *bar* function from handlers/foo.js.

### File uploads
TODO

### Limitations

#### Form parameters
No validation is performed on parameters of type _formData_.

#### Data formats
We don't perform additional validation for the _int32_, _int64_, _float_, _double_, and _byte_ formats, although the type (integer, number, string) is still validated.

## Using SSL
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

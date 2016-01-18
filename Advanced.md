## Launching

### With Nodemon
Nodemon is a good tool to use during development.  It will watch for file changes and restart the application as necessary.  The _--exec_ argument can be used to have nodemon launch the BlueOak server.
`nodemon --exec blueoak-server`

### Programatically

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
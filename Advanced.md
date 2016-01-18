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
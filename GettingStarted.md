
### Installing
Once you have Node and NPM installed, first create a directory for your application.

```
$ mkdir myapp
$ cd myapp
```

The easiest way to get started with BlueOak Server is to install it globally through NPM.

`$ npm install -g blueoak-server`

You can test your installation by running the `blueoak-server` command in a shell.

```
info: index.js - Starting blueoak-server v2.0.0 in development mode using Node.js v4.2.4
info: index.js - Clustering is disabled
info: monitor - Monitoring is disabled.
info: auth - Starting auth services
info: express - App is listening on http://:::3000
info: blueoak-server.js - Server started
```

A server is now running on port 3000.  However, since you haven't yet defined any content, you'll get an error message if you browsing to [http://localhost:3000](http://localhost:3000).

### Creating your first project




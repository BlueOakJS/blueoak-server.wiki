Here's an example of a typical directory structure.

```
├── [your_project_name]/
│   ├── index.js <-- optional Main script
│   ├── package.json
|   ├── config/
│   │   ├── default.json
│   ├── handlers/
│   ├── services/
│   ├── middleware/
│   ├── swagger/
```

Here's what happens when you start the BlueOak server for this project:

[[https://github.com/PointSource/blueoak-server/wiki/blob/master/images/startup-algorithm.png|alt= BleuOak server startup algorithm: from files to function]]

(In text:

1. Load from `config/`, overlaying in this order:
  * `default.json`
  * `${NODE_ENV}.json`
  * `<stanza-name>.json`

2. Build dependency tree based on the `init()` functions for modules in `handlers/`, `middleware/` and `services/`
  * Resolve built-in services, e.g.: *‘cache’, ‘config’, ‘logger’, ‘monitor’*
  * Search for unresolved service dependencies in `node_modules/`

3. Call the `init()` functions per the dependency tree

4. Load spec definition(s) from `swagger/`

5. Initialize the swagger validator with the spec

6. “Wire” the swagger validator to the associated handler (**x-handler** property in the swagger spec)

7. Expose the swagger API to the network


)

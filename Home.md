
[[images/blueoak.png|alt= BlueOak Logo]]

# Table of Contents

- [Overview](#overview)
- [Getting started with BlueOak Server](Getting Started)
- [Services](Services)
  - [Creating services](Services#creating-services)
  - Included Services
    - [Config](Services#config)
    - [Logger](Services#logger)
    - [Cache](Services#cache)
    - [Monitor](Services#monitor)
- [Handlers](Handlers)
  - [Express](Handlers#express)
  - [Swagger](Handlers#swagger)
- [Middleware](Middleware)
  - Included Middleware
    - [CORS](Middleware#cors)
    - [CSRF](Middleware#csrf)
    - [Body parser](Middleware#body-parser)
    - [Session](Middleware#session)
    - [Monitor](Middleware#monitor)
    - [express-static](Middleware#express-static)
- [Configuration](Configuration)
  - [SSL](Configuration#ssl)
  - [Clustering](Configuration#clustering)
- [Writing Tests](Tests)
- [Advanced Topics](Advanced)
  - [Launching](Advanced#launching)
  - [Error handling](Advanced#error-handling)
  - [Crash dumps](Advanced#crash-dumps)
- [Project Structure](Project Structure)

## Overview

The goal of BlueOak server is to embody in executable code the philosophy and strategies we've uncovered while build custom mobile backends in Node.js. Using BlueOak server we've improved our ability to develop high-quality code quickly, to deploy with ease and confidence, and to decrease the complexity of the running system.

One of the key advantages of using BlueOak server when creating a custom API, is that the same swagger specs are used to generate documentation (using [swagger-ui](https://github.com/swagger-api/swagger-ui)), to expose the API to the network, and to validate requests.

[[images/request-handling.png|alt= BlueOak server invokes your request handler only when it's valid]]

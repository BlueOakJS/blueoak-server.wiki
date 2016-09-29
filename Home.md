[[images/blueoak.png|alt= BlueOak Logo]]

The goal of BlueOak server is to embody in executable code the philosophy and strategies we've uncovered through [our experiences building custom mobile backends in Node.js][blog2]. Using BlueOak server we've improved our ability to develop high-quality code quickly, to deploy with ease and confidence, and to decrease the complexity of the running system.

One of the key advantages of using BlueOak server when creating a custom API, is that it facilitates following [best practices for Swagger spec development][blog3], and leverages those same Swagger specs are used to generate documentation (using [swagger-ui](https://github.com/swagger-api/swagger-ui)), to expose the API to the network, and to validate requests.

[[images/request-handling.png|alt= BlueOak server invokes your request handler only when it's valid]]

# Table of Contents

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
  - [Middleware](Configuration#middle-ware)
  - [Clustering](Configuration#clustering)
  - [Swagger](Configuration#swagger)
  - [Logger](Configuration#logger)
  - [Crash dumps](Configuration#crash-dumps)
  - [Session](Configuration#session)
- [Writing Tests](Tests)
- [Advanced Topics](Advanced)
  - [Launching](Advanced#launching)
  - [Error handling](Advanced#error-handling)
  - [Crash dumps](Advanced#crash-dumps)
- [Project Structure](Project Structure)

<!-- links -->
[blog1]: http://www.pointsource.com/blog/blueoak-server-released-to-open-source-to-accelerate-nodejs-development?utm_campaign=blueoak&utm_medium=social&utm_source=github&utm_content=PointSource
[blog2]: http://www.pointsource.com/blog/nodejs-experience-report-building-a-custom-mobile-backend-with-blueoak-server?utm_campaign=blueoak&utm_medium=social&utm_source=github&utm_content=PointSource
[blog3]: http://www.pointsource.com/blog/3-best-practices-for-api-development-with-swagger?utm_campaign=blueoak&utm_medium=social&utm_source=github&utm_content=PointSource
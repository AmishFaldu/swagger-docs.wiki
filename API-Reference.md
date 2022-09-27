## Swagger-Docs API Reference

This library has rich set of decorators and configuration options, which allows you to take your web apps API documentation to next level. API reference is divided in mainly following categories:

- [Swagger configuration and setup](#config-setup)
- [Router configuration](#router-config)
- [Route handler configuration](#route-handler-config)
- [DTO metadata](#dto-metadata-apis)

### <a name="config-setup"></a> Swagger configuration and setup
These APIs allows you to configure and properly setup swagger with your web app.
1. AppConfig
2. SwaggerConfig
3. SwaggerDocs

### <a name="router-config"></a> Router configuration
These APIs allows you to configure router, which can be later bootstrapped with swagger docs as well as web app.
1. Controller
2. RouteMiddleware

### <a name="route-handler-config"></a> Route handler configuration
These APIs allows you to define routes for your web app. These are further categorised into following sub-categories
- [Arguments](#route-handler-config-arguments)
- [Methods](#route-handler-config-methods)
- [Swagger metadata](#route-handler-config-swagger-metadata)

#### <a name="route-handler-config-arguments"></a> Arguments
These APIs allows you to add route handler arguments and parameters.
1. PathParam
2. QueryParam
3. Header
4. Body
5. Request
6. Response
7. Next
8. File
9. Files

#### <a name="route-handler-config-methods"></a> Methods
These APIs allows you to define http methods for your route handler.
1. Get
2. Put
3. Post
4. Delete
5. Options
6. Head
7. Patch
8. Trace

#### <a name="route-handler-config-swagger-metadata"></a> Swagger metadata
These APIs allows you to configure and properly setup swagger with your web app.
1. RouteResponseBody
2. RouteRequestBody
3. RouteTag
4. RouteSummary
5. RouteDescription
6. RouteExternalDocs
7. RouteDeprecated
8. RouteSecurity
9. RouteServers


### <a name="dto-metadata-apis"></a> DTO metadata
These APIs allows you to configure and properly setup swagger with your web app.
1. IsArray
2. IsBoolean
3. IsNumber
4. IsObject
5. IsString
6. IsEnum

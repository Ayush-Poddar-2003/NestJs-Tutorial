# Controller 
A NestJS component responsible for handling incoming HTTP requests and returning responses.

![alt text](image-8.png)

- @Controller() — Defines a controller.
- @Get() — Handles GET requests.
- @Post() — Handles POST requests.
- @Put() — Handles PUT requests.
- @Patch() — Handles PATCH requests.
- @Delete() — Handles DELETE requests.
- @Param() — Extracts route parameters.
- @Query() — Extracts query parameters.
- @Body() — Extracts request body data.

## Controllers vs GraphQL Resolvers
REST Controller:
- Handles HTTP routes.
- Uses HTTP method decorators.
- Works with URL paths and HTTP request data.

GraphQL Resolver:
- Handles GraphQL queries and mutations.
- Uses GraphQL resolver decorators.
- Works with GraphQL operations and arguments.

![alt text](image-9.png)
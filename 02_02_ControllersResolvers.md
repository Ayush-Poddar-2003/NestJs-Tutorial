# Controller 
> Responsible for handling incoming HTTP requests & returning responses to the client.

![alt text](image-13.png)

---

```ts
import { Controller, Get } from '@nestjs/common';

@Controller('users') //Sets the base route to /users
export class UsersController {

  constructor(private readonly usersService: UsersService) {}

  @Get()
  getUsers() { //controllers don't contain business logic. They call services.
    return this.usersService.getUsers();
  }

}
```

- @Controller() — Defines a controller.
- @Get() — Handles GET requests.
- @Post() — Handles POST requests.
- @Put() — Handles PUT requests.
- @Patch() — Handles PATCH requests.
- @Delete() — Handles DELETE requests.
- @Param() — Extracts route parameters.
- @Query() — Extracts query parameters.
- @Body() — Extracts request body data.

---
# <center> Resolver
A resolver is responsible for handling GraphQL queries and mutations and returning data to the client.

`npm install @nestjs/graphql @nestjs/apollo @apollo/server graphql`  

`nest g resolver users`

![alt text](image-14.png)

```ts
import { Resolver, Query } from '@nestjs/graphql';
import { UsersService } from './users.service';

@Resolver() //Tells this class contains GraphQL operations.
export class UsersResolver {

  constructor( private readonly usersService: UsersService ) {}

  @Query(() => [String]) //query returns an array of strings.
  getUsers() {
    return this.usersService.getUsers();
  }
}
```
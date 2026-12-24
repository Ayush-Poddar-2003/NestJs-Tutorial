# Resolver 
A function responsible for providing the data requested by a GraphQL operation.

- Schema defines what the API can do.
- Query or Mutation defines what the client requests.
- Resolver determines how that request is fulfilled.

A GraphQL schema only defines the API structure, It doesn't automatically know where the requested data comes from.  
Resolvers connect the schema to the actual data, They can retrieve data from:
- Databases.
- Other services.
- External APIs.
- Other application components.

---

Instead of 
```ts
const resolvers = {
  Query: {
    getUser: () => {
      return { id: '101', name: 'Ayush' };
    },
  },
};
```

we can
```ts
import { Resolver, Query } from '@nestjs/graphql';

@Resolver()
export class UserResolver {
  @Query('getUser')
  getUser() {
    return { id: '101', name: 'Ayush' };
  }
}
```
- @Resolver() — marks the class as a GraphQL resolver.
- @Query('getUser') — connects the method to the getUser field under the GraphQL Query type.
- getUser() — executes when the client requests that query.

---

For ex -

```ts
type User {
  id: ID!
  name: String!
}

type Query {
  getUser(id: ID!): User
}
```

```ts
query {
  getUser(id: "101") {
    id
    name
  }
}
```

```ts
import { Resolver, Query, Args } from '@nestjs/graphql';

@Resolver()
export class UserResolver {
  @Query('getUser')
  getUser(@Args('id') id: string) {
    return {
      id,
      name: 'Ayush',
    };
  }
}
```

- @Args('id') extracts the id argument sent by the GraphQL client.
- id: string tells TypeScript that the value is a string.
- NestJS passes the extracted value to the method.


---

Or we can use the service 

```ts
import { Resolver, Query, Args } from '@nestjs/graphql';
import { UserService } from './user.service';

@Resolver()
export class UserResolver {
  constructor(
    private readonly userService: UserService,
  ) {}

  @Query('getUser')
  getUser(@Args('id') id: string) {
    return this.userService.findById(id);
  }
}
```
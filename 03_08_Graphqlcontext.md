

we've learned how resolvers receive arguments from GraphQL queries using @Args().

But how does a resolver access information that isn't explicitly passed as a GraphQL argument?

- Who is the logged-in user?
- What authentication token was sent?
- What cookies are available?
- What headers were included in the request?

---

# What is GraphQL Context?
> Object that holds information shared across resolvers during the execution of a GraphQL operation.

Configuring Context in NestJS -

```ts
// app.module.ts

GraphQLModule.forRoot({
  driver: ApolloDriver,
  typePaths: ['./**/*.graphql'],

  context: ({ req, res }) => {
    return {
      req, //the incoming HTTP request object.
      res, //the HTTP response object.
    };
  },
})
```

**Accessing Context inside a resolver :-**
```ts
import { Resolver, Query, Context } from '@nestjs/graphql';

@Resolver()
export class CustomerResolver {

  @Query('getCustomers')
  getCustomers(@Context() context: any) { 
  //@Context provides access to entire context object that we configured earlier.

    console.log(context.req.headers);

    return [];
  }
}
```

Now can access
```
context.req.headers
context.req.cookies
context.req.method
context.req.url
```

```ts
@Query('getCustomer')
getCustomer(
  @Args('id') id: string,
  @Context('req') req: any,
) {

  const token = req.headers.authorization;

  return this.customerService.findById(id);
}
```

---

## Adding custom information to Context?
```ts
context: ({ req, res }) => {
  return {
    req,
    res,
    requestTime: new Date(),
    application: 'VEGrow',
  };
}
```
# Schema-First approach
We first define the GraphQL API using .graphql files and then implement its functionality using NestJS resolvers and services.

![alt text](image-22.png)

```ts
// app.module.ts
import { Module } from '@nestjs/common';
import { GraphQLModule } from '@nestjs/graphql';
import { ApolloDriver } from '@nestjs/apollo';
import { CustomersModule } from './modules/customers/customers.module';

@Module({
  imports: [
    GraphQLModule.forRoot({
      driver: ApolloDriver,
      typePaths: ['./**/*.graphql'], 
      //discovers the matching .graphql files and combines their definitions
    }),
    CustomersModule,
  ],
})
export class AppModule {}
```

```ts
// customers.graphql

type Customer {
  id: ID!
  name: String!
  mobile: String
}

type Query {
  getCustomer(id: ID!): Customer
  getCustomers: [Customer!]!
}
```

```ts
// customers.resolver.ts

import { Resolver, Query, Args } from '@nestjs/graphql';
import { CustomersService } from './customers.service';

@Resolver()
export class CustomersResolver {

  constructor( private readonly customersService: CustomersService, ) {}

  @Query('getCustomer')
  getCustomer(@Args('id') id: string) {
    return this.customersService.findById(id);
  }

  @Query('getCustomers')
  getCustomers() {
    return this.customersService.findAll();
  }
}
```

```ts
// customer.service.ts

import { Injectable } from '@nestjs/common';

@Injectable()
export class CustomersService {
  private customers = [
    { id: '1', name: 'Rahul', mobile: '9999999999' },
    { id: '2', name: 'Riya', mobile: '8888888888' },
  ];

  findById(id: string) {
    return this.customers.find(
      customer => customer.id === id
    );
  }

  findAll() {
    return this.customers;
  }
}
```
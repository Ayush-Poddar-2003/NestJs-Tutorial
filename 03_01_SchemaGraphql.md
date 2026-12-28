# GraphQL Schema 
Defines the structure of a GraphQL API.  
In REST, you were provided with API documentation, cURL commands and Postman collections.  
In GraphQL, the schema acts as a formal API contract that the server can also enforce.

It describes:
- What data is available.
- What fields each data type contains.
- What operations clients can perform.
- What arguments those operations accept.
- What data types are returned.  

> SDL stands for Schema Definition Language.

```ts
// Object Type
type User {
  id: ID!
  name: String!
  email: String!
}

// Query Type: defines the available operations for fetching data.
type Query {
  getUser(id: ID!): User
}

// Mutation type defines available operations for modifying data.
type Mutation {
  createUser(name: String!, email: String!): User
  updateUser(id: ID!, name: String): User
  deleteUser(id: ID!): Boolean
}
```



GraphQL provides five built-in scalar types.
- String: Represents textual data.
- Int: Represents a 32-bit integer.
- Float: Represents a floating-point number.
- Boolean: Represents true or false.
- ID: Represents a unique identifier.


---

## Enum Types
An Enum defines a fixed set of allowed values.

```ts
//suppose a vehicle can have three statuses:

enum VehicleStatus {
  AVAILABLE
  BOOKED
  SOLD
}
```

```ts
//We can use this enum inside an object type:

type Vehicle {
  id: ID!
  model: String!
  status: VehicleStatus!
}
```

---

### Input Type 
Instead of passing multiple arguments individually, you can group them together using an input type.

```ts
type Mutation {
  createUser(name: String!, email: String!, age: Int): User
}

// instead
input CreateUserInput {
  name: String!
  email: String!
  age: Int
}
type Mutation {
  createUser(input: CreateUserInput!): User
}
```

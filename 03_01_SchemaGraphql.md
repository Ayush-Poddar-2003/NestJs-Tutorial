# GraphQL Schema 
Defines the structure of a GraphQL API.

It describes:
- What data is available.
- What fields each data type contains.
- What operations clients can perform.
- What arguments those operations accept.
- What data types are returned.  

Think of the schema as a contract between the frontend and backend.  
The frontend knows what it can request, while the backend knows what it must support.

> SDL stands for Schema Definition Language.

```ts
type User {
  id: ID!
  name: String!
  email: String!
}
```

- type User — Defines a GraphQL object type called User.
- id — Defines a field with the ID type.
- name — Defines a string field.
- email — Defines another string field.
- ! — Indicates that a field cannot be null.

---

### Scalar Types
GraphQL provides five built-in scalar types.
- String: Represents textual data.
- Int: Represents a 32-bit integer.
- Float: Represents a floating-point number.
- Boolean: Represents true or false.
- ID: Represents a unique identifier.

---
### Object Types?
An Object Type represents a structured object containing multiple fields.
```ts
type Vehicle {
  id: ID!
  model: String!
  manufacturer: String!
}
```

> Object types are used to describe the structure of data returned by GraphQL APIs.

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
Defines the structure of data that a client can send to the GraphQL API.

```ts
input CreateVehicleInput {
  model: String!
  manufacturer: String!
  year: Int!
}
```

- Object Type → Describes data returned by the API.
- Input Type → Describes data supplied to the API.

For eg:-
```ts
type Mutation {
  createVehicle(input: CreateVehicleInput!): Vehicle!
}
```

- createVehicle is the mutation name.
- input is the argument.
- CreateVehicleInput! means input is required.
- Vehicle! means the mutation must return a Vehicle object.

```ts
mutation {
  createVehicle(
    input: {
      model: "Eicher Pro"
      manufacturer: "VE Commercial Vehicles"
      year: 2026
    }
  ) {
    id
    model
    manufacturer
  }
}
```
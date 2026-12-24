# Mutation 
A GraphQL operation used to modify data on the server.

Syntax :-
```ts
type User {
  id: ID!
  name: String!
  email: String!
}

type Mutation {
  createUser(name: String!, email: String!): User!
}
```

- Mutation defines the mutation operations.
- createUser is the operation name.
- name and email are required arguments.
- User! means the operation returns a non-null User object.

On frontend side:-
```ts
mutation {
  createUser(
    name: "Ayush"
    email: "ayush@example.com"
  ) {
    id
    name
    email
  }
}
```

1. The client requests createUser.
2. It supplies the required arguments.
3. The server executes the operation.
4. The response contains the selected fields.

---

## Mutation with Input Types
For operations involving multiple fields, GraphQL commonly uses Input Types.

```ts
input CreateVehicleInput {
  model: String!
  manufacturer: String!
  year: Int!
}

type Mutation {
  createVehicle(input: CreateVehicleInput!): Vehicle!
}
```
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

Why use Input Types?
- Keep mutation arguments organised.
- Group related input fields.
- Make complex mutations easier to maintain.
- Allow input structures to be reused.

---
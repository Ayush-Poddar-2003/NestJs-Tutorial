# Query 
An operation used to retrieve data from a GraphQL API.

#### Syntax :-
```ts
type User {
  id: ID!
  name: String!
  email: String!
}

type Query {
  getUser: User
}

// This defines a query called getUser that returns a User object.
```

The frontend can request:
```ts
query {
  getUser {
    id
    name
    email
  }
}
```

- query identifies the operation.
- getUser is the field being requested.
- { id name email } specifies the fields the client wants returned.

---
## Query with Arguments
Sometimes we need to retrieve a specific record.

```ts
type Query {
  getUser(id: ID!): User
}

query {
  getUser(id: "101") {
    id
    name
    email
  }
}
```

---

## Named Queries

GraphQL allows us to give operations meaningful names.
```ts
query GetUserDetails {
  getUser(id: "101") {
    id
    name
    email
  }
}
```

Multiple Fields in One Query :-
```ts
query {
  getUser(id: "101") {
    name
  }

  getVehicles {
    id
    model
  }
}
```
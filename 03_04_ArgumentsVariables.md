## Arguments and Variables
Arguments are values passed to a GraphQL field to customise the data or operation being requested.

```ts
type Query {
  getUser(id: ID!): User
}
```

```ts
query {
  getUser(id: "101") {
    id
    name
    email
  }
}
```

- getUser is the field.
- id is the argument.
- "101" is the argument value.
- ID! defines the argument's required type.

---

## GraphQL Variables?
Variables allow us to pass values separately from the GraphQL query itself.  
Instead of hardcoding the user ID inside the query, we declare a variable.

```ts
query GetUser($userId: ID!) {
  getUser(id: $userId) {
    id
    name
    email
  }
}
```

- $userId is a variable.
- ID! specifies its type.
- getUser(id: $userId) passes the variable as an argument.

> Variables are generally sent separately from the GraphQL operation, usually as JSON.

---

## Variables in Mutations
```ts
mutation CreateUser(
  $name: String!
  $email: String!
) {
  createUser(
    name: $name
    email: $email
  ) {
    id
    name
    email
  }
}
```

```ts
{
  "name": "Ayush",
  "email": "ayush@example.com"
}
```

Default Values for Variables

```ts
query GetUsers($limit: Int = 10) {
  getUsers(limit: $limit) {
    id
    name
  }
}
```

---
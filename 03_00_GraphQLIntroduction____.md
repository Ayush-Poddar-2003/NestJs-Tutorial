# GraphQL
A query language and a runtime for executing those queries, Developed by Facebook 

**Query Language**:  
GraphQL provides a syntax through which the frontend can express what data it wants. 

**Runtime**:  
The runtime is the software running on the backend that:
- Reads the GraphQL query.
- Validates it against the schema.
- Executes the appropriate resolver functions.
- Returns the requested data.

GraphQL defines the rules. Apollo Server provides the software that implements those rules.  
Apollo Server is a JavaScript library that helps your backend understand and execute GraphQL requests.
You can even send GraphQL requests using Angular's existing HttpClient without Apollo Client.


---

![alt text](image-15.png) 

![alt text](image-16.png)

![alt text](image-17.png)

![alt text](image-21.png) in graphql endpoints

![alt text](image-19.png)

![alt text](image-20.png)

---


### How does GraphQL work?
In REST, your backend developer provided a cURL or Postman collection containing the endpoint, method, parameters and expected response.  
In GraphQL, the backend developer provides a schema.

```ts
type User {
  id: ID!
  name: String
  email: String
  age: Int
  phone: String
}

type Query {
  getUser(id: ID!): User //endpoint kinda
}
```
---
GraphQL has three important components:
- Schema: Defines what data and operations are available through the API.
- Query/Mutation: Defines what the client wants to read or modify.
- Resolver: Determines how is the request fulfilled?

---

![alt text](image-10.png)

1. Client Request: Frontend sends a GraphQL query or mutation.
2. Request Reception: Apollo Server receives the request.
3. Parsing: GraphQL parses the operation into an executable representation.
4. Validation: The operation is checked against the GraphQL schema.
5. Execution: GraphQL identifies and executes the appropriate resolver.
6. Data Fetching: Resolver obtains data through services, databases or external APIs.
7. Response: GraphQL formats the result and sends it back to the client.
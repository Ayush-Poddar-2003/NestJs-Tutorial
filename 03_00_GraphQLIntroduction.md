# GraphQL
A query language for APIs and a runtime for executing those queries against your data.

It was developed by Facebook (now Meta) and allows clients to request exactly the data they need.

Unlike traditional REST APIs, GraphQL allows multiple related data requirements to be handled through a single GraphQL operation.

### How does GraphQL work?
GraphQL has three important components:
- Schema: Defines what data and operations are available through the API.
- Schema → What is possible?
- Query/Mutation: Defines what the client wants to read or modify.
- Query/Mutation → What does the client want?
- Resolver: Determines how the requested data is fetched or modified.
- Resolver → How is the request fulfilled?

---

![alt text](image-10.png)

1. Client Request: Frontend sends a GraphQL query or mutation.
2. Request Reception: Apollo Server receives the request.
3. Parsing: GraphQL parses the operation into an executable representation.
4. Validation: The operation is checked against the GraphQL schema.
5. Execution: GraphQL identifies and executes the appropriate resolver.
6. Data Fetching: Resolver obtains data through services, databases or external APIs.
7. Response: GraphQL formats the result and sends it back to the client.
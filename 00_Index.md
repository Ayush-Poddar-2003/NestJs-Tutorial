# VEGrow Backend Learning Roadmap

**Technology:** NestJS, GraphQL, Apollo Server, TypeScript, MongoDB/Mongoose

## Phase 1 — Understanding the NestJS Foundation

1. NestJS Architecture and Application Flow
2. Application Bootstrap and `main.ts`
3. NestJS Project Structure
4. Modules and Module Organisation
5. Providers and Services
6. Dependency Injection in NestJS
7. Configuration Management and Environment Variables
8. Controllers and HTTP Request Handling (conceptual overview, not REST API development)

## Phase 2 — GraphQL Fundamentals and NestJS Integration

9. GraphQL Architecture and Request Lifecycle
10. GraphQL Schema — Schema Definition Language (SDL)
11. GraphQL Types — Object, Scalar, Enum and Input Types
12. GraphQL Queries
13. GraphQL Mutations
14. GraphQL Arguments and Variables
15. GraphQL Resolvers
16. Connecting Resolvers with NestJS
17. Apollo Server and GraphQLModule Configuration
18. Schema-First Approach in NestJS
19. GraphQL Context
20. GraphQL Request and Response Lifecycle
21. Connecting GraphQL Operations with Services

## Phase 3 — GraphQL Features and API Development

22. Query and Mutation Design
23. Input Validation and DTOs
24. Nested Resolvers and Relationships
25. GraphQL Authentication
26. Guards in GraphQL
27. Role-Based Access Control
28. GraphQL Error Handling and Exception Filters
29. GraphQL Pagination, Filtering and Sorting
30. GraphQL Performance and N+1 Problems

## Phase 4 — Database and Data Access

31. MongoDB Fundamentals
32. Mongoose and NestJS Integration
33. Mongoose Schemas and Models
34. CRUD Operations with Mongoose
35. Database Relationships and Population
36. Advanced MongoDB Queries and Aggregation
37. Database Error Handling and Connection Management

## Phase 5 — Backend Security and Integrations

38. Middleware, Pipes and Interceptors
39. Authentication and Authorisation Flow
40. External API Integration
41. File Uploads and Storage
42. Webhooks and Event Handling
43. Background Jobs and Bull/BullMQ
44. Redis Fundamentals (where applicable)

## Phase 6 — Production Engineering

45. Application Logging and Monitoring
46. Unit and End-to-End Testing
47. Docker Fundamentals
48. Docker Compose
49. CI/CD and Deployment
50. Production Debugging, Performance and Scalability

---

## Learning Method

For every topic:

1. Understand the concept from scratch.
2. Understand how NestJS implements it.
3. Study relevant code examples only after the required concepts.
4. Connect it to the VEGrow backend.
5. Prepare concise GitHub Markdown notes.
6. Complete a knowledge check.

## Important Learning Rules

- Prioritise the actual VEGrow architecture.
- Use Schema-First GraphQL as the primary learning approach.
- Do not spend time building unnecessary REST projects.
- Do not introduce concepts before their scheduled topics.
- Do not repeat previously covered fundamentals.
- Distinguish confirmed repository implementation from hypothetical examples.
- Study one topic at a time.
- Do not move forward until the current topic is understood.

**End Goal:** Be able to understand, navigate, develop, debug and maintain the VEGrow NestJS + GraphQL backend independently.
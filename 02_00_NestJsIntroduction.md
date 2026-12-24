### What is NestJS?
NestJS is a framework used to build server-side applications using Node.js and TypeScript.

In simple terms, NestJS helps developers build backend applications with a structured, organised and maintainable architecture.

Important: NestJS is not a programming language. It is a framework built on top of Node.js.

Its major benefits include:
1. Modularity: Organises application functionality into modules.
2. Dependency Injection: Manages dependencies between classes.
3. Reusability: Makes services and providers reusable.
4. Maintainability: Encourages separation of responsibilities.
5. Scalability: Supports building large applications.
6. TypeScript support: Uses TypeScript as a first-class language.

---

A typical NestJS application contains:
- Modules: A module groups related application functionality.
- Controllers : A controller handles incoming HTTP requests and routes them to appropriate application logic, Controllers are commonly used for REST APIs.
- Providers: class that NestJS can manage through its dependency injection system, Services are the most common type of provider.
- Services: A service generally contains business logic.
- Resolver: A resolver handles incoming GraphQL operations.

---

## Project Structure


![alt text](image.png)

Source files (src/)
- main.ts — Entry point of the application; creates the NestJS app and starts the server.
- app.module.ts — Root module; brings together the application's main components.
- app.controller.ts — Handles incoming HTTP requests and defines request-handling endpoints.
- app.service.ts — Contains application-level business logic.
- app.controller.spec.ts — Unit tests for app.controller.ts.

Project directories
- src/ — Contains the main application source code.
- test/ — Contains end-to-end (E2E) tests.
- node_modules/ — Stores installed project dependencies.
- dist/ — Stores compiled JavaScript output generated from TypeScript.

Configuration and project files
- package.json — Defines project metadata, dependencies and npm scripts.
- package-lock.json — Locks dependency versions for consistent installations.
- tsconfig.json — Defines TypeScript compiler settings.
- nest-cli.json — Configures the NestJS CLI.
- eslint.config.mjs — Defines code-quality and linting rules.
- .prettierrc — Defines automatic code-formatting rules.
- README.md — Contains project documentation and setup instructions.

---

# Initiation

Bootstrap is the process of starting a NestJS application.

When a NestJS application starts:
1. Node.js executes the application's entry point.
2. NestJS creates an application instance.
3. The root module is loaded.
4. NestJS initialises the registered application components.
5. The application starts listening for incoming requests.  
The bootstrap process is generally defined in main.ts.

---

```ts
import { NestFactory } from '@nestjs/core'; 
// responsible for creating a NestJS application instance.

import { AppModule } from './app.module';
// tells NestJS which module to use as the application's starting point.

async function bootstrap() {

  const app = await NestFactory.create(AppModule);
  // - Creates the NestJS application instance.
  // - Loads the root module and its registered dependencies.
  // - Returns an application object that can be configured and started.

  await app.listen(process.env.PORT ?? 3000);
  // Starts the application server.
}

bootstrap(); //calling above function
```
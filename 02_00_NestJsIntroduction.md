## What is NestJS?
NestJS is a framework built on top of Node.js, used to build server-side applications.  
Helps developers build backend applications with a structured, organised and maintainable architecture.

`npm install -g @nestjs/cli`  
`nest new demo-nest`


## <center>Project Structure


![alt text](image.png)

> REST flow: Client → Controller → Service → Response  
GraphQL flow: Client → Resolver → Service → Response

`nest new project-name` does not create a resolver by default.  
It generates a basic NestJS REST application with a controller, service, and module.

`nest g resolver users` creater resolver

---

Source files (src/)
- main.ts — Entry point of the application; creates the NestJS app and starts the server.
- app.module.ts — Root module; brings together the application's main components.
- app.controller.ts — Handles incoming HTTP requests, defines request-handling endpoints.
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

# <center> Initiation

Bootstrap is the process of starting a NestJS application.  

```ts
//main.ts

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
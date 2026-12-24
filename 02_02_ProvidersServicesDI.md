# Provider?
A Provider is a class or value that NestJS can manage and make available to other parts of an application through Dependency Injection.

Providers can include:
- Services
- Repositories
- Factories
- Helpers
- Other reusable classes

---

# Service?
A Service is a class generally responsible for application or business logic.

### Creating a Service
NestJS uses the @Injectable() decorator to mark a class as available for dependency injection.

```ts
import { Injectable } from '@nestjs/common';

@Injectable()
export class AppService {

  getHello(): string {
    return 'Hello World!';
  }

}
```


We need to register the service in module file in provider section to use
```ts
import { Module } from '@nestjs/common';
import { AppController } from './app.controller.js';
import { AppService } from './app.service.js';

@Module({
  imports: [],
  controllers: [AppController],
  providers: [AppService], //here have to register
})
export class AppModule {}
```

---
To use some service in other module -

```ts
@Module({
  providers: [UserService],
  exports: [UserService], //add export section in that module
})
export class UserModule {}
```

```ts
@Module({
  imports: [UserModule], //now can easily import
})
export class AuthModule {}
```

---
# DEPENDANCY INJECTION

> DI is a design pattern in which a class receives the **objects** it depends on **instead of creating** those objects itself.

```ts
// without DI

export class AuthService {

  private userService = new UserService(); //creates its own instance.
  //creates tighter coupling between the classes.

  getUser() {
    return this.userService.findUser(); 
  }
}
```

```ts
// with DI

import { Injectable } from '@nestjs/common';

@Injectable()
export class AuthService {

  constructor( private userService: UserService, ) {} //doesn't create instance 
  // AuthService declares that it needs UserService.

  getUser() {
    return this.userService.findUser();
  }
}
```
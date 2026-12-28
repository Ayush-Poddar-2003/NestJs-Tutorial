# <center> Module?
A module is a class that organizes & connects related parts of a NestJS application, such as controllers, services, and resolvers.

The @Module( ) decorator accepts a metadata object with four important properties.

![alt text](image-1.png)


```ts
import { Module } from '@nestjs/common';
import { AppController } from './users.controller';
import { AppService } from './users.service';

@Module({

  imports: [], // Imports other modules required by the current module.
  controllers: [AppController], //Registers REST controllers
  providers: [AppService, AppResolver], //Registers services, GraphQL resolvers
  exports: [AppService], //Makes selected providers available to other modules.
})
export class UsersModule {}
```

# <center> Service
A Service is a class generally responsible for application or business logic.

![alt text](image-12.png)


```ts
//user.service.ts
import { Injectable } from '@nestjs/common';

@Injectable() //marks the class as available for dependency injection.
export class AppService { //AppsService is a provider.

  getUsers() { //method containing application logic.
    return ['Ayush', 'Rahul'];
  }

}
```
---

# <center>Provider?
A provider is a class or value managed by NestJS that can be injected into other classes.  
Registering a provider :-

```ts
//users.module.ts:

@Module({
  providers: [AppService],  
  // "Manage this service, make it available for DI within this module."
})
export class UsersModule {}
```

Using a provider :-
```ts
//user.controller.ts

@Controller('users')
export class UsersController {

  constructor(private readonly usersService: UsersService) {}

  @Get()
  getUsers() {
    return this.usersService.getUsers();
  }
}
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

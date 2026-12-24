## What is a Module?

![alt text](image-1.png)

> A Module in NestJS is a class decorated with @Module() that groups related parts of an application together.

The @Module() decorator accepts a metadata object with four important properties.

- imports: Imports other modules required by the current module.
- controllers: Registers controllers belonging to the module.
- providers: Registers services and other providers.
- exports: Makes selected providers available to other modules.

---
![alt text](image-2.png)
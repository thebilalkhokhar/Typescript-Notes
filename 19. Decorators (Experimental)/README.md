# 19. **Decorators (Experimental) — Explained**

Decorators are **special functions that can modify classes, methods, properties, or parameters at design time**.
They are **experimental** in TypeScript and require enabling `experimentalDecorators` in `tsconfig.json`.

```json
{
  "compilerOptions": {
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true
  }
}
```

---

## **1. What Are Decorators**

- Decorators allow **annotation and modification** of classes and members.
- Types:

  - Class decorators
  - Method decorators
  - Accessor decorators (getter/setter)
  - Property decorators
  - Parameter decorators

> Think of them as **meta-programming tools** that add extra behavior or metadata.

---

## **2. Class Decorators**

- Applied to a class constructor.
- Can **replace or modify the class**.

```ts
function sealed(constructor: Function) {
  Object.seal(constructor);
  Object.seal(constructor.prototype);
}

@sealed
class Person {
  constructor(public name: string) {}
}
```

---

## **3. Method Decorators**

- Applied to a method.
- Can **wrap, log, or modify** method behavior.

```ts
function log(target: any, key: string, descriptor: PropertyDescriptor) {
  const original = descriptor.value;
  descriptor.value = function (...args: any[]) {
    console.log(`Calling ${key} with`, args);
    return original.apply(this, args);
  };
}

class Calculator {
  @log
  add(a: number, b: number) {
    return a + b;
  }
}
```

---

## **4. Accessor Decorators**

- Applied to **getter/setter** methods.

```ts
function configurable(value: boolean) {
  return function (target: any, key: string, descriptor: PropertyDescriptor) {
    descriptor.configurable = value;
  };
}

class Person {
  private _age = 0;

  @configurable(false)
  get age() {
    return this._age;
  }

  set age(value: number) {
    this._age = value;
  }
}
```

---

## **5. Property Decorators**

- Applied to class properties.
- Cannot directly change the value but can **store metadata or wrap getters/setters**.

```ts
function readonly(target: any, key: string) {
  Object.defineProperty(target, key, { writable: false });
}

class User {
  @readonly
  name = "Bilal";
}
```

---

## **6. Parameter Decorators**

- Applied to **method parameters**.
- Useful for dependency injection or metadata.

```ts
function logParam(target: any, key: string, index: number) {
  console.log(`${key} parameter at position ${index}`);
}

class Greeter {
  greet(@logParam message: string) {
    console.log(message);
  }
}
```

---

## **7. Using Metadata Reflection (`reflect-metadata`)**

- Often used with decorators for **type reflection**.
- Example: NestJS and Angular rely on this.

```ts
import "reflect-metadata";

function logType(target: any, key: string) {
  const type = Reflect.getMetadata("design:type", target, key);
  console.log(`${key} type: ${type.name}`);
}

class Demo {
  @logType
  prop: string;
}
```

---

## **8. Practical Use in Frameworks**

- **NestJS**

  - `@Controller()`, `@Injectable()`, `@Get()`, `@Post()`
  - Adds metadata for routing and DI.

- **Angular**

  - `@Component()`, `@Directive()`, `@Injectable()`
  - Adds metadata for templates, services, and dependency injection.

- **Custom Use**

  - Logging, validation, caching, DI, runtime modifications.

---

## **9. Key Points for Interviews**

- Decorators are **experimental** (`experimentalDecorators: true`)
- Can decorate **class, property, method, accessor, parameter**
- Often used in **NestJS, Angular, or custom meta-programming**
- Can leverage **reflect-metadata** to store runtime type info

---

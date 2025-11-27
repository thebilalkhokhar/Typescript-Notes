# 🧱 **5. Objects and Interfaces — Explained in Detail**

TypeScript gives strong tools to structure objects with predictable shapes. This section is extremely important for MERN developers because almost everything—API responses, configs, component props, DTOs, entities—uses object types or interfaces.

---

## **1. Object Type Literals**

These are inline structures that define what shape an object must follow.

```ts
const user: {
  name: string;
  age: number;
  isAdmin: boolean;
} = {
  name: "Bilal",
  age: 23,
  isAdmin: false,
};
```

✔ Ensures each field matches the expected type
✔ Prevents extra/incorrect fields

---

## **2. Optional and Readonly Properties**

### **Optional Properties (`?`)**

Sometimes properties may or may not exist:

```ts
interface User {
  name: string;
  age?: number; // optional
}
```

Useful for React props, API optional fields, partial updates, etc.

---

### **Readonly Properties**

Prevents modification after initialization.

```ts
interface Product {
  readonly id: string;
  name: string;
}
```

Trying to mutate:

```ts
product.id = "new-id"; // ❌ Error
```

Useful for IDs, constants, config settings.

---

## **3. Index Signatures**

Allows dynamic keys when you don’t know property names in advance.

```ts
interface StringMap {
  [key: string]: string;
}

const settings: StringMap = {
  theme: "dark",
  language: "en",
};
```

Very useful when handling environment variables, query params, dynamic objects.

---

## **4. Interface Declarations**

Interfaces define object shapes and act like contracts your code must follow.

```ts
interface User {
  username: string;
  email: string;
  age: number;
}
```

They can be reused, referenced, exported, and extended.

### Why interviews ask about interfaces?

Because they are used heavily in React props, models, DTOs, API responses.

---

## **5. Extending Interfaces**

Interfaces support inheritance.

```ts
interface Person {
  name: string;
}

interface Employee extends Person {
  salary: number;
}
```

✔ Adds reusability
✔ Prevents duplication
✔ Helps build clean, layered types for real applications

---

## **6. Merging Interfaces (Declaration Merging)**

TypeScript allows defining the same interface multiple times — it merges them.

```ts
interface Car {
  brand: string;
}

interface Car {
  year: number;
}
```

Now:

```ts
const c: Car = {
  brand: "Honda",
  year: 2020,
};
```

This is unique to TypeScript and is used by libraries like Express, React, etc.

**Example: Express Request type extension**

```ts
declare module "express" {
  interface Request {
    userId?: string;
  }
}
```

This is a VERY common interview discussion.

---

## **7. Function Types via Interfaces**

Interfaces can describe function signatures:

```ts
interface AddFn {
  (a: number, b: number): number;
}

const add: AddFn = (x, y) => x + y;
```

Useful for callbacks, middleware signatures, context providers, utilities.

---

## **8. Class Types via Interfaces**

Interfaces define what a class must implement.

```ts
interface Shape {
  area(): number;
}

class Circle implements Shape {
  constructor(private radius: number) {}

  area() {
    return Math.PI * this.radius * this.radius;
  }
}
```

✔ Ensures classes follow a fixed contract
✔ Used in services, repositories, OOP patterns

---

# ✅ Summary (Shortcut)

| Topic             | Why It Matters                            |
| ----------------- | ----------------------------------------- |
| Object Literals   | Define object shapes                      |
| Optional/Readonly | Safe, predictable object models           |
| Index Signatures  | Handle dynamic keys                       |
| Interfaces        | Core TypeScript feature for structure     |
| Extending         | Reusability in complex apps               |
| Merging           | Used heavily in Express, third-party libs |
| Function Types    | Callback & API definitions                |
| Class Types       | OOP patterns, services, models            |

---

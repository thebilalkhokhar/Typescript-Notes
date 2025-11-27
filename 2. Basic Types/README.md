# 🧩 **2. Basic Types — Detailed Explanation**

---

## ✅ **1. `string`, `number`, `boolean`**

These are the simplest primitive types.

### **string**

Represents text values.

```ts
let username: string = "Bilal";
let message: string = `Hello, ${username}`;
```

### **number**

Covers all numeric values (integer, float, hex, binary).

```ts
let age: number = 23;
let price: number = 99.99;
```

### **boolean**

Either `true` or `false`.

```ts
let isActive: boolean = true;
```

---

## ✅ **2. `null`, `undefined`, `any`, `unknown`**

### **undefined**

Means "value not assigned yet".

```ts
let data: undefined = undefined;
```

### **null**

Means "intentionally empty".

```ts
let result: null = null;
```

### **any** ❌ (avoid it)

Turns off TypeScript's type system.
It disables all type checking.

```ts
let user: any = "Bilal";
user = 123; // no error
user.toUpperCase(); // also no error
```

Use **only when absolutely necessary** (e.g., migrating from JS).

---

### **unknown** ✔️ (safe replacement of `any`)

You can assign any value to `unknown`, but you **cannot use it** until you type-check it.

```ts
let value: unknown = "Hello";

// value.toUpperCase(); // ❌ Error

if (typeof value === "string") {
  value.toUpperCase(); // ✔️ Safe
}
```

**Rule:**

> Use `unknown` when you don’t know the type yet but want type safety.

---

## ✅ **3. `void` and `never`**

### **void**

Used for functions that **don’t return anything**.

```ts
function logMessage(msg: string): void {
  console.log(msg);
}
```

### **never**

Used when a function **never returns**.

Examples:

#### (1) Function that always throws:

```ts
function throwError(message: string): never {
  throw new Error(message);
}
```

#### (2) Infinite loop:

```ts
function loopForever(): never {
  while (true) {}
}
```

In interviews, explain:

> `never` is for functions that cannot have a reachable end.

---

## ✅ **4. Object Type**

You can define an object structure with explicit property types.

```ts
let user: {
  name: string;
  age: number;
  isAdmin: boolean;
} = {
  name: "Bilal",
  age: 23,
  isAdmin: false,
};
```

Optional properties:

```ts
let product: {
  id: number;
  title: string;
  description?: string; // optional
} = {
  id: 1,
  title: "Laptop",
};
```

---

## ✅ **5. Literal Types**

A literal type restricts a variable to specific **exact values**.

```ts
let status: "pending" | "success" | "failed";

status = "pending"; // ✔️
// status = "error"; ❌ not allowed
```

Useful for API response statuses, Redux actions, etc.

Another example with numbers:

```ts
let count: 0 | 1 | 2;
```

---

## ✅ **6. Type Inference**

TypeScript auto-detects types when possible—no need to write them manually.

```ts
let x = 10; // inferred as number
let username = "Bilal"; // inferred as string
```

But inference fails when:

```ts
let data; // inferred as any ❌ bad practice
```

Type inference saves time and reduces redundant typing.

---

## ✅ **7. Type Assertions (`as` keyword)**

Used to **tell TypeScript** what type a value should be.

Example: DOM element

```ts
const input = document.getElementById("email") as HTMLInputElement;
input.value = "test@example.com";
```

Example: API response

```ts
let response = fetchData() as User;
```

Example: narrowing `unknown`

```ts
let value: unknown = "Hello";
let message = value as string;
```

### Important:

Type assertion doesn’t change the runtime type.
It only affects TypeScript’s understanding.

---

# ✔️ **Short Summary**

| Type                          | Purpose                                          |
| ----------------------------- | ------------------------------------------------ |
| `string`, `number`, `boolean` | Basic primitives                                 |
| `null`, `undefined`           | Empty or uninitialized values                    |
| `any`                         | Turns off type checking (avoid)                  |
| `unknown`                     | Safe version of any                              |
| `void`                        | Function with no return value                    |
| `never`                       | Function that never returns                      |
| object type                   | Define object structure                          |
| literal types                 | Only allow specific values                       |
| type inference                | TS guesses types automatically                   |
| type assertions               | Force TypeScript to treat value as specific type |

---

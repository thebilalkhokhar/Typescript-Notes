# 📦 **10. Modules & Namespaces — Explained in Detail**

TypeScript uses **modules** to organize code and prevent global scope pollution.
Namespaces are a legacy feature, mostly replaced by modules in modern TypeScript/JavaScript.

---

## **1. ES Modules (import/export)**

TypeScript supports standard **ES modules**.

### **Exporting**

```ts
// utils.ts
export function add(a: number, b: number): number {
  return a + b;
}

export const PI = 3.1416;
```

### **Importing**

```ts
// app.ts
import { add, PI } from "./utils";

console.log(add(2, 3)); // 5
console.log(PI); // 3.1416
```

---

## **2. Default vs Named Exports**

### **Named Exports**

- You can export multiple values
- Must import using **exact names**

```ts
export const x = 10;
export function foo() {}

// import
import { x, foo } from "./file";
```

### **Default Export**

- Only one default export per file
- Can import using **any name**

```ts
export default class User {}

// import
import UserClass from "./User";
```

**Tip:** Use named exports when you have multiple utilities; default export for the main class or function.

---

## **3. Re-exporting Modules**

You can **export from another module**:

```ts
export { add, PI } from "./utils";
```

Useful to create a **single barrel file** that aggregates multiple modules:

```ts
// index.ts
export * from "./utils";
export * from "./constants";
```

---

## **4. `export * from` Syntax**

- Exports **everything from another module**
- Allows clean re-exporting

```ts
// barrel.ts
export * from "./file1";
export * from "./file2";
```

Now, importing from `barrel.ts` gives access to all exports from `file1` and `file2`.

---

## **5. Namespaces (Legacy Feature)**

Namespaces wrap code inside a **logical container**.
Mostly used in older TypeScript code, before ES modules were standard.

```ts
namespace MyMath {
  export function add(a: number, b: number) {
    return a + b;
  }
  export function multiply(a: number, b: number) {
    return a * b;
  }
}

// Usage
const sum = MyMath.add(2, 3);
```

**Key points:**

- `export` inside namespace exposes members
- Can be split across multiple files using `///<reference path="..."/>`
- Not recommended in modern projects using ES modules

---

## **6. Differences Between Namespaces and Modules**

| Feature     | Namespace                      | Module                               |
| ----------- | ------------------------------ | ------------------------------------ |
| Syntax      | `namespace X {}`               | `export/import`                      |
| Scope       | Global (unless IIFE)           | File-scoped                          |
| Recommended | Legacy code                    | Modern TypeScript/JS                 |
| Use Case    | Small apps, internal libraries | Any project, MERN apps, NPM packages |
| Splitting   | `///<reference path>`          | Import/export across files           |

**Rule of Thumb:**

> Use **modules** in modern projects. Namespaces are mostly obsolete.

---

## **7. Practical MERN Tips**

- Use **modules** for React components, utilities, models, and API helpers
- Create **barrel files** (`index.ts`) to simplify imports
- Only use namespaces if you are maintaining **legacy TypeScript libraries**

---

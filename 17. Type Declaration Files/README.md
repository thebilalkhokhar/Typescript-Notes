# 🔧 **17. Type Declaration Files — Explained**

Type declaration files (`.d.ts`) allow TypeScript to **understand the types of JavaScript code**—especially third-party libraries—without modifying their original code.

---

## **1. Using DefinitelyTyped (`@types/...`)**

- Many popular JS libraries don’t have built-in TypeScript types.
- **DefinitelyTyped** provides type definitions via `@types` packages.

```bash
npm install lodash
npm install --save-dev @types/lodash
```

- Example:

```ts
import _ from "lodash";

const arr = [1, 2, 3];
const reversed = _.reverse(arr); // Type-safe
```

> TypeScript now knows the types of lodash functions, parameters, and return values.

---

## **2. Creating Custom `.d.ts` Files**

- When a library has **no types**, you can create your own `.d.ts` file.

Example: `myLib.d.ts`

```ts
declare module "my-lib" {
  export function greet(name: string): string;
  export const version: string;
}
```

- Then import normally:

```ts
import { greet, version } from "my-lib";

console.log(greet("Bilal"));
```

- This ensures **type safety** without changing the original JS code.

---

## **3. Global vs Module Declarations**

### **Global Declarations**

- Available **everywhere** without importing.

```ts
declare const API_URL: string;
```

- Usually placed in a `globals.d.ts` file.

### **Module Declarations**

- For specific modules (npm packages or JS files)

```ts
declare module "some-js-lib" {
  export function foo(): void;
}
```

- Must import to use them.

---

## **4. Declaration Merging**

- TypeScript can **merge multiple declarations** with the same name.

```ts
interface User {
  name: string;
}

interface User {
  age: number;
}

const u: User = { name: "Bilal", age: 23 }; // ✅ Merged
```

- Works with **interfaces, namespaces, and functions**.
- Useful for **extending library types** without editing original files.

---

## **5. Ambient Declarations (`declare`)**

- `declare` is used to **tell TypeScript about existing variables, functions, or modules**.

```ts
declare const API_KEY: string;
declare function greet(name: string): void;
declare module "some-js-lib";
```

- No runtime code is generated; it's purely for **type checking**.

---

## **6. Practical MERN Tips**

- Always install `@types/...` for third-party JS libraries in Node/React.
- Use **custom `.d.ts` files** for internal JS utilities without rewriting them.
- Global declarations can store **constants or environment variables** safely.
- Declaration merging allows extending **library types** safely for project-specific needs.
- `declare` ensures TypeScript knows about **existing JS variables or modules**.

---

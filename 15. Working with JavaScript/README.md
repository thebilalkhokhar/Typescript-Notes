# 🧩 **15. Working with JavaScript in TypeScript**

TypeScript can **interoperate with JavaScript**, allowing incremental adoption and smooth integration with existing JS code or third-party libraries.

---

## **1. Allowing JS Files in a TypeScript Project**

- TypeScript can compile `.js` files if configured in `tsconfig.json`.
- Key options:

```json
{
  "allowJs": true, // Allow JavaScript files
  "checkJs": false, // Enable/disable type checking for JS files
  "outDir": "./dist",
  "rootDir": "./src"
}
```

- Benefits:

  - Gradually migrate JS files to TS.
  - Work with third-party JS modules without rewriting.

- Example:

```
src/
├── app.js
├── utils.ts
```

`allowJs: true` ensures both `.js` and `.ts` are compiled.

---

## **2. JSDoc Comments for Type Inference**

- JavaScript files can gain **type safety** using **JSDoc annotations**.

```js
/**
 * Adds two numbers
 * @param {number} a
 * @param {number} b
 * @returns {number}
 */
function add(a, b) {
  return a + b;
}
```

- TypeScript will **infer types** from JSDoc, enabling:

  - Auto-completion
  - Type checking
  - Documentation generation

---

## **3. Migrating from JS to TS**

- **Step 1:** Enable `allowJs` and `checkJs` in `tsconfig.json`.
- **Step 2:** Rename `.js` files to `.ts` or `.tsx` gradually.
- **Step 3:** Replace `require` imports with `import` syntax (if using ESM modules).
- **Step 4:** Add types/interfaces to function parameters, props, and state.
- **Step 5:** Enable `strict` mode incrementally to catch type errors.

**Tips for MERN projects:**

- Start with `utils` and `models` first.
- Migrate React components (`.jsx` → `.tsx`) after backend types are stable.
- Use `any` temporarily for third-party modules.

---

## **4. Interoperability with CommonJS/ESM Modules**

### **CommonJS (Node.js default)**

```ts
// utils.js
module.exports = function add(a, b) {
  return a + b;
};

// TypeScript
import add = require("./utils"); // or use esModuleInterop
```

### **ES Modules**

```ts
// utils.js
export function add(a, b) {
  return a + b;
}

// TypeScript
import { add } from "./utils";
```

- **Key Option:** `esModuleInterop: true` in `tsconfig.json`

  - Simplifies importing CommonJS modules in TypeScript.
  - Example:

  ```ts
  import express from "express"; // works with CommonJS Express
  ```

---

## **5. Practical Tips for MERN Projects**

- **Use `allowJs: true`** for gradual migration.
- **Use JSDoc** in existing JS for type inference.
- **Enable `esModuleInterop`** for smooth imports from Node.js modules.
- **Start migration** with backend utilities, then frontend components.
- **Incrementally enable `strict` mode** for safety.

---

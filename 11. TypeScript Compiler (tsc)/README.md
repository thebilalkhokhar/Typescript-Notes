# 🗂️ **11. TypeScript Compiler (tsc) — Explained**

`tsc` (TypeScript Compiler) converts `.ts` (TypeScript) files into `.js` (JavaScript) files that browsers or Node.js can run.

`tsconfig.json` is a **configuration file** that tells the compiler how to behave.

---

## **1. tsconfig.json Structure**

A typical `tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "ES6",
    "module": "commonjs",
    "strict": true,
    "outDir": "./dist",
    "rootDir": "./src",
    "sourceMap": true,
    "esModuleInterop": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

- `"compilerOptions"` → main settings
- `"include"` → files/folders to compile
- `"exclude"` → files/folders to skip

---

## **2. Include, Exclude, and Files**

- **include**: patterns of files to compile

```json
"include": ["src/**/*"]
```

- **exclude**: patterns to ignore

```json
"exclude": ["node_modules", "dist"]
```

- **files**: explicitly list files

```json
"files": ["src/index.ts", "src/app.ts"]
```

> Usually, you use **include/exclude**, rarely `files`.

---

## **3. Compiler Options (Common)**

| Option               | Description                                 |
| -------------------- | ------------------------------------------- |
| **target**           | JavaScript version: ES5, ES6/ES2015, ESNext |
| **module**           | Module system: commonjs, es6, umd, etc.     |
| **strict**           | Enables all strict type-checking options    |
| **noImplicitAny**    | Disallow `any` type implicitly              |
| **strictNullChecks** | Require explicit null/undefined handling    |
| **outDir**           | Directory for compiled `.js` files          |
| **rootDir**          | Source folder root                          |
| **sourceMap**        | Generate `.map` files for debugging         |
| **esModuleInterop**  | Allows `import x from "commonjs-module"`    |

---

## **4. Source Maps**

Source maps map **compiled JS back to original TS**.
Useful for:

- Debugging in Chrome DevTools or VSCode
- Seeing TypeScript code in stack traces

```json
"sourceMap": true
```

Generates `file.js.map` alongside `file.js`.

---

## **5. Incremental Compilation**

Speeds up compilation by only compiling **changed files**.

```json
"incremental": true
```

Creates a `.tsbuildinfo` file to track progress.
Perfect for large MERN projects.

---

## **6. Watch Mode**

Automatically recompiles on file changes:

```bash
tsc --watch
```

Or in `tsconfig.json`:

```json
"watch": true
```

Useful in development to **avoid manual builds**.

---

## **7. Practical Tips for MERN Projects**

- `rootDir` → `src`
- `outDir` → `dist` or `build`
- `strict` → true (catch bugs early)
- `esModuleInterop` → true (for importing CommonJS packages like Express)
- Use **watch mode** for live compilation in dev
- Use **incremental** for faster builds in large projects

---

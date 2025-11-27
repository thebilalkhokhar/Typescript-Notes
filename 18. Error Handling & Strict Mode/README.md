# 🧱 **18. Error Handling & Strict Mode — Explained**

TypeScript’s **strict mode** and related settings enforce **type safety** and prevent common runtime errors.

---

## **1. Strict Mode (`strict`)**

- Enables **all strict type-checking options**.
- Recommended for MERN projects for **reliable and maintainable code**.
- Key options included under `strict`:

| Option                         | Description                                                         |
| ------------------------------ | ------------------------------------------------------------------- |
| `strictNullChecks`             | Prevents `null` and `undefined` from being assigned to other types. |
| `noImplicitAny`                | Forces explicit typing instead of `any`.                            |
| `strictFunctionTypes`          | Checks function parameter compatibility strictly.                   |
| `strictBindCallApply`          | Checks correctness of `bind`, `call`, `apply`.                      |
| `strictPropertyInitialization` | Ensures class properties are initialized in the constructor.        |

```json
{
  "compilerOptions": {
    "strict": true
  }
}
```

---

## **2. Handling `unknown` and `never`**

### **`unknown`**

- Safer alternative to `any`.
- Forces **type checks** before using the value.

```ts
let data: unknown;
data = "Hello";

if (typeof data === "string") {
  console.log(data.toUpperCase()); // ✅ Safe
}
```

### **`never`**

- Represents **values that never occur**.
- Useful for exhaustive checks in switch statements or impossible branches.

```ts
type Status = "success" | "error";

function handleStatus(s: Status) {
  switch (s) {
    case "success":
      break;
    case "error":
      break;
    default:
      const _: never = s; // ❌ Error if new status added
  }
}
```

- Ensures **compile-time checks for completeness**.

---

## **3. Defensive Typing Patterns**

- Always **narrow types** before use:

```ts
function process(value: string | number) {
  if (typeof value === "string") {
    console.log(value.toUpperCase());
  } else {
    console.log(value + 1);
  }
}
```

- Use **`unknown` for external data** (API responses):

```ts
function parseJson(json: string): unknown {
  return JSON.parse(json);
}

const data = parseJson('{"name":"Bilal"}');

if (typeof data === "object" && data !== null && "name" in data) {
  console.log((data as { name: string }).name);
}
```

- Combine with **strict null checks** to avoid runtime errors.

---

## **4. Practical MERN Tips**

- Always enable **`strict` mode** in MERN projects.
- Use `unknown` for **external inputs** and validate before use.
- Use `never` for **exhaustive checks** in switches or discriminated unions.
- Avoid `any` except for legacy code; always prefer **type narrowing**.
- Helps **catch bugs at compile time** rather than runtime in Node or React.

---

# 🧠 **7. Type Guards & Narrowing — Explained in Detail**

When a value can be **multiple types** (like a union), TypeScript forces you to **narrow** it before using operations specific to one type.

Type Guards = runtime checks
Narrowing = TypeScript understanding what the type becomes after the check

---

# **1. `typeof` Narrowing**

Used for **primitive types**: `"string"`, `"number"`, `"boolean"`, `"object"`, `"function"`, `"undefined"`.

```ts
function printValue(v: string | number) {
  if (typeof v === "string") {
    console.log(v.toUpperCase()); // v becomes string
  } else {
    console.log(v * 2); // v becomes number
  }
}
```

Simple, reliable, and used everywhere.

---

# **2. `instanceof` Narrowing**

Used for **classes and built-in objects** (Array, Date, Error, etc.)

```ts
function logDate(d: Date | string) {
  if (d instanceof Date) {
    console.log(d.getFullYear());
  } else {
    console.log(d.toUpperCase());
  }
}
```

TypeScript narrows `d` based on the constructor.

Great for:
✔ DTO classes
✔ Error classes
✔ File objects
✔ Dates

---

# **3. Custom Type Guards (`value is Type`)**

This is how you teach TypeScript _your own_ narrowing logic.

### Syntax:

```ts
function isAdmin(user: User | Admin): user is Admin {
  return (user as Admin).isAdmin === true;
}
```

### Usage:

```ts
if (isAdmin(u)) {
  u.isAdmin; // Now TypeScript allows this
}
```

**Why this matters in MERN apps:**

- You often check if a user is admin or normal user
- You validate API responses
- You check if an object is a specific variant of a discriminated union
- You write reusable validation utilities

---

# **4. Equality Checks & Control Flow Analysis**

TypeScript narrows types automatically when you use equality:

```ts
type Status = "success" | "error" | "loading";

function handle(status: Status) {
  if (status === "success") {
    // status is "success"
  } else if (status === "error") {
    // status is "error"
  } else {
    // status is "loading"
  }
}
```

Control flow analysis means TypeScript tracks the value across:

- `if / else`
- `switch`
- `try / catch`
- `return`
- `throw`

**This reduces bugs massively.**

---

# **5. Exhaustiveness Checking with `never`**

This ensures you handle **all possible cases** in a union.

Most used in `switch` blocks for discriminated unions.

### Example:

```ts
type Shape =
  | { kind: "circle"; radius: number }
  | { kind: "square"; size: number };

function area(shape: Shape) {
  switch (shape.kind) {
    case "circle":
      return Math.PI * shape.radius ** 2;

    case "square":
      return shape.size * shape.size;

    default:
      const _exhaustive: never = shape; // ❌ Error if new cases added later
      return _exhaustive;
  }
}
```

If you add a new shape, like `"triangle"`:

```ts
case "triangle" { ... }
```

Then the `never` line will fail, forcing you to update the switch.

**This is GREAT for:**

- Redux action handling
- API response variants
- Component variant types
- Complex domain models

---

# ✅ Quick Summary (Interview-Ready)

| Technique                           | Use Case                                   |
| ----------------------------------- | ------------------------------------------ |
| **typeof**                          | Primitive type narrowing                   |
| **instanceof**                      | Classes, Dates, Errors                     |
| **Custom type guards**              | Complex validation, API checks, user roles |
| **Equality narrowing**              | Literal unions (status, roles, methods)    |
| **Exhaustiveness check with never** | Prevents missing cases in unions           |

---

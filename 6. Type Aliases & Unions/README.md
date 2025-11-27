# 🧰 **6. Type Aliases & Unions — Explained in Detail**

These features make TypeScript extremely powerful for structuring complex types, API responses, form data, and component props.

---

# **1. The `type` Keyword (Type Alias)**

A **type alias** gives a name to any type: primitive, object, union, intersection, function type, etc.

```ts
type UserID = string;
type Point = { x: number; y: number };
```

You can reuse it anywhere:

```ts
const id: UserID = "abc123";
```

✔ Makes code cleaner
✔ Avoids repetition
✔ Very useful for complex API types, DTOs, React props

---

# **2. Union Types (`|`)**

This allows a variable to be one of multiple types.

```ts
let value: string | number;

value = "hello";
value = 42;
```

### Real-world examples:

#### **API response that returns either data OR error:**

```ts
type ApiResponse = SuccessResponse | ErrorResponse;
```

#### **React states that may be null OR object:**

```ts
type UserState = User | null;
```

#### **Event handlers (string or MouseEvent):**

```ts
type InputValue = string | number;
```

Unions are extremely important for modeling variable types precisely.

---

# **3. Intersection Types (`&`)**

This combines multiple types into one (merge).

```ts
type A = { x: number };
type B = { y: number };

type C = A & B; // { x: number; y: number }
```

Use case: combining roles, props, generics.

### Example in a MERN app:

```ts
type User = {
  id: string;
  name: string;
};

type AdminRights = {
  isAdmin: boolean;
};

type AdminUser = User & AdminRights;
```

You get a single type containing both:
`{ id, name, isAdmin }`

Intersection === extend multiple types at once.

---

# **4. Discriminated Unions**

This is a **pattern for handling unions in a safe way**, using a shared `"type"` or `"kind"` property.

```ts
type Circle = {
  kind: "circle";
  radius: number;
};

type Square = {
  kind: "square";
  side: number;
};

type Shape = Circle | Square;
```

Now you can **safely narrow**:

```ts
function area(shape: Shape) {
  if (shape.kind === "circle") {
    return Math.PI * shape.radius ** 2;
  }
  return shape.side * shape.side;
}
```

This is widely used in Redux actions, API results, React component variants.

✔ Very type-safe
✔ Prevents impossible states
✔ Ensures exhaustiveness

---

# **5. Literal Unions**

Union of exact values:

```ts
type Status = "success" | "error" | "loading";
```

Common in UI components:

```ts
type ButtonVariant = "solid" | "outline" | "ghost";
```

Or HTTP methods:

```ts
type Method = "GET" | "POST" | "PUT" | "DELETE";
```

This makes your code more predictable and eliminates invalid inputs.

---

# **6. Narrowing & Type Guards**

Once you have union types, you need to **check** what the variable actually is at runtime.

## **Type Narrowing Methods**

### a) `typeof`

```ts
function log(value: string | number) {
  if (typeof value === "string") {
    console.log(value.toUpperCase());
  } else {
    console.log(value * 2);
  }
}
```

---

### b) `in` operator

```ts
type User = { name: string };
type Admin = { name: string; isAdmin: boolean };

function info(person: User | Admin) {
  if ("isAdmin" in person) {
    // Admin
  }
}
```

---

### c) `instanceof`

```ts
function printDate(d: Date | string) {
  if (d instanceof Date) {
    console.log(d.getFullYear());
  }
}
```

---

### d) Discriminant check (most powerful)

```ts
if (shape.kind === "circle") { ... }
```

---

### e) Custom type guards

You can create functions that return a **type predicate**:

```ts
function isAdmin(user: User | Admin): user is Admin {
  return (user as Admin).isAdmin === true;
}
```

Usage:

```ts
if (isAdmin(u)) {
  u.isAdmin; // now safe
}
```

---

# ✅ Quick Summary (Interview Friendly)

| Concept                  | Why it's useful                            |                                               |
| ------------------------ | ------------------------------------------ | --------------------------------------------- |
| **Type Alias**           | Rename complex types, cleaner code         |                                               |
| \*\*Union (`             | `)\*\*                                     | API responses, nullable types, flexible props |
| **Intersection (`&`)**   | Combine multiple models (User + Admin)     |                                               |
| **Discriminated Unions** | Safest way to model variants (Redux, APIs) |                                               |
| **Literal Unions**       | Strict allowed values only                 |                                               |
| **Type Guards**          | Safe runtime checks for union types        |                                               |

---

# 🧩 **12. Utility Types (Built-in) — Explained**

TypeScript provides **built-in utility types** to transform, extract, or manipulate existing types. They are extremely useful for **API responses, component props, and generic programming**.

---

## **1. Partial**

Makes **all properties optional**.

```ts
interface User {
  id: string;
  name: string;
  age: number;
}

const updateUser: Partial<User> = {
  name: "Bilal", // only updating name
};
```

**Use Case:** Partial updates in APIs or forms.

---

## **2. Required**

Opposite of Partial — makes **all optional properties required**.

```ts
interface User {
  id?: string;
  name?: string;
}

const user: Required<User> = { id: "1", name: "Bilal" }; // all required
```

---

## **3. Readonly**

Makes **all properties immutable**.

```ts
interface User {
  id: string;
  name: string;
}

const user: Readonly<User> = { id: "1", name: "Bilal" };
user.id = "2"; // ❌ Error
```

---

## **4. Pick**

Selects **specific properties** from a type.

```ts
interface User {
  id: string;
  name: string;
  age: number;
}

type UserPreview = Pick<User, "id" | "name">;
```

---

## **5. Omit**

Excludes **specific properties** from a type.

```ts
type UserWithoutAge = Omit<User, "age">;
```

**Use Case:** Hiding sensitive info like passwords before sending data to the client.

---

## **6. Record**

Creates a **map-like object** with specific keys and values.

```ts
type Roles = "admin" | "user" | "guest";

const userRoles: Record<Roles, number> = {
  admin: 1,
  user: 2,
  guest: 3,
};
```

---

## **7. Exclude**

Removes types from a union.

```ts
type Status = "success" | "error" | "loading";
type NonLoading = Exclude<Status, "loading">; // "success" | "error"
```

---

## **8. Extract**

Keeps only the matching types from a union.

```ts
type T1 = "a" | "b" | "c";
type T2 = "a" | "f";

type Extracted = Extract<T1, T2>; // "a"
```

---

## **9. NonNullable**

Removes `null` and `undefined` from a type.

```ts
type T = string | null | undefined;
type NonNullT = NonNullable<T>; // string
```

---

## **10. ReturnType**

Gets the **return type of a function**.

```ts
function getUser() {
  return { name: "Bilal", age: 23 };
}

type UserReturn = ReturnType<typeof getUser>; // { name: string; age: number }
```

---

## **11. InstanceType**

Gets the **instance type of a class**.

```ts
class User {
  name = "Bilal";
  age = 23;
}

type UserInstance = InstanceType<typeof User>; // User
```

---

## **12. Parameters**

Gets **parameter types of a function** as a tuple.

```ts
function greet(name: string, age: number) {}
type GreetParams = Parameters<typeof greet>; // [string, number]
```

---

## **13. ConstructorParameters**

Gets **constructor parameter types** as a tuple.

```ts
class User {
  constructor(public name: string, public age: number) {}
}

type UserConstructor = ConstructorParameters<typeof User>; // [string, number]
```

---

## **14. Awaited**

Extracts the **resolved type of a Promise**.

```ts
async function fetchUser() {
  return { name: "Bilal", age: 23 };
}

type UserType = Awaited<ReturnType<typeof fetchUser>>; // { name: string; age: number }
```

**Use Case:** Perfect for typed async functions and API calls.

---

# ✅ **Quick Summary Table (Interview Ready)**

| Utility                    | Purpose                        |
| -------------------------- | ------------------------------ |
| `Partial<T>`               | All properties optional        |
| `Required<T>`              | All properties required        |
| `Readonly<T>`              | Make properties immutable      |
| `Pick<T, K>`               | Select specific properties     |
| `Omit<T, K>`               | Exclude specific properties    |
| `Record<K, T>`             | Create key-value map           |
| `Exclude<T, U>`            | Remove types from union        |
| `Extract<T, U>`            | Keep only types from union     |
| `NonNullable<T>`           | Remove null/undefined          |
| `ReturnType<F>`            | Get function return type       |
| `InstanceType<C>`          | Get class instance type        |
| `Parameters<F>`            | Get function parameter tuple   |
| `ConstructorParameters<C>` | Get class constructor tuple    |
| `Awaited<T>`               | Get resolved type of a Promise |

---

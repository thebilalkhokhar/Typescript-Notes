# 🧾 **13. Advanced Types — Explained**

Advanced types allow you to **manipulate types programmatically**, build dynamic type systems, and create reusable utilities.

---

## **1. Index Types: `keyof` and `typeof`**

### **`keyof`**

Gets the **keys of a type as a union of string literals**.

```ts
interface User {
  id: string;
  name: string;
  age: number;
}

type UserKeys = keyof User; // "id" | "name" | "age"
```

Useful for **dynamic property access** and utility types.

---

### **`typeof`**

Used to **get the type of a variable or constant**.

```ts
const user = { name: "Bilal", age: 23 };
type UserType = typeof user; // { name: string; age: number }
```

Combined with `keyof`:

```ts
type UserProp = keyof typeof user; // "name" | "age"
```

---

## **2. Mapped Types**

Transform each property of a type systematically.

```ts
type User = { name: string; age: number };

// Make all properties optional
type PartialUser = { [K in keyof User]?: User[K] };

// Make all properties readonly
type ReadonlyUser = { readonly [K in keyof User]: User[K] };
```

**Use Case:** Automatically create variations of existing types for forms, API updates, or DTOs.

---

## **3. Conditional Types**

Select a type based on a condition:

```ts
type Message<T> = T extends string ? "Text" : "Other";

type A = Message<string>; // "Text"
type B = Message<number>; // "Other"
```

**Use Case:** Type transformations, type guards, generic utilities.

---

## **4. `infer` Keyword**

Used in **conditional types** to **extract types**.

```ts
type ReturnType<T> = T extends (...args: any[]) => infer R ? R : any;

function getUser() {
  return { name: "Bilal" };
}
type UserReturn = ReturnType<typeof getUser>; // { name: string }
```

- `infer` allows **dynamic type extraction**
- Used heavily in TypeScript library types

---

## **5. Template Literal Types**

Create **string types dynamically**:

```ts
type Size = "small" | "medium" | "large";
type Color = "red" | "blue";

type ClassName = `${Size}-${Color}`;
// "small-red" | "small-blue" | "medium-red" | ...
```

Perfect for **CSS class props, event names, API endpoints**, etc.

---

## **6. Recursive Types**

Types that **reference themselves**, useful for trees, nested structures:

```ts
type NestedStringArray = string | NestedStringArray[];

const data: NestedStringArray = ["a", ["b", ["c"]]];
```

Or for JSON-like objects:

```ts
type JSONValue = string | number | boolean | JSONObject | JSONArray;
interface JSONObject {
  [key: string]: JSONValue;
}
interface JSONArray extends Array<JSONValue> {}
```

---

## **7. Intersection vs Union Deep Dive**

| Feature  | Union (`                       | `)                                   | Intersection (`&`)                                     |
| -------- | ------------------------------ | ------------------------------------ | ------------------------------------------------------ |
| Meaning  | One of the types               | Must satisfy all types               |
| Example  | `string                        | number`                              | `{a: string} & {b: number}` → `{a: string, b: number}` |
| Runtime  | Check type using guards        | Merge properties at compile time     |
| Use Case | Variant types, optional fields | Combine roles, extend multiple types |

**Deep Tip:**

- Union = either/or, type narrowing required
- Intersection = combine, all properties exist

---

# ✅ **Quick Summary Table**

| Advanced Feature     | Description                  | Use Case                                |
| -------------------- | ---------------------------- | --------------------------------------- |
| `keyof`              | Keys of a type               | Dynamic property access, mapped types   |
| `typeof`             | Type of variable/value       | Reuse variable type                     |
| Mapped Types         | Transform properties         | Partial, Readonly, custom DTOs          |
| Conditional Types    | Type branching               | Generic utilities, type transformations |
| `infer`              | Extract type in conditional  | Dynamic return types, generics          |
| Template Literal     | Dynamic string types         | CSS classes, API endpoints              |
| Recursive Types      | Types referencing themselves | Nested arrays, trees, JSON              |
| Intersection & Union | Combine vs either            | Roles, variants, complex objects        |

---

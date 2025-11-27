# 🧬 **9. Generics — Explained in Detail**

Generics allow you to **write flexible, reusable functions, classes, and interfaces** while still keeping **strong type safety**.

---

## **1. Generic Functions**

A generic function works with **any type**, while keeping the type consistent across parameters and return value.

```ts
function identity<T>(value: T): T {
  return value;
}

// Usage
const num = identity<number>(42); // num: number
const str = identity<string>("Hello"); // str: string
```

- `<T>` is a **type parameter**
- TypeScript infers `T` automatically if possible:

```ts
const inferred = identity("TypeScript"); // T inferred as string
```

---

## **2. Generic Interfaces**

Interfaces can also be generic:

```ts
interface ApiResponse<T> {
  data: T;
  success: boolean;
}

const userResponse: ApiResponse<{ name: string; age: number }> = {
  data: { name: "Bilal", age: 23 },
  success: true,
};
```

This allows **reusable response types** for multiple APIs.

---

## **3. Generic Classes**

Generic classes allow you to create reusable data structures.

```ts
class DataStore<T> {
  private items: T[] = [];

  add(item: T) {
    this.items.push(item);
  }
  getAll(): T[] {
    return this.items;
  }
}

const numberStore = new DataStore<number>();
numberStore.add(10);
numberStore.add(20);

const stringStore = new DataStore<string>();
stringStore.add("Hello");
```

---

## **4. Type Parameters & Constraints (`extends`)**

Sometimes you want **generic types but only certain shapes**.

```ts
function getName<T extends { name: string }>(obj: T): string {
  return obj.name;
}

getName({ name: "Bilal", age: 23 }); // ✅ OK
// getName({ age: 23 }); // ❌ Error, missing 'name'
```

- `T extends { ... }` constrains what `T` can be
- Ensures type safety while remaining flexible

---

## **5. Default Type Parameters**

You can provide default types for generics:

```ts
function createArray<T = string>(items: T[]): T[] {
  return [...items];
}

const arr = createArray(["a", "b"]); // T inferred as string
const numArr = createArray<number>([1, 2, 3]);
```

---

## **6. Generic Utility Functions**

Generics allow you to write reusable utilities:

```ts
function firstElement<T>(arr: T[]): T | undefined {
  return arr[0];
}

const firstNum = firstElement([1, 2, 3]); // number
const firstStr = firstElement(["a", "b"]); // string
```

---

## **7. Using Generics with Arrays, Promises, etc.**

### **Arrays**

```ts
function reverseArray<T>(arr: T[]): T[] {
  return arr.reverse();
}

reverseArray<number>([1, 2, 3]); // [3,2,1]
```

### **Promises**

```ts
function fetchData<T>(url: string): Promise<T> {
  return fetch(url).then((res) => res.json());
}

interface User {
  name: string;
  age: number;
}

const userPromise: Promise<User> = fetchData<User>("/api/user");
```

### **Key Advantage**

- Maintain **type safety**
- Avoid `any`
- Works with **arrays, objects, promises, classes, interfaces, and functions**

---

# ✅ **Quick Summary Table**

| Feature                 | Example                           | Why Useful                                 |
| ----------------------- | --------------------------------- | ------------------------------------------ |
| Generic function        | `<T>(value: T) => T`              | Reusable, type-safe functions              |
| Generic interface       | `ApiResponse<T>`                  | Reusable API response types                |
| Generic class           | `DataStore<T>`                    | Reusable data structures                   |
| Constraints             | `T extends { name: string }`      | Restrict acceptable types                  |
| Default type parameters | `<T = string>`                    | Safe defaults for generics                 |
| Utility functions       | `firstElement<T>(arr: T[])`       | Flexible reusable helpers                  |
| Arrays & Promises       | `reverseArray<T>`, `fetchData<T>` | Ensures type safety in async & collections |

---

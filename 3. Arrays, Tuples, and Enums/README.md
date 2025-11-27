# 🧱 **3. Arrays, Tuples, and Enums — Detailed Explanation**

---

# ✅ **1. Typed Arrays**

In TypeScript, you can create arrays with strict types.
There are **two ways** to type an array:

---

## **📌 A. Using `number[]`, `string[]`, etc.**

```ts
let scores: number[] = [10, 20, 30];
let names: string[] = ["Bilal", "Ali"];
```

---

## **📌 B. Using `Array<type>` syntax**

```ts
let products: Array<string> = ["Laptop", "Keyboard"];
let prices: Array<number> = [1000, 500];
```

Both are identical internally.
`Array<T>` is preferred when types are complex.

---

# ✅ **2. Readonly Arrays**

Readonly arrays **cannot be modified** (no push/pop/change).

```ts
let numbers: readonly number[] = [1, 2, 3];

// numbers.push(4);   ❌ Not allowed
// numbers[0] = 10;   ❌ Not allowed
```

Useful in:

- API response models
- Redux state
- Constants

Example:

```ts
const WEEK_DAYS: readonly string[] = ["Mon", "Tue", "Wed", "Thu", "Fri"];
```

---

# ✅ **3. Tuples — Fixed Length Arrays**

Tuples let you specify:

- **fixed number of elements**
- **specific types** for each position

### Example:

```ts
let user: [number, string, boolean];
user = [1, "Bilal", true];
```

This is not allowed:

```ts
user = ["Bilal", 1, true]; // ❌ order matters
user = [1, "Bilal"]; // ❌ missing element
```

---

# ✅ **4. Tuple Labels & Optional Elements**

## **📌 Tuple Labels (Added in newer TS versions)**

You can label tuple items for clarity:

```ts
type ApiResponse = [statusCode: number, message: string];

const response: ApiResponse = [200, "Success"];
```

This improves code readability.

---

## **📌 Optional Tuple Elements**

You can make specific tuple positions optional:

```ts
let point: [number, number, number?];

point = [10, 20];
point = [10, 20, 30]; // both valid
```

But order still matters — optional elements always come at the end.

---

# ❗ Special Case: Tuple with Rest Elements

```ts
let data: [string, ...number[]];
data = ["scores", 10, 20, 30];
```

Useful when you need fixed + flexible elements.

---

# ✅ **5. Enums (numeric, string, const enums)**

Enums allow you to create a set of **named constants**.

---

## **📌 A. Numeric Enums (default)**

```ts
enum Status {
  Pending, // 0
  Active, // 1
  Completed, // 2
}

let s: Status = Status.Active;
```

You can also start numbering manually:

```ts
enum Role {
  User = 1,
  Admin = 2,
  SuperAdmin = 3,
}
```

---

## **📌 B. String Enums**

String enums are clearer and safer.

```ts
enum OrderStatus {
  Pending = "PENDING",
  Shipped = "SHIPPED",
  Delivered = "DELIVERED",
}
```

Why better?

- Faster debugging
- More readable in logs
- Avoids accidental numeric mismatches

Great for MERN APIs.

---

## **📌 C. Const Enums**

These are **compile-time enums**.
TypeScript removes them from the output for performance.

```ts
const enum Direction {
  Up,
  Down,
  Left,
  Right,
}

let d = Direction.Up;
```

Generated JS is super tiny (replaced inline with number).

### When to use?

- Performance-critical code
- When you don’t need runtime enum objects

❗ Warning: `const enum` cannot be used with isolatedModules setups (like in Next.js).

---

# 🟦 Summary Table

| Feature                      | Purpose                             |
| ---------------------------- | ----------------------------------- |
| `number[]` / `Array<number>` | typed arrays                        |
| `readonly number[]`          | immutable arrays                    |
| Tuples                       | arrays with fixed structure & types |
| Tuple labels                 | better readability                  |
| Optional tuple elements      | flexibility at last position        |
| Numeric enums                | default, auto-incrementing          |
| String enums                 | safer, clearer for APIs             |
| Const enums                  | fastest, compile-time only          |

---

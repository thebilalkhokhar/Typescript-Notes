# 🧮 **4. Functions — Detailed Explanation**

---

# ✅ **1. Function Type Annotations**

TypeScript lets you specify **types for parameters and return values**.

### Example:

```ts
function add(a: number, b: number): number {
  return a + b;
}
```

Explanation:

- `a: number` → parameter type
- `b: number` → parameter type
- `: number` after parentheses → return type

### Function stored in a variable:

```ts
const greet: (name: string) => string = (name) => {
  return `Hello, ${name}`;
};
```

This ensures the function **must** accept a string and must **return a string**.

---

# ✅ **2. Optional and Default Parameters**

## **A. Optional Parameters**

Use `?` to mark a parameter as optional.

```ts
function logMessage(message: string, user?: string) {
  if (user) console.log(user, message);
  else console.log(message);
}
```

Optional means the function can be called like:

```ts
logMessage("Welcome");
logMessage("Welcome", "Bilal");
```

---

## **B. Default Parameters**

Provide a default value:

```ts
function calculatePrice(price: number, tax: number = 0.1) {
  return price + price * tax;
}
```

Call:

```ts
calculatePrice(100); // tax = 0.1
calculatePrice(100, 0.2); // custom tax
```

---

# ✅ **3. Rest Parameters**

Used when you don’t know how many arguments will be passed.

```ts
function sumAll(...nums: number[]): number {
  return nums.reduce((a, b) => a + b, 0);
}
```

Call:

```ts
sumAll(1, 2, 3, 4); // 10
```

Great for utility functions or calculations in API logic.

---

# ✅ **4. Function Overloads**

Overloads allow **multiple function signatures** with different parameter types.

### Example (common interview question):

You want a function that:

- returns a number when given numbers
- returns a string when given strings

### Overload signatures:

```ts
function combine(a: number, b: number): number;
function combine(a: string, b: string): string;
```

### Actual implementation:

```ts
function combine(a: any, b: any) {
  return a + b;
}
```

Usage:

```ts
combine(2, 3); // number
combine("A", "B"); // string
```

Why needed?
TypeScript must know the **input-output relationship** for each case.

---

# ✅ **5. Arrow Functions**

Arrow functions have simpler syntax and **lexical `this` binding**.

### Example:

```ts
const multiply = (a: number, b: number): number => {
  return a * b;
};
```

Short form:

```ts
const square = (n: number) => n * n;
```

Used heavily in:

- React components
- Callbacks
- Express controllers

---

# ✅ **6. `this` Typing**

In JS, `this` is dynamic.
In TypeScript, you can explicitly type it.

### Example:

```ts
type User = {
  name: string;
  getName(this: User): string;
};

const user: User = {
  name: "Bilal",
  getName() {
    return this.name;
  },
};
```

If someone calls:

```ts
const fn = user.getName;
fn(); // ❌ Error because `this` is not User
```

Typing `this` prevents runtime bugs.

---

### `this` inside callbacks

Arrow functions **inherit** `this` from the outer scope.

```ts
class Person {
  name = "Bilal";

  getName() {
    setTimeout(() => {
      console.log(this.name); // 'Bilal' due to lexical this
    }, 1000);
  }
}
```

---

# ✅ **7. Return Type Inference**

TypeScript **automatically infers** return types if you don’t specify them.

```ts
function getAge() {
  return 25;
}
```

TS infers:

```ts
getAge(): number
```

### When to explicitly write return types?

- Public APIs
- Complex functions
- Large codebases
- For readability

Example:

```ts
function getUser(): User {
  return { id: 1, name: "Bilal" };
}
```

---

# 📌 Summary Table

| Feature                   | What it Does                          |
| ------------------------- | ------------------------------------- |
| Function type annotations | Define parameter & return types       |
| Optional params (`?`)     | Parameter not required                |
| Default params            | Provide fallback values               |
| Rest params (`...`)       | Unlimited arguments                   |
| Overloads                 | Multiple signatures for same function |
| Arrow functions           | Lexical `this`, concise syntax        |
| this typing               | Prevents incorrect `this` usage       |
| Return type inference     | TS auto-calculates return type        |

---

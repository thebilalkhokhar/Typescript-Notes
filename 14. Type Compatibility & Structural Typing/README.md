# ⚙️ **14. Type Compatibility & Structural Typing**

TypeScript uses **structural typing** instead of **nominal typing** (like Java or C#).
Understanding this helps avoid common type errors and leverage TypeScript’s flexibility effectively.

---

## **1. Structural vs Nominal Typing**

### **Structural Typing (TypeScript)**

- Types are compatible if **their structures match**, not their names.

```ts
interface Point {
  x: number;
  y: number;
}
interface Coord {
  x: number;
  y: number;
}

let p: Point = { x: 1, y: 2 };
let c: Coord = p; // ✅ Allowed: same structure
```

- The **shape of the object** matters, not the interface name.
- Enables flexible and safe code reuse.

---

### **Nominal Typing (Java, C#)**

- Types are compatible only if they have the **same declared name**.
- Even if structures match, assignment is forbidden.

---

## **2. Function Compatibility**

TypeScript checks **function parameter and return types** for compatibility.

### **Parameter count (bivariance)**

```ts
type Fn1 = (a: number) => void;
type Fn2 = (a: number, b: string) => void;

let f: Fn1 = (x) => {};
// let g: Fn2 = f; // ❌ Error: too few parameters
```

### **Optional and extra parameters**

- Extra parameters are allowed in callbacks.
- Optional parameters are compatible with required ones in structural typing.

```ts
let f1: (x: number) => void;
let f2: (x: number, y?: string) => void;

f1 = f2; // ✅ OK
f2 = f1; // ✅ OK
```

---

### **Return type compatibility**

- The return type must be assignable to the expected type.

```ts
let f1: () => { name: string };
let f2: () => { name: string; age: number };

f1 = f2; // ✅ OK: extra properties allowed
f2 = f1; // ❌ Error: missing 'age'
```

---

## **3. Class Compatibility**

- Classes are compared **structurally**, not nominally.
- Only the **instance members** are checked, **private/protected members must match** to be compatible.

```ts
class A {
  x: number;
}
class B {
  x: number;
}

let a: A = new B(); // ✅ OK: same public structure
```

**Important:**
If a class has **private or protected members**, TypeScript requires **same declaration** for compatibility.

---

## **4. Excess Property Checks**

- When assigning an object literal directly to a typed variable, TypeScript performs **excess property checks**.

```ts
interface User {
  name: string;
  age: number;
}

const u: User = { name: "Bilal", age: 23, role: "admin" }; // ❌ Error: 'role' not in User
```

**Workarounds:**

- Assign to a variable first:

```ts
const temp = { name: "Bilal", age: 23, role: "admin" };
const u: User = temp; // ✅ OK
```

- Use **type assertion**:

```ts
const u: User = { name: "Bilal", age: 23, role: "admin" } as User;
```

- Allows structural type flexibility while maintaining safety.

---

# ✅ **Quick Summary Table**

| Concept                | Description                                | Notes                                            |
| ---------------------- | ------------------------------------------ | ------------------------------------------------ |
| Structural typing      | Type compatibility based on shape          | Flexible assignments                             |
| Nominal typing         | Type compatibility based on name           | Not used in TypeScript                           |
| Function compatibility | Check parameters & return types            | Extra properties allowed in return               |
| Class compatibility    | Instance members are checked               | Private/protected require exact match            |
| Excess property checks | Prevents assigning unknown fields directly | Workarounds: variable assignment, type assertion |

---

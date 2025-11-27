# 🧩 **22. Performance & Best Practices in TypeScript**

Writing **clean, type-safe, and maintainable TypeScript** not only reduces runtime errors but also improves developer productivity in MERN projects.

---

## **1. Avoiding `any`**

- Using `any` **disables type checking**, which defeats TypeScript’s purpose.
- Instead, use:

  - `unknown` for unknown types
  - Generics for reusable type-safe components/functions
  - Proper interfaces or type aliases

```ts
// ❌ Avoid this
let data: any;

// ✅ Use unknown
let data: unknown;
if (typeof data === "string") {
  console.log(data.toUpperCase());
}
```

- **Tip:** Only use `any` as a last resort, usually when working with third-party JS libraries without types.

---

## **2. Using `unknown` Safely**

- `unknown` forces you to **check types before use**, reducing runtime errors.
- Example:

```ts
function handleInput(input: unknown) {
  if (typeof input === "string") {
    console.log(input.toUpperCase());
  } else if (typeof input === "number") {
    console.log(input + 1);
  } else {
    console.warn("Unsupported type");
  }
}
```

- Perfect for **API responses** or **external data** in MERN apps.

---

## **3. Strict Typing Patterns**

- Enable **`strict` mode** in `tsconfig.json`:

  - `strictNullChecks` – prevent `null`/`undefined` issues
  - `noImplicitAny` – force explicit types

- Use **discriminated unions** and **exhaustive checks**:

```ts
type Status = "loading" | "success" | "error";

function handleStatus(s: Status) {
  switch (s) {
    case "loading":
      break;
    case "success":
      break;
    case "error":
      break;
    default:
      const _: never = s; // Compile-time check for new values
  }
}
```

- Use **readonly** and **const** where possible to avoid accidental mutations.

---

## **4. Code Organization & Modularization**

- Structure MERN project with **clear separation of concerns**:

```
backend/
  ├─ controllers/
  ├─ models/
  ├─ routes/
  ├─ services/
  └─ utils/
frontend/
  ├─ components/
  ├─ pages/
  ├─ hooks/
  └─ types/
```

- Always **define types/interfaces in a `types` folder** for shared usage.
- Use **index.ts files** for re-exporting modules for cleaner imports:

```ts
// types/index.ts
export * from "./user";
export * from "./api";
```

---

## **5. Reusable Type Utilities**

- Create **generic utilities** for repeated patterns:

```ts
// Generic API response
interface ApiResponse<T> {
  data: T;
  error?: string;
}

// Partial or Pick for testing/mocks
type PartialUser = Partial<User>;
type UserNameOnly = Pick<User, "name">;
```

- Use **mapped types** for dynamic type transformations:

```ts
type ReadonlyProps<T> = {
  readonly [K in keyof T]: T[K];
};
```

- Benefits:

  - Reduces boilerplate
  - Increases type safety
  - Makes code reusable across frontend and backend

---

## **6. Practical MERN Tips**

- Always enable **strict mode** in `tsconfig.json`.
- Avoid `any`; prefer `unknown` + type narrowing.
- Define **shared types/interfaces** between Node/Express backend and React/Next.js frontend.
- Use **generic API response types** and reusable type utilities.
- Organize types, services, and components **modularly** to scale the project.

---

# 🔍 **21. Testing in TypeScript — Explained**

TypeScript integrates well with popular testing frameworks like **Jest** or **Vitest**, providing type safety for tests and mocks.

---

## **1. Setting Up Jest with TypeScript**

- Install necessary packages:

```bash
npm install --save-dev jest ts-jest @types/jest
```

- Initialize Jest with TypeScript support:

```bash
npx ts-jest config:init
```

- Example `jest.config.js`:

```js
module.exports = {
  preset: "ts-jest",
  testEnvironment: "node",
  globals: {
    "ts-jest": {
      tsconfig: "tsconfig.json",
    },
  },
};
```

---

## **2. Typing Test Files**

- Jest automatically works with TypeScript when using `ts-jest`.
- Example of a typed test:

```ts
import { sum } from "./utils";

describe("sum function", () => {
  test("adds two numbers", () => {
    const result: number = sum(2, 3);
    expect(result).toBe(5);
  });
});
```

- Benefits:

  - Compile-time type checking for **inputs and outputs**
  - Detect errors **before running tests**

---

## **3. Mocking in TypeScript Tests**

- Jest provides **typed mocks** using `jest.mock()` and `jest.fn()`.

```ts
import { fetchUser } from "./api";

jest.mock("./api");

test("fetchUser returns mocked user", async () => {
  const mockUser = { name: "Bilal", age: 23 };
  (fetchUser as jest.Mock).mockResolvedValue(mockUser);

  const result = await fetchUser(1);
  expect(result.name).toBe("Bilal");
});
```

- Always cast the mocked function as `jest.Mock` for TypeScript compatibility.

---

## **4. Utility Types in Tests**

TypeScript utility types are useful for **test scenarios**:

- **Partial** – mock partial objects:

```ts
interface User {
  name: string;
  age: number;
  email: string;
}

const partialUser: Partial<User> = { name: "Bilal" }; // Only test name
```

- **Pick/Omit** – test only specific properties:

```ts
type UserNameOnly = Pick<User, "name">;
const testUser: UserNameOnly = { name: "Bilal" };
```

- **ReturnType** – type the return of a function automatically:

```ts
type SumReturn = ReturnType<typeof sum>; // number
```

---

## **5. Practical MERN Tips**

- Type your **API mocks** to match backend types.
- Use **Partial / Pick / Omit** for mock objects to avoid unnecessary fields.
- Use `ts-jest` or `Vitest` for seamless TypeScript integration.
- Mock **external libraries** like Axios or fetch with type safety.
- Combine **strict mode** with tests to catch potential runtime errors early.

---
